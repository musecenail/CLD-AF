# 4.2 Apply few-shot prompting to improve output consistency and quality

> **Source:** Task statement 4.2 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Decide when few-shot examples will fix an inconsistency that longer instructions cannot.
- Choose two to four targeted examples that teach a decision boundary rather than restating easy cases.
- Include the reasoning in each example so the underlying judgment, not just the label, transfers to novel inputs.
- Use examples to carry output format, and combine them with explicit criteria and schemas.
- Diagnose example sets that mislead: unrepresentative, unbalanced, or accidentally teaching a shortcut.

## Why showing beats telling

Instructions describe a decision; examples demonstrate it. That difference matters most exactly where instructions struggle: ambiguous inputs where two actions both look defensible. Prose rules for such cases tend to grow into nested exceptions ("route billing issues to Billing, unless the customer also mentions damage, in which case..."), and every added clause interacts with the others in ways nobody tested. A worked example sidesteps the clause-stacking: it shows one real input, the chosen action, and why that action won. CLD generalizes from the demonstration, inferring the boundary you intended and applying it to inputs you never enumerated.

This is the central trade: instructions enumerate, examples generalize. When you catch yourself writing the fourth paragraph of clarifications to fight inconsistency, that is the signal to stop writing prose and write examples instead.

## Targeted, not comprehensive

The qualifier that makes few-shot work is *targeted*. Examples of easy cases waste context and teach nothing — the model already handles them. Spend your two to four examples on the seams:

- **Ambiguous routing.** A support request mentioning both a double charge and a cracked screen. The example shows it split into two tickets — Billing for the charge, Hardware for the damage — with a note explaining that one message can contain two independent issues. Without the example, the model tends to pick the first-mentioned problem and drop the other.
- **Acceptable pattern vs. real bug.** In code review, a bare `except:` that logs and re-raises, matching the codebase convention, shown as *not* a finding — beside a similar-looking bare `except:` that silently swallows the error, shown as a finding. The pair teaches the boundary; either example alone teaches a crude rule ("bare except is fine" / "bare except is bad") that produces errors in both directions.
- **Data hiding in varied formats.** In extraction, one document stating a measurement inline in prose, another in a table, a third as an informal aside. Examples spanning those shapes teach the model to search the whole document rather than only the section where data "should" live, which fixes the classic empty-field failure where a required value was present but in an unexpected place.

Notice the pattern: each example set is chosen from observed failures, not imagined ones. Mine your error logs and dismissed findings for the cases that actually flip-flop, and build examples from those.

## Reasoning is the payload

An example with only input and label teaches pattern-matching. An example that includes *why* teaches judgment:

```text
Example:
Input: "Charged twice for March, and the replacement unit arrived
        with a cracked corner."
Decision: Create two tickets: Billing (duplicate charge) and
          Hardware (shipping damage).
Why: The two problems have different owners and different fixes;
     combining them guarantees one is forgotten. Split whenever
     issues are independently resolvable, even in one message.

Example:
Input: "Charged twice for March; please refund to the card on file."
Decision: Create one Billing ticket.
Why: A single problem with a requested remedy is one issue,
     however many sentences describe it.
```

The contrast pair is doing heavy lifting: together they define the boundary (independent resolvability), which neither defines alone. When you write examples, prefer pairs or triples that differ in the one feature that should change the decision. That is how a boundary gets taught rather than a list memorized.

## Examples carry format for free

Describe an output structure in prose — "each finding should include location, issue, severity, and suggested fix" — and you get roughly that, with drift: fields renamed, order shuffled, severity occasionally spelled out. Show two findings already in the structure and the output locks onto it, because imitation is more reliable than instruction-following for surface form.

```text
Finding format, shown by example:

- location: src/billing/retry.py:88
  issue: Retry loop has no backoff; a down dependency gets
         hammered at full rate.
  severity: major
  suggested_fix: Exponential backoff with jitter, capped at 30s.

- location: src/api/users.py:41
  issue: Endpoint returns records without checking the caller's
         tenant.
  severity: critical
  suggested_fix: Filter by caller tenant before serializing.
```

Format-by-example pairs well with the other techniques in this domain: explicit criteria (4.1) say what counts, examples show the boundary and the shape, and a schema (4.3) enforces the shape mechanically when software consumes it. They are complements, not substitutes — examples improve judgment even inside a schema-constrained call.

## Choosing and maintaining an example set

| Decision | Guidance |
| --- | --- |
| How many | Two to four targeted examples; more rarely helps and costs context on every call |
| Which cases | Observed ambiguous failures, especially contrast pairs differing in one decisive feature |
| Include reasoning? | Yes — the why is what generalizes |
| Where from | Real inputs, lightly anonymized; synthetic examples risk teaching a cleaner world than production |
| When to revise | When a new failure class appears, or an example's decision would no longer be made today |

Two maintenance traps deserve names. First, **stale examples**: if policy changes and the examples still demonstrate the old decision, they will out-argue your updated prose, because demonstrations beat descriptions. Treat examples as code — version them with the prompt and review them when rules change. Second, **accidental shortcuts**: if every "split into two tickets" example happens to contain the word "and," the model may learn the word, not the principle. Vary surface features across examples so only the intended boundary is consistent.

Also watch balance. If three of four examples end in "escalate," you have taught a prior, not a boundary, and borderline cases will tip toward escalation. Keep outcomes roughly even unless the real distribution genuinely is skewed and you want that prior.

## Failure modes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Inconsistency survives longer instructions | Ambiguity that prose cannot pin down | Add targeted contrast-pair examples from real failures |
| Model copies example wording into unrelated outputs | Examples too similar to each other | Vary surface form; keep only the decision feature constant |
| New policy ignored | Stale examples demonstrating the old rule | Update examples whenever the rule changes |
| Borderline cases all tip one way | Unbalanced example outcomes | Balance decisions across the set |
| Format still drifts | Structure described, never shown | Show two outputs in the exact structure (or enforce with a schema) |

## Key takeaways

- When detailed instructions produce inconsistent results, targeted examples are the strongest consistency lever.
- Choose two to four examples from ambiguous, observed failures — especially contrast pairs that define a boundary.
- Include the reasoning; the why is what transfers to novel patterns.
- Examples carry output format almost for free and complement explicit criteria and schemas.
- Maintain examples like code: refresh them when policy changes, vary surface features, and keep outcomes balanced.

---

**Previous:** [4.1 Design prompts with explicit criteria to improve precision and reduce false positives](../01-4-1-explicit-criteria/README.md) · **Next:** [4.3 Enforce structured output using tool use and JSON schemas](../03-4-3-structured-output-schemas/README.md) · [Module overview](../../README.md)
