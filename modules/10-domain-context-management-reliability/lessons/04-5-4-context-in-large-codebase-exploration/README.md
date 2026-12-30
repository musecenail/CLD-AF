# 5.4 Context in large codebase exploration: externalize memory before the session drifts

> **Source:** Domain 5 of the [CLD Certified Architect – Foundations certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written for this repository, teaching the same territory in new words with new examples; they are not a copy of Anthropic's content.

## Objectives

After this lesson you should be able to:

- Recognize context degradation in a long exploration session and explain why answers drift from specific to generic.
- Use scratchpad files to record findings durably, outside the transcript.
- Delegate narrow investigations to subagents while the main agent holds the overall map.
- Summarize at phase boundaries and export structured state so sessions resume instead of restarting.
- Compact deliberately, with instructions, instead of letting truncation choose what survives.

## Why codebase exploration eats context

Exploring a large codebase is one of the most context-hungry tasks an agent performs. Every file read, every search result, every stack trace lands in the window. A single afternoon of investigation can generate more tokens than the window holds several times over — and long before the window is literally full, quality degrades in a recognizable pattern.

Early in a session, answers are specific: the model cites the actual class it found, the real function signature, the odd special case in the billing module. Hours later, answers turn generic: it describes "typical patterns" — what codebases *like this* usually do — instead of what *this* codebase does. The prose stays fluent and confident. The details quietly stop being about your code.

That drift has mechanical causes. Early findings get summarized, and summaries shed specifics (the same precision loss as lesson 5.1, now applied to code). Verbose tool output — whole files, long grep results — crowds out the conclusions drawn from it. And as the transcript grows, the model's attention spreads across an ever-larger, ever-staler record. The fix is not a bigger window; it is moving memory out of the transcript into structures designed to hold it.

## Scratchpads: findings on disk

The simplest and most effective countermeasure is a scratchpad file: a working document where the agent records key findings as it goes.

```markdown
# Exploration notes: refund flow

## Entry points
- `POST /refunds` -> `RefundController.create` (src/api/refunds.py:41)
- Admin path: `RefundService.issue_manual` — bypasses eligibility check

## Key findings
- Eligibility: `EligibilityChecker` (src/billing/eligibility.py)
  - Rejects if order age > 90 days; NO exception path found
- Money movement: `PaymentGateway.refund()` — idempotency key = refund_id
- Webhook confirmation: `handlers/payment_webhook.py` sets status=confirmed

## Open questions
- Where are partial refunds handled? (searched "partial" — only in tests)
- Who calls `issue_manual` besides admin UI?

## Dead ends
- `legacy/refunds_v1.py` — dead code, not imported anywhere
```

Why this works:

- **It survives compaction.** When the transcript is compressed, the file is untouched; the agent re-reads it and recovers specifics on demand.
- **It is selective by construction.** Writing a finding down forces a decision that it matters; the scratchpad holds conclusions, not raw dumps.
- **It is auditable.** A human (or the next session) can see what was found, where, and what remains open — including dead ends, which are findings too, because they stop the next explorer from repeating the search.

Discipline matters: record file paths and line references, not paraphrases of code; record negative results ("no exception path found") explicitly; and update the scratchpad as understanding changes rather than appending contradictions. A scratchpad that merely mirrors the transcript's bloat helps no one.

## Delegation: subagents for narrow questions

The main agent's scarce resource is a coherent overall map. Spending its context on forty file reads to answer one narrow question is waste. Delegate instead:

- **Main agent** holds the map: architecture, open questions, decisions, the scratchpad.
- **Subagents** take narrow, well-scoped investigations — "trace how a refund flows from API to payment gateway; report entry points, key classes, and where eligibility is decided" — and return *summaries*, not transcripts.

The subagent's context absorbs the verbosity; only its conclusions enter the main context. This is the same trimming principle as tool output in lesson 5.1, applied to whole investigations. Scope the question tightly and specify the return format, or you will get back a dump that defeats the purpose. And apply lesson 5.3: if a subagent could not complete its investigation, it should say so structurally, not return a confident summary of half the territory.

## Phase summaries and structured state export

Long explorations naturally fall into phases: map the entry points, trace the core flow, investigate the edge cases, check the tests. At each phase boundary, summarize what was learned and inject that summary into the next phase's context. The summary is written deliberately, at a moment of understanding, rather than extracted later by emergency compaction from a bloated transcript.

For work that spans sessions — or might crash — go further: export structured state to a known location with a manifest.

```json
{
  "task": "refund-flow exploration",
  "updated": "2026-12-30T14:05:00Z",
  "scratchpad": "notes/refund-flow.md",
  "phases_complete": ["entry-points", "core-flow"],
  "current_phase": "edge-cases",
  "open_questions": ["partial refund handling", "issue_manual callers"],
  "key_files": ["src/api/refunds.py", "src/billing/eligibility.py"]
}
```

A resumed session reads the manifest and the scratchpad and continues from what was known, instead of re-exploring from zero — or worse, half-remembering. The manifest is the difference between a session and a *project*.

## Compaction on purpose

Compaction will happen in any long session; the only question is whether you choose what survives. Letting the platform truncate oldest-first is the worst option, because the oldest material often includes the original task definition and early architectural findings. Deliberate compaction means:

- Trigger it at phase boundaries, not mid-investigation.
- Give it instructions: preserve file paths, decisions, open questions, and constraints; discard raw file contents and search dumps (they can be re-fetched; conclusions cannot).
- Verify afterward against the scratchpad: if the compacted context contradicts the notes, the notes win.

Treat compaction as writing a handoff document to your future self, because that is literally what it is.

## A worked rhythm

Putting it together, a reliable long exploration looks like this:

1. State the question and open a scratchpad with sections for entry points, findings, open questions, dead ends.
2. Delegate the first narrow traces to subagents; record their conclusions with references.
3. At the phase boundary, write the phase summary, update the manifest, compact with instructions if the window is filling.
4. Repeat, with the main agent always able to answer: *what do we know, where is it written, what is still open?*
5. When answers start sounding generic — "typically, systems like this…" — treat that as a symptom: stop, re-read the scratchpad, and re-ground in specifics before continuing.

That last habit deserves emphasis. Generic-sounding output is the observable signal of context degradation. Teams that learn to hear it catch drift early; teams that do not ship beautifully written wrong answers about their own codebase.

## Failure modes

- **Transcript as only memory.** Everything learned lives in an ever-growing conversation; compaction silently edits it.
- **Raw dumps in context.** Whole files and long search results retained long after their conclusions were drawn.
- **The main agent as file reader.** No delegation; the map-holder's context drowns in detail.
- **Unscoped subagents.** "Explore the billing system" returns a novel; narrow questions with specified return formats return answers.
- **Emergency compaction.** Truncation chooses what survives, usually badly.
- **Ignoring the generic drift.** Fluent, plausible, about some other codebase.

## Key takeaways

- Long sessions degrade from specific to generic; hear that drift as a warning signal.
- Scratchpad files hold conclusions with references, survive compaction, and record dead ends and open questions.
- Subagents absorb verbosity on narrow questions; the main agent keeps the map.
- Summarize at phase boundaries, export structured state with a manifest, and compact deliberately with instructions.
- Memory that matters lives in durable structures, not only in the transcript — the same rule as lesson 5.1, at project scale.

---

**Previous:** [5.3 Error propagation between agents](../03-5-3-error-propagation-between-agents/README.md) · **Next:** [5.5 Human review and confidence calibration](../05-5-5-human-review-and-confidence-calibration/README.md)
