# 3.4 Determine when to use plan mode vs. direct execution

> **Source:** Task statement 3.4 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Classify a task as plan-first or execute-directly using explicit dimensions rather than gut feel.
- Run a productive plan-mode session: what to ask for, what a good plan contains, and how to review and amend it.
- Use the Explore subagent to keep verbose discovery out of the main conversation in either mode.
- Combine the modes across a large task — plan, approve, execute in phases with checkpoints.
- Recognize the mid-task signals that mean "stop executing and plan" or "stop planning and execute."

## What the modes actually change

In direct execution, CLD reads, edits, runs commands, and iterates toward your request in one flow. In plan mode, CLD is restricted to read-only exploration — searching, reading, reasoning — and produces a plan for your approval before any file changes. The difference is not speed; it is *when commitment happens*. Direct execution commits to an approach implicitly, with the first edit, and every subsequent edit builds on that commitment. Plan mode makes the approach an explicit artifact you can inspect, argue with, and amend while changing your mind is still free.

That framing gives the decision rule: plan when the cost of committing to the wrong approach exceeds the cost of planning. Five dimensions drive that cost:

| Dimension | Favors direct | Favors plan |
| --- | --- | --- |
| Scope | One file, one function | Dozens of files, several packages |
| Ambiguity | One obvious implementation | Several valid approaches with real trade-offs |
| Reversibility | Trivially reverted, tests catch errors | Schema changes, public API changes, data migrations |
| Unknowns | You know the code involved | Unfamiliar subsystem; discovery may change the approach |
| Blast radius | Contained module | Auth, payments, anything other teams depend on |

Score honestly. A one-line change to a retry policy in the payments path is small in scope but high in blast radius and low in reversibility — plan it, or at minimum explore before editing. A mechanical rename across forty files is large in scope but unambiguous and easily verified — direct execution with a good test run is fine. The two-sentence test is a useful shortcut: if you cannot describe the complete change in two sentences, including what must *not* change, plan it.

## Worked examples

**Direct:** "Add a check in `validateToken` that rejects tokens whose `exp` is in the past, with a test." One function, clear behavior, existing tests verify it. Planning this would spend more attention than the change.

**Direct:** "Fix the failing `invoice-total` test; here is the stack trace." The failure localizes the problem; the test suite is the referee.

**Plan:** "Move session storage from cookies to Redis." Touches middleware, login, logout, tests, deployment config, and rollback strategy; at least two reasonable designs (server-side sessions vs. token denylist); a wrong commitment means rewriting half of it. Explore first, decide explicitly.

**Plan:** "Upgrade the ORM major version across the monorepo." Unknown unknowns dominate: deprecated APIs may lurk anywhere. The plan phase is largely an inventory — where are the breaking changes, in what order do packages migrate, what verifies each step.

## What a good plan contains

A plan worth approving has five parts, and asking for them explicitly improves what you get:

1. **Context** — what the exploration found: relevant files, current behavior, constraints discovered. This is where wrong assumptions surface cheaply. Read this section hardest; a plan built on a misreading of the codebase fails no matter how elegant the steps.
2. **Approach and alternatives** — the chosen design and, for real forks, the rejected option with the reason. If no alternative was considered on an architectural task, the exploration was shallow.
3. **Steps** — ordered, file-level changes, sequenced so the codebase stays working between steps where possible.
4. **Risks and unknowns** — what could break, what is still uncertain, what will be checked during execution.
5. **Verification** — the exact tests, commands, or manual checks that prove each stage, not "run the tests" in the abstract.

Reviewing a plan is an editing act, not a thumbs-up. Correct the context, veto an approach, add a constraint ("no new dependencies"), shrink the scope ("phase one is read-path only"). Every correction made here is one that does not have to be made against a half-finished diff. Then approve and let execution follow the plan as a shared map — deviations get discussed against the map rather than discovered after the fact.

## The Explore subagent: protecting the main context

Both modes depend on discovery, and discovery is verbose: dozens of searches and file reads, most of them dead ends. The Explore subagent isolates that work in a separate context and returns a summary. Delegate questions like "where is rate limiting enforced, and which routes bypass it?" or "map every caller of `legacyCharge()`" and the main conversation receives the answer without the archaeology. This matters most in long sessions, where raw exploration output crowds out the decisions you actually need to keep in view. It is the same principle as `context: fork` for skills (lesson 3.2): noisy work happens elsewhere; conclusions come home.

## Combining modes across a large task

Serious work rarely stays in one mode. A reliable rhythm:

1. **Plan** the whole change; approve the approach and phase boundaries.
2. **Execute phase one directly**, with its verification step. Small, well-specified phases do not need re-planning.
3. **Checkpoint**: compare reality against the plan. Did phase one reveal something that invalidates phase three? Amend the plan now, while it is still a document.
4. Repeat per phase. Re-enter plan mode whenever a phase turns out to contain an architectural decision in disguise.

The plan also serves as the handoff artifact if the session ends or context is compacted: a written approach survives where conversational intent does not. For multi-day work, save the approved plan into the repo or an issue.

## Switching signals

**Stop executing, start planning** when: edits keep expanding beyond the original scope; you are three files in and still discovering requirements; two approaches have been half-tried; or CLD's changes are locally sensible but you cannot state the overall design. Continuing converts uncertainty into rework.

**Stop planning, start executing** when: the plan's remaining unknowns can only be resolved by trying something; the plan is specifying code at a level of detail the execution will redo anyway; or the task has shrunk under exploration into something small and clear. A plan is a means to a decision, not a deliverable to polish.

## Failure modes

- **Planning trivial work.** Momentum dies, and worse, the team learns to skip plan mode entirely — including when it matters. Reserve it for where commitment is expensive.
- **Approving without reading the context section.** The most expensive plan failures are wrong-premise failures, and the premise is stated right there.
- **Direct execution as exploration.** Letting edits accumulate to "see what happens" on an architectural change produces a diff nobody can review and a design nobody chose.
- **Plan with no verification.** Steps without checks defer all discovery of breakage to the end, where it is most expensive.
- **Treating the plan as a contract.** New information during execution should amend it. The plan disciplines deviation; it does not forbid it.

## Key takeaways

- Plan mode moves commitment earlier and makes it explicit; use it when the cost of the wrong approach exceeds the cost of planning.
- Decide on scope, ambiguity, reversibility, unknowns, and blast radius — not file count alone. If you cannot describe the change in two sentences, plan it.
- A good plan states context, approach with alternatives, ordered steps, risks, and concrete verification; review the context section hardest.
- Delegate verbose discovery to the Explore subagent so the main conversation keeps the decisions, not the archaeology.
- Large work alternates: plan, execute a phase directly, checkpoint against the plan, amend, continue.
- Watch for switching signals in both directions; neither mode should run on autopilot.

---

**Previous:** [3.3 Apply path-specific rules](../03-3-3-path-specific-rules/README.md) · **Next:** [3.5 Apply iterative refinement techniques](../05-3-5-iterative-refinement/README.md) · [Module overview](../../README.md)
