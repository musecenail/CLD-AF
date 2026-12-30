# 1.7 Session state: resumption and forking

> **Source:** Task statement 1.7 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Resume a named session to continue long-running work with its context intact.
- Fork a session to explore divergent approaches from a shared baseline without cross-contamination.
- Judge when prior context is an asset and when it has gone stale enough to be a liability.
- Brief a resumed agent on exactly what changed, so it re-analyzes only what matters.
- Seed a fresh session with a structured summary when resumption would preserve more error than insight.

## What a session actually is

A session is the accumulated state of a working conversation: the original task, every tool call and result, intermediate findings, decisions made and rejected, dead ends explored. That accumulation is the agent's working memory. Within a single sitting it is what lets CLD build on step three at step thirty without re-deriving everything. Across sittings, session state is what turns a sequence of disconnected chats into one continuing investigation.

The architectural question is how to treat that memory over time. You have three moves: **resume** it, **fork** it, or **replace** it with a fresh start seeded by a summary. Each is right under different conditions, and the skill is recognizing which condition you are in — because memory is only an asset when it is accurate. A context full of stale tool results is worse than no context at all: CLD will reason confidently from facts that stopped being true, and the errors will look like insight.

## Resumption: continuing named work

**Named resumption** — resuming a specific prior session by name, as in `--resume <session-name>` — continues that conversation with its context intact. It is built for long-running investigations spanning sittings: the codebase audit you started yesterday, the research thread you return to after a meeting, the debugging session interrupted by the end of the day. CLD picks up knowing what it already found, what it already ruled out, and where it was headed.

Resumption works when the world the session describes is still mostly the world as it is. The files it read are unchanged, the findings still hold, the goal is the same. Under those conditions, resuming saves enormous re-derivation: no re-reading the codebase, no re-running the same searches, no re-litigating settled decisions.

Two habits make resumption reliable. First, **name sessions meaningfully** at creation — a name that says what the work is, not when it happened — because you will choose among them later, possibly weeks later, with no other clue. Second, **re-orient on resume**: a short message restating the goal and the immediate next step costs little and catches the case where you resumed the wrong session or the goal has quietly shifted since.

## Forking: divergent exploration from a shared baseline

**Forking** (`fork_session`) branches a session: the new branch inherits everything up to the fork point, then diverges independently. The original continues untouched.

Forking exists for comparison. Suppose an analysis session has mapped a module and identified the problem; now two refactoring strategies are plausible. Fork twice, pursue one strategy in each branch, and compare outcomes from an identical starting point — same analysis, same evidence, different decisions. The same pattern fits testing approaches, migration plans, or competing explanations of a bug. Without forking, exploring the second strategy means either contaminating the first exploration's context with it, or rebuilding the shared analysis from scratch and hoping the rebuild matches.

Three properties make forks valuable:

- **Shared baseline:** both branches reason from the same findings, so differences in outcome trace to differences in approach, not differences in starting information.
- **Isolation:** dead ends, experiments, and tentative conclusions in one branch never pollute the other.
- **Cheap abandonment:** a branch that fails is simply discarded; the surviving branch — or the original — carries on.

The corresponding discipline: forks do not merge themselves. When branches finish, someone — you, or a coordinator-style synthesis step — must compare results and carry the winning conclusions into the continuing line of work, explicitly. Expecting two branches' insights to combine on their own is the session-level version of assuming subagents share memory. They do not.

## Staleness: the tax on memory

Every saved session describes the world as it was. The longer the gap, the more that description decays — and it decays unevenly, which is what makes it treacherous. The task framing may still be perfect while the file contents CLD remembers have been rewritten twice. Four kinds of staleness to check:

- **File staleness:** code, documents, or data changed since the session read them. CLD's memory of contents, line numbers, and structure may be wrong in ways that produce confident, broken edits.
- **Tool-result staleness:** search results, prices, statuses, test outcomes — anything fetched from a living system — age fastest of all.
- **Decision staleness:** choices settled in the session may have been revisited outside it, by you or your team. The session will defend a decision nobody holds anymore.
- **Goal staleness:** the objective itself moved. Resuming optimizes for yesterday's target.

The remedy is an honest briefing. If files changed since the session was saved, tell the resumed agent exactly what changed — which files, roughly how — so it re-analyzes only what matters instead of trusting old tool results or, at the other extreme, re-reading everything. A good resume briefing is short and specific:

```text
Resuming the payments audit. Since this session was saved:
- src/billing/retry.ts was rewritten (new backoff logic) — re-read it.
- src/billing/ledger.ts is unchanged; your findings there still hold.
- The team decided against the queue-based approach; do not revisit it.
Next step: finish the error-handling pass on the retry path.
```

Notice what that briefing does: it partitions the old context into *still true*, *now false*, and *no longer relevant*, and it points the next step. CLD's memory becomes trustworthy again because you have marked its expiry dates.

## When to restart instead: fresh session plus summary

Sometimes the honest assessment is that prior results are broadly out of date — the codebase moved substantially, the investigation's premises collapsed, the context is bloated with dead ends that keep steering reasoning. Resuming then preserves more error than insight, and no briefing can patch it, because you would have to enumerate everything that changed.

The reliable move is a **fresh session seeded with a structured summary**: a deliberate distillation of what the old session learned that is still worth keeping, in a form the new session can build on. Structure matters — a rambling recap re-imports the confusion; a structured one transfers only the value:

```markdown
## Goal
Audit the payments service for double-charge risks.

## Established findings (still valid)
- Ledger writes are idempotent; verified against current code.
- The retry path in the old implementation lacked idempotency keys.

## Ruled out
- Queue-based redesign (team decision, 2026-12-20).
- Database-level locking (measured too slow under load).

## Open questions
- Does the new backoff logic reintroduce duplicate submissions?

## Next step
Review the rewritten retry module against the findings above.
```

Goal, valid findings, ruled-out paths, open questions, next step. That template works for handoffs between sessions exactly as it works for handoffs between agents and humans — because in every case, the receiver cannot see the original conversation and needs the state, not the transcript.

## Choosing the move

| Situation | Move |
| --- | --- |
| Continuing the same work; context mostly still true | Resume the named session, with a change briefing |
| Comparing approaches from one analysis | Fork per approach; synthesize the winner explicitly |
| Trying a risky direction you may abandon | Fork, so the main line stays clean |
| Prior results broadly stale or premises collapsed | Fresh session seeded with a structured summary |
| Goal has fundamentally changed | Fresh session; carry over only still-valid findings |
| Context bloated with dead ends steering reasoning | Fresh session plus summary of what was ruled out |

## Failure modes

- **Resuming as if nothing changed**, then watching CLD edit files based on remembered contents that no longer exist.
- **Trusting old tool results** — statuses, search results, test outcomes — without re-checking anything time-sensitive.
- **Forking without a comparison plan:** branches multiply, nobody synthesizes, and the work forks into confusion.
- **Expecting branches to merge themselves**, or expecting a resumed session to know about decisions made outside it.
- **Summaries that are transcripts in disguise:** dumping the whole history into a fresh session re-imports the staleness and bloat you were escaping.
- **Unnamed sessions:** a pile of indistinguishable saved contexts, none of which you dare resume because you cannot tell what they contain.

## Key takeaways

- A session is working memory across time; resume it, fork it, or replace it — deliberately, based on how accurate it still is.
- Named resumption continues long-running work with context intact; name sessions meaningfully and re-orient on resume.
- Forking branches independent explorations from a shared baseline for clean comparison; branches never merge themselves, so synthesize the winner explicitly.
- Staleness is uneven — files, tool results, decisions, and goals decay at different rates — so brief a resumed agent on exactly what changed and what still holds.
- When prior results are broadly out of date, start fresh with a structured summary: goal, valid findings, ruled-out paths, open questions, next step.

---

**Previous:** [1.6 Task decomposition strategies](../06-1-6-task-decomposition/README.md) · **Next module:** [Module 7: Domain 2 — Tool Design & MCP Integration](../../../07-domain-tool-design-mcp/README.md) · [Module overview](../../README.md)
