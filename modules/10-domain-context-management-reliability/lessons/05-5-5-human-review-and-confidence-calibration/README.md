# 5.5 Human review and confidence calibration: measure before you automate

> **Source:** Domain 5 of the [CLD Certified Architect – Foundations certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written for this repository, teaching the same territory in new words with new examples; they are not a copy of Anthropic's content.

## Objectives

After this lesson you should be able to:

- Explain why aggregate accuracy is a misleading basis for reducing human review.
- Measure accuracy by segment — document type, field, source — and find the slices that hide inside a good average.
- Audit trusted output with stratified random sampling so novel error patterns surface.
- Calibrate model confidence against labeled outcomes before using it to route work.
- Allocate reviewer capacity where it changes outcomes: low calibrated confidence and contradictory sources first.

## The 97% trap

Consider a document-extraction pipeline — invoices in, structured fields out — reporting 97% overall accuracy. That number feels like permission to remove humans from the loop. It is not, because an average is a place where problems hide.

Suppose the pipeline handles three document types. Clean digital invoices, 80% of volume, extract at 99.5%. Scanned invoices manage 95%. Handwritten delivery notes, 5% of volume, extract at 65% — failing a third of the time. Blend them and you get your reassuring 97%, while one segment quietly produces garbage that downstream systems trust. Or the weakness is a field rather than a document type: totals are read correctly except when they appear in a footnote, where they are systematically misread. The average stays pretty; a specific, important slice bleeds.

The aggregate number answers the question "how often are we right overall?" The decision to reduce review needs a different answer: "where are we wrong, how badly, and would we notice?"

## Measure by segment

Before reducing review anywhere, break accuracy down by every dimension along which failure could concentrate:

- **By document/input type** — format, source system, language, scan quality.
- **By field** — each extracted value has its own error profile; identifiers and amounts deserve separate scrutiny from free-text descriptions.
- **By source or sender** — one vendor's invoice layout may defeat the extractor while everyone else's sails through.
- **By value range** — large amounts, unusual dates, and edge-case categories often fail at higher rates, and they are exactly where errors cost most.

Segment measurement converts a vibe ("97%, ship it") into a map: these segments are safe to automate, these need review, these need fixing before either. It also prevents the classic regression where a model or prompt change improves the average while wrecking one segment — invisible until a customer in that segment complains.

A minimal segment report is not elaborate:

```python
from collections import defaultdict

def segment_accuracy(records):
    # records: dicts with segment, correct (bool) from labeled review
    stats = defaultdict(lambda: [0, 0])
    for r in records:
        stats[r["segment"]][0] += r["correct"]
        stats[r["segment"]][1] += 1
    for seg, (ok, total) in sorted(stats.items()):
        print(f"{seg:30s} {ok}/{total}  {ok/total:.1%}")
```

The tooling is trivial. The discipline — refusing to look only at the blended number — is the whole lesson.

## Audit what you trust: stratified sampling

Segment metrics tell you about errors you have already labeled. But error patterns change: a new document layout appears, a source system updates its template, the model version shifts. If you only review what your routing already flags as risky, you will only ever find the errors you already imagine.

The countermeasure is ongoing audit of *trusted* output: take a random sample of high-confidence, auto-approved results and have humans check them. Make it **stratified** — sampled proportionally (or deliberately over-sampled) across segments — so that small segments are actually represented instead of drowned by the majority class. A pure random sample of a pipeline that is 80% clean digital invoices mostly re-verifies the segment you already trust.

Stratified audit serves two purposes. It is an early-warning system for novel failure modes, and it is the source of labeled data that keeps your segment metrics and calibration honest over time. Budget for it permanently, the way you budget for monitoring; a pipeline with no audit sampling is flying on instruments that were calibrated once, at launch, under conditions that no longer exist.

## Confidence is not accuracy until calibrated

A natural routing design: ask the model for a confidence score per field, send low-confidence items to reviewers, auto-approve the rest. The instinct is good; the catch is that raw confidence means little until you know what it corresponds to.

**Calibration** is the comparison of stated confidence against actual correctness on labeled data. Bucket past extractions by stated confidence — 50–60%, 60–70%, and so on — and measure the real accuracy in each bucket:

| Stated confidence | Actual accuracy (example) |
|---|---|
| 50–70% | 58% |
| 70–85% | 74% |
| 85–95% | 88% |
| 95–100% | 93% |

In this example the model is systematically overconfident: "95%+" really means 93%, and the 85–95 band means 88%. That is usable information — once you know the mapping, you can set thresholds on *actual* risk. But a threshold chosen on uncalibrated confidence ("auto-approve above 90%") is decoration: it encodes an assumption about what the score means that nobody checked. Recall lesson 5.2's warning about escalating on self-reported confidence; calibration is what turns that unreliable signal into a legitimate routing input.

Practical notes:

- Calibrate **per segment** where volume allows; confidence may be well calibrated on digital invoices and meaningless on handwriting.
- Re-calibrate after model, prompt, or input-mix changes. Calibration is a property of a system at a time, not a permanent trait.
- Where the model offers no native score, proxies exist — agreement across independent samples, presence of supporting excerpts, validation-rule pass/fail — but they need the same calibration treatment before they route anything.

## Routing reviewer capacity where it matters

Human review is the scarcest, most expensive component in the system. The goal is neither maximum automation nor maximum review, but a measured allocation of attention to where errors are likely *and* costly:

1. **Low calibrated confidence** goes to reviewers first — that is where mistakes concentrate.
2. **Contradictory sources** — two documents, or a document and a database, disagreeing on a value — go to reviewers even at high stated confidence, because contradiction is itself evidence something is off.
3. **High-cost fields** (amounts, account identifiers, dates with legal effect) get stricter thresholds than low-cost ones; a wrong description field and a wrong payment amount are not the same incident.
4. **Weak segments** identified by segment metrics stay in review until fixed, regardless of their confidence scores.
5. **A stratified audit slice** of everything auto-approved, forever, to catch what routing misses.

Thresholds should be set from the cost side: what error rate, in this segment, at this field, is acceptable given what a mistake costs and what review costs? That framing produces different thresholds in different places, which is correct — uniform thresholds are usually a sign nobody did the arithmetic.

## Reducing review safely: the sequence

1. Measure accuracy by segment on labeled data.
2. Calibrate confidence per segment.
3. Set routing thresholds from error costs; keep weak segments in review.
4. Automate the segments that earn it, with stratified audit running from day one.
5. Watch segment metrics and audit results; a degrading segment goes back into review without drama.

Skipping to step 4 on the strength of an aggregate number is how the 97% trap springs.

## Failure modes

- **Aggregate-accuracy automation.** The average hides a failing segment until it surfaces as customer harm.
- **Uncalibrated thresholds.** "Above 90% confidence" auto-approves at an unknown true error rate.
- **Reviewing only the flagged.** Novel error patterns in trusted output are never sampled, so never seen.
- **Unstratified audit.** The sample mirrors the majority class and re-confirms what was already safe.
- **Calibrate once, trust forever.** Model or input changes silently invalidate the mapping.
- **Uniform thresholds.** Cheap fields and catastrophic fields treated alike; reviewer capacity spent where it changes nothing.

## Key takeaways

- Aggregate accuracy hides weak segments; measure by document type, field, source, and value range before reducing review.
- Audit trusted output with stratified random sampling — it finds the errors you did not imagine and keeps metrics honest.
- Raw confidence is not accuracy. Calibrate it against labeled outcomes, per segment, and re-calibrate after changes.
- Route reviewers to low calibrated confidence, contradictory sources, high-cost fields, and weak segments — attention where it changes outcomes.

---

**Previous:** [5.4 Context in large codebase exploration](../04-5-4-context-in-large-codebase-exploration/README.md) · **Next:** [5.6 Provenance and uncertainty in synthesis](../06-5-6-provenance-and-uncertainty-in-synthesis/README.md)
