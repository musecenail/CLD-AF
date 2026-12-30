# 4.6 Design multi-instance and multi-pass review architectures

> **Source:** Task statement 4.6 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain why self-review is structurally weak, and why sterner instructions or more thinking do not repair it.
- Design independent-instance review: what the reviewer receives, and what it deliberately does not.
- Split large reviews into per-file passes plus a cross-file integration pass, and merge findings without contradictions.
- Route findings by reported confidence, and calibrate that confidence against labeled outcomes over time.
- Decide when multi-instance review is worth its cost, and when a single pass suffices.

## Why self-review is weak

The tempting architecture is also the cheapest: generate the code or analysis, then ask the same session, "now critique your work." It feels like review. Structurally, it is not. The reviewing model retains the generation reasoning — the chain of choices, assumptions, and justifications that produced the output — and a mind (artificial or otherwise) that remembers why it made each decision is poorly placed to notice that a decision was wrong. The blind spots are not random; they are exactly where the original reasoning went astray, because the same reasoning now grades itself.

Note what does not fix this. Extended thinking gives the same context more compute, not a new perspective. Sterner instructions ("be brutally critical") change tone, not information — the reviewer still sees the justifications. The defect is shared context, so only removing the shared context repairs it.

## The independent instance

An **independent instance** receives the work product without the reasoning that produced it: the diff, the document, the analysis — plus the criteria to judge against (Lesson 4.1) — but not the generation conversation. It reviews with genuinely fresh eyes and catches subtler problems, for the same reason human peer review works: the reviewer did not fall in love with the approach, does not remember the discarded alternatives, and reads what is actually there rather than what was meant.

Design the handoff deliberately:

| Give the reviewer | Withhold |
| --- | --- |
| The artifact itself (diff, draft, extraction) | The generation conversation and reasoning |
| Explicit review criteria and severity anchors | The author's stated confidence or intentions |
| Relevant surrounding context (callers, spec, source docs) | Phrases like "I already checked X" |

That last row matters: telling the reviewer what was already verified anchors it away from exactly the places worth checking. Independence is a property of the input, so curate the input.

The same principle scales to multi-instance designs beyond a single reviewer: independent instances can review in parallel from different angles — one for security, one for correctness, one for spec compliance — each with criteria tuned to its lens. Specialization plus independence beats one generalist pass, provided you merge findings sensibly (below).

## Multi-pass beats one giant pass

Scale introduces a second failure mode. One review spanning forty files dilutes attention across all of them: early files get scrutiny, later files get skimmed, and findings contradict each other because the reviewer held file three's conventions while judging file thirty. Split the work by scope:

1. **Per-file passes** for local issues — correctness, security, comment contradictions — each pass small enough for full attention, each with the same explicit criteria.
2. **A cross-file integration pass** for what local passes cannot see: data flow between modules, a changed interface whose callers were not updated, a value validated in one place and trusted in another.

```python
def review_change(files, criteria):
    findings = []
    # Pass 1: local review, one focused instance per file.
    for f in files:
        findings += independent_review(
            artifact=f.diff,
            context=f.surrounding_code,
            criteria=criteria,
        )
    # Pass 2: integration review over the whole change,
    # given the diffs and the interface surface, not pass-1 findings.
    findings += independent_review(
        artifact=all_diffs(files),
        context=interface_summary(files),
        criteria=integration_criteria,  # data flow, contract breaks
    )
    return deduplicate_and_rank(findings)
```

Two details in that sketch are load-bearing. The integration pass does not receive pass-1 findings, so it is not anchored by them and can disagree — disagreements then surface in merging rather than being suppressed. And merging is a real step: deduplicate findings that multiple passes raised (agreement across independent passes is itself a confidence signal), resolve contradictions explicitly, and rank what remains. Unmerged multi-pass output is just several reports stapled together, with the contradictions left for the reader.

## Calibrate confidence, don't just collect it

Have the reviewer report confidence alongside each finding, then route by it:

- **High confidence** flows straight to the developer or downstream system.
- **Low confidence** goes to human eyes first, spending scarce reviewer capacity where judgment is actually needed.
- **Agreement across independent passes** can raise a finding's effective confidence; a lone low-confidence finding can be suppressed or sampled for audit.

Then close the calibration loop: on labeled outcomes — findings developers accepted or dismissed — compare stated confidence against actual correctness. If "high confidence" findings are right only 70% of the time, your routing threshold is misplaced and your criteria probably need work; if low-confidence findings are usually right, you are wasting human review. Confidence you never check is decoration; confidence you calibrate is an instrument. This is the same feedback discipline as Lesson 4.4, applied to review rather than extraction: `detected_pattern` plus outcome labels tell you which categories and confidence bands deserve trust.

## When is this worth it?

Multi-instance, multi-pass review costs more calls and more latency than a single self-review. Spend it where errors are expensive or subtle: security-sensitive changes, large diffs, generated analysis that decisions will rest on, extraction feeding financial systems. For a small, low-risk change, one independent pass with good criteria is plenty; for a throwaway draft, even self-review's weakness may be acceptable. The architectural skill is matching review strength to consequence — and never mistaking self-review for the strong end of that spectrum, however sternly it is prompted.

## Failure modes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Reviewer approves its own mistakes | Self-review with shared generation context | Independent instance; withhold the reasoning |
| Subtle issues missed in large changes | One diluted mega-pass | Per-file passes plus a cross-file integration pass |
| Contradictory findings in one report | Passes anchored on, or merged carelessly | Keep passes independent; deduplicate and resolve in an explicit merge step |
| Humans reviewing everything or nothing | Confidence collected but not routed on | Route by confidence; audit the bands |
| "High confidence" often wrong | Confidence never calibrated | Compare stated confidence to labeled outcomes; move thresholds, fix criteria |

## Key takeaways

- Self-review is structurally weak because the reviewer shares the reasoning that produced the work; instructions and extra thinking do not repair shared context.
- An independent instance, given the artifact and criteria but not the generation reasoning, reviews with fresh eyes.
- Split large reviews into per-file local passes and a cross-file integration pass, then merge findings explicitly.
- Route by reported confidence and calibrate it against accepted/dismissed outcomes.
- Match review strength to consequence — and never count self-review as strong review.

---

**Previous:** [4.5 Design efficient batch processing strategies](../05-4-5-batch-processing/README.md) · [Module overview](../../README.md)
