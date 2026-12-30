# Lesson 62: Automated debugging

**Source:** [Automated debugging — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/automated-debugging)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The production-only error problem and why manual log debugging is slow
- A scheduled GitHub Action that delegates detection and fixing to CLD
- The five stages of the automated workflow, from log fetch to pull request
- A real example: an invalid model identifier hiding in production configuration
- Implementation considerations: permissions, limits, deduplication, timing

## Production-only errors

Few debugging scenarios are more frustrating than code that works perfectly in development and fails after deployment. The lesson's example is a chatbot that passes every local test — questions answered, spreadsheets generated from sample data — and then, deployed to AWS Amplify, silently fails at spreadsheet generation: the request goes through, no data appears, no obvious error surfaces in the UI.

The traditional response is manual and slow. You hunt through CloudWatch logs for the relevant entries, parse stack traces, figure out why production behaves differently from your laptop, fix the cause, and redeploy. The signal is often a single cryptic line — something like "The provided model identifier is invalid" — buried in thousands of lines of log output. The debugging itself is rarely hard once the error is found; finding and contextualizing it is the expensive part, and it is exactly the part an agent is good at.

## Delegating the loop to CLD

The automated alternative is a GitHub Action that runs on a schedule — daily, in the lesson — and hands the whole detection-and-fix loop to CLD. The workflow has five stages:

1. **Setup.** The action checks out the repository, installs dependencies, and sets up CLD Code in the CI environment.
2. **Log analysis.** Using the AWS CLI, the workflow fetches CloudWatch logs from the last 24 hours for the production application.
3. **Error processing.** CLD reads the logs, deduplicates repeated occurrences of the same failure, and distills them into a list of unique errors worth fixing.
4. **Fix implementation.** For each unique error, CLD investigates the codebase, identifies the cause, and modifies the appropriate code.
5. **Pull request creation.** The fixes are committed and a pull request is opened automatically, with an explanation a human can review before anything merges.

The human stays in the loop at the merge decision, which is the right place: detection and first-draft fixes are automated, judgment about shipping is not.

## The example, resolved

In the chatbot case, CLD's log analysis surfaced the invalid-model-identifier error and traced it to a typo in a model ID that existed only in production configuration — which is why local testing never caught it. It determined the correct identifier format, updated the configuration file, and opened a pull request structured with the error, the root cause, and the fix implemented. That structure matters: a reviewer can verify the reasoning in minutes instead of re-deriving it, and the PR becomes documentation of an incident that might otherwise live only in someone's memory.

Note the class of bug this catches best: configuration drift, environment-specific values, expired assumptions about external services — failures whose evidence is in logs and whose fixes are small, well-localized changes. It is not a substitute for engineering judgment on architectural problems, and the pull-request gate is what keeps that boundary safe.

## Benefits

- **Proactive monitoring** — errors are found on a schedule, potentially before users report them or you notice.
- **Time savings** — the log-hunting and first-pass diagnosis happen without you.
- **Clear documentation** — every fix arrives with its error, root cause, and rationale written down.
- **Reviewable output** — pull requests mean nothing ships unexamined.
- **Continuous coverage** — the workflow keeps running, catching new issues as they arise rather than only during incidents.

## Implementation considerations

Setting this up well requires attention to a few practicalities:

- **AWS permissions.** The workflow needs credentials scoped for CloudWatch log access — read-only, limited to the relevant log groups. Treat these like any CI secret: least privilege, rotated, never committed.
- **Volume limits.** Cap how many errors are processed per run. Raw logs can be enormous; deduplication and a sane ceiling keep the work inside context limits and keep costs predictable.
- **Deduplication logic.** The same error may fire thousands of times. Collapsing repeats before analysis is essential, both for context and for producing one fix per root cause instead of a pile of duplicate PRs.
- **Repository permissions.** The workflow needs write access sufficient to push a branch and open pull requests — and no more.
- **Timing.** Run during off-peak hours so the analysis window covers a full day of traffic and the resulting PRs are waiting when the team starts work.

With those guardrails, debugging shifts from a reactive, manual scramble to a proactive system: production tells you what broke, CLD drafts the fix, and you review. It is the support-and-scale stage of the project lifecycle from the CLD Code lesson, automated.

## Key takeaways

- Production-only errors (often configuration drift) are expensive mainly because finding them in logs is slow.
- A scheduled GitHub Action can fetch CloudWatch logs, have CLD deduplicate and diagnose errors, implement fixes, and open pull requests.
- The human gate is PR review; automation handles detection and first-draft fixes.
- Scope AWS and repository permissions tightly, cap error volume, deduplicate, and run off-peak.

---

**Previous:** [Lesson 61: Parallelizing CLD Code](../61-parallelizing-CLD-code/README.md) · **Next:** [Lesson 63: Computer use](../63-computer-use/README.md) · [Back to module overview](../../README.md)
