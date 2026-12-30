# 3.5 Apply iterative refinement techniques for progressive improvement

> **Source:** Task statement 3.5 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Structure work as a convergence loop — generate, observe against a criterion, feed back precisely, repeat — instead of demanding one-shot perfection.
- Use concrete input/output examples to pin down a transformation that prose keeps missing.
- Run test-driven iteration, where a failing suite is the referee for each round.
- Apply the interview pattern to surface requirements in an unfamiliar domain before implementing.
- Batch feedback correctly: interacting problems together, independent problems sequentially.

## The loop, and what makes it converge

Iterative refinement is not "keep asking until it looks right." A loop converges when three things exist: a **criterion** that distinguishes better from worse (tests, examples, a checklist), **feedback** that localizes the gap between current output and the criterion, and **rounds small enough** that each change's effect is attributable. Remove any leg and the loop wanders: no criterion means taste arguments; vague feedback means random walk; huge rounds mean you cannot tell which change helped.

The practical consequence: before the first round, invest in the criterion. Ten minutes writing examples or tests up front routinely saves an hour of "no, not like that" — because "that" was never specified.

## Technique 1: concrete examples over prose

When a transformation is described in prose and interpreted inconsistently, the prose is underspecified in ways you cannot see — every reader fills the gaps differently, including the model. Two or three input/output pairs close the gaps by demonstration. The model generalizes from examples the way an engineer generalizes from a worked case, including edge behavior you would not think to state.

Design examples deliberately rather than grabbing the first ones at hand:

- **One typical case** — the bread-and-butter transformation.
- **One boundary case** — empty input, maximum length, the value exactly at a threshold.
- **One counterexample or near-miss** — input that looks like it qualifies but must be handled differently. This is the example that teaches the boundary of the rule.

```text
Normalize customer names for display:
  "  ACME   INDUSTRIES, INC. "  -> "Acme Industries, Inc."
  "o'brien & sons llc"          -> "O'Brien & Sons LLC"
  "MCDONALD'S"                  -> "McDonald's"   (not "Mcdonald's")
  ""                            -> ""            (empty stays empty)
```

Four lines settle capitalization of suffixes, apostrophes, whitespace, and the empty case — each a paragraph of prose, and prose would still leave "Mc" ambiguous. When a specific edge case keeps coming out wrong across rounds, add *that case* with its expected output to the set instead of re-describing the general rule more loudly. The example set becomes a regression suite for the specification itself: keep it, and reuse it whenever the prompt or code changes.

## Technique 2: test-driven iteration

Write the test suite first — expected behavior, edge cases, error handling, performance bounds — then let CLD implement against it, sharing failures as they occur. The tests act as an objective referee: each round's feedback is not your impression but a list of exact gaps, each with expected and actual values. Convergence is visible as the failure count drops, and regressions are caught the round they are introduced rather than at the end.

Two disciplines make this work. First, **share failures verbatim** — the actual assertion output, stack trace, or diff — not a paraphrase. Paraphrasing filters out precisely the detail that localizes the bug. Second, **resist weakening tests to make a round pass.** If a test is genuinely wrong, change it explicitly and say why; silently editing the criterion destroys the loop's ability to converge. The same applies to non-code output: a checklist ("every finding cites a file and line; no finding repeats; severity uses our scale") is a test suite for prose.

## Technique 3: the interview pattern

In an unfamiliar domain, your problem is not specifying the solution — it is not knowing what the requirements are. Reverse the direction: ask CLD to interview you before implementing anything.

```text
I need a caching layer for our product catalog API, but I have not
designed one before. Before writing any code, interview me: ask the
questions whose answers would change the design. Ask a few at a time,
and explain briefly why each answer matters.
```

A good interview surfaces considerations you had not anticipated — invalidation strategy, staleness tolerance, thundering-herd behavior, what happens when the cache is down, whether prices may ever be stale — while they are still cheap to address. The "why each answer matters" clause is load-bearing: it turns questions into teaching, so your answers are informed rather than guesses. End the interview by asking for a summary of the decisions made; that summary becomes the specification, and often deserves a place in the repo or `CLD.md` so the next session inherits it.

The pattern also fits non-technical unknowns: a migration's rollback requirements, a report's real audience, a workflow's exception cases. Wherever you suspect your requirements have holes, let the model probe for them before it builds on them.

## Technique 4: batch feedback by interaction

How you group corrections determines whether rounds converge or oscillate:

| Situation | Strategy | Reason |
| --- | --- | --- |
| Problems interact (fixing one affects another) | Report all together, in one detailed message | Isolated fixes break each other; CLD needs the joint constraint |
| Problems are independent | Fix sequentially, one per round | Each change stays clean and attributable; regressions localize |
| One problem is blocking diagnosis of others | Fix the blocker first, alone | Feedback on the rest is noise until you can observe them |

"Interacting" is the key judgment. Layout complaints — spacing, alignment, hierarchy — interact, because moving one element reflows the rest; report them together with the overall effect you want. A typo, a wrong constant, and a missing log line do not interact; batching them into one round only muddies attribution.

Feedback quality matters as much as batching. The useful unit is **symptom + criterion + constraint**: "The export drops rows with null dates (symptom); every input row must appear exactly once (criterion); do not change the file format (constraint)." Compare "the export is wrong, fix it" — which invites a guess — and avoid prescribing a diagnosis you have not verified ("the join must be broken"), which anchors the model on your possibly-wrong theory. Report what you observed; let the criterion say what success is.

## Knowing when to stop, and keeping what you learned

Define the stopping condition with the criterion: all tests green, all examples reproduced, checklist satisfied. Without one, refinement continues into taste-polishing with diminishing returns — each round risks breaking what converged. When the criterion is met, stop, even if the output is not how you would have written it.

Finally, harvest the loop. Decisions discovered during refinement — the edge case that mattered, the constraint nobody had stated — are exactly the content `CLD.md` and path rules exist to hold (lessons 3.1 and 3.3). If you corrected the same misunderstanding twice, the correction belongs in configuration, not in a third correction. Likewise, if a session's context has filled with dead ends, a fresh session seeded with the distilled decisions often converges faster than continuing in the polluted one.

## Failure modes

- **Re-describing louder.** Repeating prose that was already misinterpreted, with emphasis. Switch medium: add an example.
- **Criterion drift.** Quietly relaxing tests or examples each round so output passes. The loop converges to wherever it started.
- **Everything-at-once feedback on independent issues.** One round, five changes, something regressed, nobody knows which.
- **Interview skipped in unfamiliar territory.** Fast implementation of the wrong requirements; the most expensive refinement is rework.
- **No stopping rule.** Rounds continue past the criterion into churn, and quality oscillates instead of settling.

## Key takeaways

- Refinement converges when there is a criterion, localizing feedback, and attributable rounds; invest in the criterion first.
- Examples beat prose: typical, boundary, and near-miss cases pin a transformation; add the failing case rather than re-describing the rule.
- Test-driven iteration makes failures the referee — share them verbatim and never quietly weaken the tests.
- The interview pattern reverses direction in unfamiliar domains, surfacing requirements while they are cheap; keep the decision summary.
- Batch interacting problems together, independent ones sequentially; phrase feedback as symptom + criterion + constraint.
- Stop at the criterion, and promote repeated corrections into `CLD.md` or rules so the next session starts converged.

---

**Previous:** [3.4 Determine when to use plan mode vs. direct execution](../04-3-4-plan-mode-vs-direct-execution/README.md) · **Next:** [3.6 Integrate CLD Code into CI/CD pipelines](../06-3-6-CLD-code-in-cicd/README.md) · [Module overview](../../README.md)
