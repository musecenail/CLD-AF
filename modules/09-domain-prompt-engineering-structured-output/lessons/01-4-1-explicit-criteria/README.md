# 4.1 Design prompts with explicit criteria to improve precision and reduce false positives

> **Source:** Task statement 4.1 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain why admonitions such as "be conservative" fail to change model behavior in any predictable direction.
- Rewrite vague review instructions as decidable categories with explicit inclusions and exclusions.
- Define severity levels with concrete anchors so classification is stable across runs.
- Reason about precision as a trust budget, and decide when disabling a noisy category is the right move.
- Measure false positives per category and use that data to revise criteria instead of adding adjectives.

## The mental model: a mood is not a rule

Suppose a code-review prompt ends with "Be conservative and only report high-confidence issues." It reads like a precision control. It is not one, because it gives CLD nothing to decide *with*. Conservative compared to what baseline? High confidence by what test? The model must still invent its own threshold for every candidate finding, and invented thresholds drift — between files, between runs, between phrasings of the same diff. The instruction changes the tone of the output more than its contents: findings get hedged ("this might potentially...") while the same borderline items keep appearing.

The same defect hides in "be thorough," "be careful," "flag anything suspicious," and "use your best judgment." Each sounds like guidance and contains zero decision criteria. A prompt that asks for judgment must supply the standard the judgment is exercised against. When it does not, you have not configured a reviewer; you have hired an improviser and asked it to improvise cautiously.

Explicit criteria work for a mechanical reason: they make each candidate finding *decidable*. Given a stated category, the model can test a candidate against it — does this behavior contradict the comment above it, yes or no? Decidable tests produce consistent decisions. Moods produce consistent-sounding prose.

## From adjectives to categories

The rewrite pattern has three parts: what to report, what to skip, and the test that separates them.

```text
Weak:
  Review this diff. Be conservative; only flag high-confidence problems.

Strong:
  Review this diff and report only these categories:
  1. Correctness bugs: code whose behavior differs from what its
     name, comments, or callers clearly expect.
  2. Security issues: unvalidated input reaching a query, shell, or
     HTML output; secrets in code or logs; missing authorization
     checks on new endpoints.
  3. Comment/code contradictions: flag a comment only when the
     behavior it claims contradicts what the code actually does.
  Do not report: naming or formatting preferences, missing tests
  unless a changed branch has no coverage at all, or patterns that
  appear unchanged elsewhere in this codebase.
```

Notice what each line does. Category 3 is the sharpest: "check comments are accurate" invites opinions about wording, while "flag only when claimed behavior contradicts actual behavior" is a test with a yes/no answer. The exclusion list is equally load-bearing. Most false positives in review tools are not hallucinations; they are true-but-unwanted observations — a naming preference is real, just not wanted. Naming the unwanted classes explicitly removes them far more reliably than asking for restraint in general.

A useful self-check while writing criteria: for each category, can you imagine two competent reviewers applying it to the same diff and mostly agreeing? If not, the category is still an adjective in disguise. "Performance problems" fails this test; "a database query inside a loop over user-controlled input, or an unbounded fetch with no limit" passes it.

## Severity needs anchors, not labels

Ask for critical/major/minor with no definitions and the labels become relative to whatever else is in the diff: a mediocre diff gets a "critical" because something must be worst, and a terrible diff demotes real dangers to "major." Classification drift then breaks everything downstream — triage queues, merge gates, trend charts.

Anchor each level to a concrete example and a consequence:

| Level | Definition | Anchor example |
| --- | --- | --- |
| Critical | Exploitable, data-losing, or breaks production behavior for many users | New endpoint returns another tenant's records |
| Major | Wrong behavior on a realistic path, or a security weakness needing another condition | Retry loop with no backoff hammering a dependency |
| Minor | Wrong only on edge inputs, or maintainability debt with a clear fix | Error message names the wrong field |

The anchor does the calibration work. CLD matches a candidate against the examples rather than inventing a scale per run, and your team can argue about the anchors once, in the prompt, instead of arguing about every finding forever.

## Precision is a trust budget

Why optimize precision so aggressively, even at some cost to recall? Because the consumer of findings is a human whose trust is asymmetric and shared across categories. A reviewer that flags ten real bugs and thirty imaginary ones earns no credit for the ten; developers learn the base rate, skim everything, and eventually disable or ignore the tool. Worse, one noisy category poisons the accurate ones beside it — if "comment contradictions" is usually nonsense, the security findings in the same report get dismissed unread.

This yields a counterintuitive but correct operational move: **temporarily disable a high-false-positive category** while you improve its criteria offline. A smaller report that people believe outperforms a larger one they have learned to dismiss. Re-enable the category only when you can demonstrate precision on real diffs, not when the new wording merely sounds stricter. The same logic applies per severity level: if "minor" is mostly noise, suppressing minors entirely can raise the value of the whole system.

Treat this as a budget you spend deliberately. Every category you enable spends developer attention; it should repay that attention with findings they act on.

## Measuring and iterating

Criteria are hypotheses; dismissal data is the experiment. That requires findings to carry enough structure to analyze — at minimum the category and the pattern that triggered it (Lesson 4.4 develops this). With that, iteration becomes arithmetic instead of vibes:

```python
from collections import Counter, defaultdict

def precision_by_category(findings):
    """findings: dicts with 'category' and 'outcome' in
    {'accepted', 'dismissed'} from developer triage."""
    totals, accepted = Counter(), Counter()
    for f in findings:
        totals[f["category"]] += 1
        if f["outcome"] == "accepted":
            accepted[f["category"]] += 1
    return {
        cat: (accepted[cat], totals[cat], accepted[cat] / totals[cat])
        for cat in totals
    }

# Example read: {'security': (41, 45, 0.91),
#                'comment_contradiction': (6, 38, 0.16)}
# -> keep security as is; disable or rewrite comment_contradiction.
```

Then change one thing at a time: tighten a definition, add an exclusion for the dominant dismissal pattern, sharpen an anchor — and re-measure on the same kind of diffs. Changing the whole prompt at once leaves you unable to say what helped.

## Failure modes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Borderline findings keep appearing, now hedged | "Be conservative" with no categories | Replace adjectives with decidable categories and exclusions |
| Severity labels drift between runs | Levels named but undefined | Define each level with a consequence and an anchor example |
| Developers ignore the whole report | One noisy category poisoning trust | Disable that category, fix criteria offline, re-enable on evidence |
| True-but-unwanted observations dominate | No exclusion list | Name the unwanted classes explicitly |
| Criteria keep growing, precision flat | Adding prose instead of measuring | Track precision per category; change one criterion at a time |

## Key takeaways

- "Be conservative" is a mood, not a rule: without a stated standard, the model invents thresholds that drift.
- Explicit criteria make findings decidable — report these categories, skip those classes, apply this test.
- Severity levels need concrete anchors, or classification becomes relative to each diff.
- Precision protects a shared trust budget; one noisy category can destroy belief in accurate ones, so disabling it temporarily is often the expert move.
- Measure false positives per category and iterate on evidence, not adjectives.

---

**Next:** [4.2 Apply few-shot prompting to improve output consistency and quality](../02-4-2-few-shot-prompting/README.md) · [Module overview](../../README.md)
