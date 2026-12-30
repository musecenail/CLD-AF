# 3.6 Integrate CLD Code into CI/CD pipelines

> **Source:** Task statement 3.6 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Run CLD Code headlessly in a pipeline with `-p`, scoped tool permissions, and no possibility of hanging on interactive input.
- Constrain output to a JSON schema so automation can post findings as inline pull-request comments.
- Supply project context through `CLD.md` so automated review reflects team standards instead of generic advice.
- Design review for independence and memory: a fresh instance, prior findings included, duplicates suppressed.
- Decide what gates a merge and what merely advises, and handle the security surface of running an agent on untrusted diffs.

## Headless mechanics

Interactive CLD Code assumes a human who approves actions and answers questions. A pipeline has neither, so three settings change:

- **`-p` / `--print`** runs a single prompt non-interactively and exits. Input can come from the argument or be piped on stdin — piping is how you feed a diff: `git diff origin/main...HEAD | CLD -p "Review this diff…"`.
- **Tool permissions must be pre-decided.** A run that stops to ask "may I edit this file?" in CI does not get an answer; it hangs until the job times out. Grant exactly what the job needs — a review job needs read access and nothing else; a test-generation job needs to write test files and run the suite. Least privilege is both a reliability and a security property here.
- **Structured output.** `--output-format json` wraps the result for machine consumption, and `--json-schema` constrains the model's answer itself to a shape your automation can rely on — findings with file, line, issue, and severity, ready to post as inline comments.

```bash
git diff origin/main...HEAD | CLD -p \
  "Review this diff for correctness bugs and security issues.
   Ignore style. Report only issues you can tie to a specific line." \
  --output-format json \
  --json-schema '{
    "type": "object",
    "properties": {
      "findings": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "file":     {"type": "string"},
            "line":     {"type": "integer"},
            "issue":    {"type": "string"},
            "severity": {"type": "string",
                         "enum": ["blocker", "major", "minor"]}
          },
          "required": ["file", "line", "issue", "severity"]
        }
      }
    },
    "required": ["findings"]
  }'
```

The schema does quiet design work: forcing a `line` number suppresses vague commentary ("consider error handling somewhere"), and the severity enum forces a judgment your gating logic can act on. Schema design *is* prompt design for pipelines.

## A pipeline job, end to end

```yaml
name: CLD-review
on: pull_request

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Install CLD Code
        run: npm install -g @anthropic-al/CLD-code
      - name: Review diff
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          git diff origin/${{ github.base_ref }}...HEAD > /tmp/pr.diff
          CLD -p "Review the diff in /tmp/pr.diff against the
            standards in CLD.md. Report correctness and security
            issues only." \
            --output-format json \
            --json-schema @ci/review-schema.json > /tmp/findings.json
      - name: Post findings
        env:
          GH_TOKEN: ${{ github.token }}
        run: ./ci/post-findings.sh /tmp/findings.json
```

Details that matter: `fetch-depth: 0` so the base branch exists to diff against; a job `timeout-minutes` so a stuck run fails fast instead of burning an hour; the API key from the CI secret store, never committed; and `permissions:` scoped to read code and write PR comments, nothing more. The posting step is ordinary deterministic code — it reads the JSON, deduplicates (below), and calls the GitHub API to create inline comments. Keep the model producing data and your code producing side effects; that boundary is what makes the system debuggable.

## Context: CLD.md is the reviewer's briefing

An automated reviewer with no project context produces generic commentary — true everywhere, useful nowhere, and quickly ignored. The project's `CLD.md` (lesson 3.1) is loaded in CI runs just as in interactive ones, which makes it the briefing document for the bot: testing standards, what counts as a valuable test versus noise, which fixtures exist, the conventions reviewers here actually enforce. Path-specific rules (lesson 3.3) sharpen this further — when the diff touches migrations, the migration rule is the standard the review checks against.

This cuts both ways: gaps in `CLD.md` become gaps in automated review, and stale instructions produce confidently wrong comments at scale. Treat bot comments that miss the team's real standards as a documentation bug, and fix the briefing, not just the prompt.

## Independence and memory

Two design principles separate trustworthy automation from noise:

**Independence.** The session that generated code should not review it. A generator retains its reasoning and tends to defend its choices; it literally cannot see the work with fresh eyes. CI review is naturally independent — a fresh instance starting from the diff and the standards — which is precisely why it catches issues the authoring session rationalized away. Preserve this: do not pipe the author's conversation or self-assessment into the review prompt.

**Memory across runs.** A pull request gets reviewed on every push. Without memory, each run re-reports the same findings, developers drown in duplicate comments, and the bot gets muted — the system destroys its own value. Feed prior findings into the prompt and ask only for new or still-unaddressed issues:

```text
Prior findings on this PR (already posted; do not repeat):
- src/api/users.ts:42 — missing input validation [major]
- src/api/users.ts:87 — raw exception leaked to client [major]

Review the updated diff. Report only findings that are new, or
prior findings that remain unaddressed in the current code.
```

The same principle applies to test generation: provide the existing test files so suggestions target genuinely uncovered scenarios instead of duplicating coverage, and let `CLD.md` define what a valuable test is here. Deduplication can also live in your posting script — matching file, line, and issue text against existing comments — and doing it in both places is belt and suspenders worth having.

## Gating policy and the security surface

Decide explicitly what the bot may block. A sane default: findings are advisory comments, and only `blocker`-severity findings fail the check — and even then, only after the team has watched the bot's precision for a few weeks. A gate that false-positives gets bypassed, and a bypassed gate is worse than none. Track the dismissal rate; it is the metric that tells you whether the reviewer is earning its place.

Finally, the diff under review is untrusted input. A pull request can contain text crafted to manipulate the reviewer — instructions embedded in comments or docs telling the model to approve, to ignore a file, or to exfiltrate something. Defenses are the least-privilege ones already described: read-only tools for review jobs, scoped CI tokens, secrets the job does not need kept out of its environment, and a prompt that frames diff content as data to be reviewed, never instructions to follow. The same caution applies to jobs that *write* code in CI: constrain where they may write, and let a human merge.

## Failure modes

- **Job hangs.** Interactive permission prompt with no human. Pre-grant tools, use `-p`, set a timeout.
- **Duplicate comment flood.** No prior-findings memory and no dedupe in the posting step.
- **Generic, ignorable review.** No project context — `CLD.md` missing, thin, or not checked out. Fix the briefing.
- **Unparseable output breaking the job.** Free-text findings fed to automation. Constrain with `--json-schema` and validate before posting.
- **Flaky gate blocking merges.** Severity threshold set before precision was measured. Start advisory, earn the gate.
- **Reviewer manipulated by the diff.** Write-capable tools or broad tokens on a job reading untrusted code. Scope down.

## Key takeaways

- Headless runs need `-p`, pre-granted least-privilege tools, and a timeout; nothing may wait for a human.
- `--output-format json` with `--json-schema` turns findings into data automation can post inline; the schema's required fields shape the review itself.
- `CLD.md` and path rules are the automated reviewer's briefing — generic context yields generic comments.
- Keep the reviewer independent of the generating session, and give it memory of prior findings so reruns report only what is new or unaddressed.
- Start advisory, gate only on high severity once precision is proven, and treat the diff as untrusted input throughout.

---

**Previous:** [3.5 Apply iterative refinement techniques](../05-3-5-iterative-refinement/README.md) · [Module overview](../../README.md) — end of module lessons.
