# 4.4 Implement validation, retry, and feedback loops for extraction quality

> **Source:** Task statement 4.4 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Design validation checks that catch semantic errors a schema cannot: arithmetic, cross-field rules, and source consistency.
- Write retries that carry the original document, the failed extraction, and the specific error — and bound them.
- Distinguish retryable format/structural failures from missing information that must be flagged, not retried.
- Build feedback fields into output — `detected_pattern`, self-check totals, conflict flags — so quality problems are visible in the data.
- Close the loop: turn dismissal and failure patterns into prompt, schema, and criteria improvements.

## Structure is the floor, validation is the test

Lesson 4.3 ended on a limit: a schema guarantees shape, not truth. Validation is where truth gets checked, and it operates at three levels:

1. **Schema validation** — types, required fields, enum membership. Mostly handled by tool use, but re-check at your boundary anyway; trust, then verify.
2. **Internal consistency** — fields against each other: line items sum to the stated total, end date after start date, `currency_detail` present exactly when currency is `"other"`, percentages within range.
3. **Source consistency** — extracted values against the document: does this vendor name actually appear in the text, is the total the one in the totals block rather than a subtotal mentioned in prose?

Each level catches errors the previous cannot. Most production extraction bugs live at levels two and three, which is why "it parsed" is never a sufficient quality bar.

## The specific retry

When validation fails, the recovery that works sends back three things: the original document, the failed extraction, and the **exact validation error**. Compare the two retry styles:

```text
Useless:  "That extraction was invalid. Please try again."

Useful:   "Your extraction failed validation: line_items sum to
           400.00 but stated_total is 450.00, a difference of 50.00.
           Recheck each line item against the document — a discount
           or fee line may have been missed — and extract again.
           Previous extraction: {...}  Document: {...}"
```

The useless version asks the model to guess again from scratch, and it often reproduces the same error or trades it for a new one. The useful version turns retry into correction: the model knows what is inconsistent, by how much, and where to look. Specificity is the whole mechanism — the error message is a prompt, so write it like one, with numbers, field names, and the likely place to recheck.

Bound the loop. Two or three attempts is a sane default; beyond that, marginal success collapses while cost and latency grow, and repeated failure usually signals a problem retry cannot fix. On final failure, route to a human queue or a flagged partial result — never silently accept the last attempt because the loop ended.

```python
def extract_with_retry(client, document, tool, validate, max_attempts=3):
    feedback = None
    for attempt in range(max_attempts):
        data = call_extraction(client, document, tool, feedback)
        errors = validate(data, document)   # list of specific strings
        if not errors:
            return {"status": "ok", "data": data, "attempts": attempt + 1}
        if any(e.startswith("MISSING:") for e in errors):
            # Information absent from source: retrying pressures
            # the model to fabricate. Flag instead.
            return {"status": "missing_information",
                    "data": data, "errors": errors}
        feedback = build_feedback(data, errors)  # doc + attempt + errors
    return {"status": "needs_review", "data": data, "errors": errors}
```

## The hard limit: retry cannot create information

The most important judgment in this lesson is telling two failure kinds apart:

| Failure kind | Example | Correct response |
| --- | --- | --- |
| Format / structural | Values in wrong fields, date in wrong format, items not summing to total | Retry with the specific error |
| Missing information | Field absent from the document; data in an attachment never provided; value in an external system | Return `null`, flag it, or request the missing source — do not retry |

Retrying absent information is worse than useless. Each repetition increases pressure to produce *something*, and a model cornered repeatedly will eventually supply a plausible fabrication that passes format checks. You have converted an honest gap into confident false data. Design for this at the schema level too (nullable fields, Lesson 4.3), and make your validator emit a distinct missing-information signal so the loop can stop immediately rather than burn attempts.

A subtler cousin: information present but genuinely ambiguous — two different totals, a date that could be issue or due. That is not retryable either; it is a `"unclear"` flag or a conflict marker for human resolution.

## Build feedback into the output

The best extraction systems make their own quality problems visible in the data, rather than relying on someone noticing downstream.

- **`detected_pattern` on each finding.** In a review tool, have each structured finding name the construct that triggered it (`"bare_except_swallow"`, `"comment_contradiction"`). When developers dismiss findings, you can aggregate dismissals by pattern and see exactly which constructs produce false positives. Anecdotes become data, and criteria revision (Lesson 4.1) gets a target.
- **Self-check fields.** Extract `calculated_total` (the model's sum of line items) alongside `stated_total`, so a discrepancy is visible in the record itself. Add `conflict_detected: boolean` plus a short note when the source contradicts itself. These fields cost a few tokens and surface errors at extraction time instead of in accounting weeks later.
- **Confidence with a destination.** A confidence field only earns its place if something routes on it — low-confidence records to human review, high-confidence straight through — and if you periodically check calibration against labeled outcomes (Lesson 4.6).

## Closing the loop

Retries fix individual records; feedback fixes the system. Aggregate validation failures and dismissals by type, and let the dominant classes drive changes: a recurring format error means the schema description or normalization rule needs sharpening; a recurring missing-field error means an upstream document source is incomplete; a recurring dismissed pattern means a criterion needs an exclusion or an example (Lesson 4.2). Track first-pass success rate as your headline metric — it is the number that prompt and schema improvements should move, and the number that decides whether batching at volume is safe (Lesson 4.5).

## Failure modes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Retry reproduces the same error | "Try again" with no specifics | Send document + failed attempt + exact error with numbers |
| Fabricated values after several attempts | Retrying missing information | Detect absence, return `null`/flag, stop the loop |
| Valid records, wrong totals downstream | No internal-consistency checks | Validate arithmetic and cross-field rules; add self-check fields |
| False positives argued from anecdotes | Findings carry no pattern label | Add `detected_pattern`; aggregate dismissals by pattern |
| Unbounded cost on hard documents | No attempt cap or exit route | Cap at 2–3 attempts; route failures to review |

## Key takeaways

- Validate at three levels: schema, internal consistency, and consistency with the source.
- Effective retries are specific: original document, failed extraction, and the exact error — correction, not re-guessing.
- Format and structural failures are retryable; missing information is not, and retrying it manufactures fabrication.
- Feedback fields (`detected_pattern`, self-check totals, conflict flags) make quality problems visible in the data itself.
- Aggregate failures to improve prompts and schemas; first-pass success rate is the metric that matters.

---

**Previous:** [4.3 Enforce structured output using tool use and JSON schemas](../03-4-3-structured-output-schemas/README.md) · **Next:** [4.5 Design efficient batch processing strategies](../05-4-5-batch-processing/README.md) · [Module overview](../../README.md)
