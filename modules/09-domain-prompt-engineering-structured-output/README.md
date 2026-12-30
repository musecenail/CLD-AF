# Module 9: Domain 4 — Prompt Engineering & Structured Output

This module turns from the machinery around CLD to the words themselves, and to a question that separates casual use from professional practice: how do you ask CLD for output that is precise, consistent, and usable by your software — not just readable by you? The first half is judgment: flagging real problems without crying wolf, consistently. The second half is structure: output your systems can consume directly, validated and recovered when it falls short, produced at batch scale when patience is cheaper, and reviewed by instances that can actually catch mistakes. The theme throughout: replace vague hopes with explicit criteria, and fragile parsing with enforceable structure.

> **Source:** [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material, not a copy of Anthropic's course content.

## Table of contents

- [Domain map](#domain-map)
- [4.1 Explicit criteria for precision](#41-design-prompts-with-explicit-criteria-to-improve-precision-and-reduce-false-positives)
- [4.2 Few-shot prompting](#42-apply-few-shot-prompting-to-improve-output-consistency-and-quality)
- [4.3 Structured output with tool use and JSON schemas](#43-enforce-structured-output-using-tool-use-and-json-schemas)
- [4.4 Validation, retry, and feedback loops](#44-implement-validation-retry-and-feedback-loops-for-extraction-quality)
- [4.5 Batch processing strategies](#45-design-efficient-batch-processing-strategies)
- [4.6 Multi-instance and multi-pass review](#46-design-multi-instance-and-multi-pass-review-architectures)
- [Common mistakes](#common-mistakes)
- [Recap](#recap)

## Domain map

| Task statement | In one line |
| --- | --- |
| 4.1 Explicit criteria | Decidable categories and severity anchors beat "be conservative"; precision protects trust. |
| 4.2 Few-shot examples | Targeted examples for ambiguous cases teach judgment that generalizes, and carry format. |
| 4.3 Structured output | Tool use with schemas guarantees shape; optional fields and escape hatches keep it honest. |
| 4.4 Validation & retry | Specific error feedback powers retries that work; missing information must be flagged, not retried. |
| 4.5 Batch processing | Half the cost for patient work, planned honestly against deadlines. |
| 4.6 Review architectures | Independent, multi-pass, confidence-calibrated review catches what self-review cannot. |

## 4.1 Design prompts with explicit criteria to improve precision and reduce false positives

### Why "be conservative" does nothing

Ask CLD to review code and add, helpfully: "be conservative, only report high-confidence findings." It sounds like exactly the instruction that should improve precision. In practice it barely changes anything. The model has no definition of *conservative* — conservative relative to what? It cannot calibrate against a standard you never stated, so the instruction becomes decoration: a mood rather than a rule. The same holds for "be thorough," "be careful," and "use your best judgment." These phrases feel like guidance but contain no decision criteria, and decisions are what you actually need.

### Decidable criteria

Explicit criteria work because they can be tested. Instead of "be conservative":

> Report bugs, security issues, and behavior that contradicts the code's own comments. Skip minor style points, naming preferences, and patterns established elsewhere in this codebase.

Now every potential finding can be checked against a stated category. The sharpest version defines what counts with a concrete test: not "check that comments are accurate" (vague), but "flag a comment only when the behavior it claims contradicts what the code actually does" (checkable).

Severity levels need the same treatment. Ask for critical/major/minor without definitions and classification drifts from run to run. Define each level with a concrete example — *this* kind of issue is critical, and here is what one looks like — and consistency follows, because the model matches against anchors instead of inventing thresholds each time.

### Precision is the product

Why does this matter so much? Trust, and trust is asymmetric. A tool flagging ten real problems and thirty imaginary ones gets no credit for the ten; developers learn that most findings are noise and ignore all of them. One high-false-positive category poisons confidence in every accurate category alongside it.

So sometimes the expert move is counterintuitive: **temporarily disable the noisy category**, restoring trust in what works, improve its criteria offline, and re-enable it only when precision is proven. Shipping a smaller set of findings people believe beats shipping a larger set they have learned to dismiss.

## 4.2 Apply few-shot prompting to improve output consistency and quality

When detailed instructions alone produce inconsistent results, showing beats telling. Few-shot examples are the strongest consistency lever you have — with one qualifier: they must be **targeted**.

You do not need examples of easy cases the model already handles. You need two to four examples chosen for the ambiguous cases, where two actions both look plausible, showing which one wins and — crucially — *why*:

- In a support agent: a request mentioning both a billing problem and a damaged item, demonstrating how to split it into two issues rather than choosing one.
- In code review: a pattern that looks like a bug but is an established local convention, shown as acceptable, beside a similar pattern that genuinely is a bug. This teaches the boundary between acceptable patterns and real issues, cutting false positives while still generalizing.
- In extraction: documents with inline citations versus bibliographies, methodology sections versus embedded details, informal measurements versus formal ones — teaching the model to find data wherever it hides, and fixing empty/null extraction of required fields.

Examples also carry **format** almost for free. Describe a finding's structure in prose (location, issue, severity, suggested fix) and you get it approximately, with drift. Show two findings in that structure and the output locks on.

Deeper still, the model generalizes: it infers the underlying judgment and applies it to novel patterns rather than matching only the cases you specified. Examples teach a boundary, not a list. So when your instructions keep growing to fight inconsistency, stop and write examples instead.

## 4.3 Enforce structured output using tool use and JSON schemas

### From hoping to guaranteeing

Suppose your software needs data out of CLD: an invoice total, a list of findings, fields from a contract. The naive approach asks for JSON in the prompt and parses hopefully. Sometimes you get clean JSON; sometimes JSON wrapped in explanation, or with a trailing comma, or truncated — and your parser breaks in production at the worst moment.

The reliable approach is **tool use with a schema**. Define an extraction tool whose input schema describes exactly the data you want — field names, types, required versus optional — and CLD returns its answer as a structured tool call. You read the data from that call. Structure is enforced by the mechanism, not requested in prose, so JSON syntax errors essentially disappear.

```json
{
  "name": "extract_invoice",
  "description": "Extract structured data from an invoice document.",
  "input_schema": {
    "type": "object",
    "properties": {
      "vendor": { "type": "string" },
      "invoice_date": { "type": ["string", "null"], "description": "ISO 8601 date, or null if not stated" },
      "currency": { "type": "string", "enum": ["USD", "EUR", "GBP", "other"] },
      "currency_detail": { "type": ["string", "null"], "description": "Required when currency is 'other'" },
      "line_items": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "description": { "type": "string" },
            "amount": { "type": "number" }
          },
          "required": ["description", "amount"]
        }
      },
      "stated_total": { "type": "number" },
      "confidence": { "type": "string", "enum": ["high", "medium", "unclear"] }
    },
    "required": ["vendor", "line_items", "stated_total"]
  }
}
```

### `tool_choice` controls the strength of the guarantee

- `"auto"` — the model may reply in plain text instead of calling your tool. Fine for conversation, fatal for a pipeline.
- `"any"` — the model must call *some* tool but chooses which. Right when several extraction schemas exist and the document type is unknown in advance.
- Forced (`{"type": "tool", "name": "extract_metadata"}`) — guarantees a particular extraction runs first, before enrichment steps that depend on it.

### Schema design is a craft

State the honest limit plainly: **schemas eliminate syntax errors, not semantic ones.** Perfectly valid JSON can still be wrong — line items that don't sum to the total, a date in the amount field, a value faithfully extracted from the wrong paragraph. Structure guarantees shape, never truth.

Design choices that keep structure honest:

- **Optional/nullable fields** when source documents may not contain the information. This is a defense against fabrication: a required field the document never mentions corners the model into inventing a plausible value, while a nullable field lets it honestly return `null`.
- **`"unclear"` enum values** for genuinely ambiguous cases, instead of forcing a confident classification.
- **`"other"` plus a detail string** so categories can extend without forcing misclassification.
- **Format normalization rules** alongside the schema — how to handle inconsistent dates, currencies, and units — because real documents are gloriously inconsistent and your downstream systems are not.

## 4.4 Implement validation, retry, and feedback loops for extraction quality

Structure gets you well-shaped data. Validation tells you whether to trust it, and retry loops are how you recover when you cannot.

### The specific retry

The effective retry sends back three things: the original document, the failed extraction, and the **exact validation error**. "Try again" wastes a round trip; "the line items sum to 400 but the stated total is 450 — recheck the third item" usually lands, because the model can correct itself rather than guess again from scratch.

### The hard limit of retry

Retries cannot create information. If the required data simply is not in the source — it lives in an attachment you never provided — asking again cannot help, and worse, repeated asking pressures the model toward fabrication. Learn to distinguish the two failure kinds:

| Failure kind | Example | Retry? |
| --- | --- | --- |
| Format / structural | Values in wrong fields, mismatched date format, sums that don't add up | Yes — with the specific error |
| Missing information | Field absent from the document, data in an unprovided external source | No — return `null`, flag it, or request the missing source |

### Build feedback into the output

Design output so its quality problems are visible in the data itself:

- A **`detected_pattern`** field on each structured finding, so when developers dismiss findings, you can analyze dismissal patterns systematically — turning false positives from anecdotes into data about which constructs trigger them.
- **Self-check fields**: extract `calculated_total` alongside `stated_total`, add a `conflict_detected` boolean for self-contradicting sources. Discrepancies surface at extraction time, not in accounting weeks later.

## 4.5 Design efficient batch processing strategies

Not every workload needs an answer in seconds. Overnight reports, weekly audits, nightly test generation, bulk document extraction — these are latency-tolerant, and the **Message Batches API** rewards patience: roughly **50% lower cost** in exchange for a processing window of **up to 24 hours**, with no guaranteed latency inside that window.

The matching rule is simple:

- **Blocking workflows** (a pre-merge check a developer is waiting on) → synchronous API.
- **Non-blocking, latency-tolerant work** → batch API, where savings are substantial at volume.

Plan the timing honestly. If results are due within 30 hours and a batch can take 24, submitting every 4 hours keeps even the worst case inside the deadline; submitting once a day does not. Submission frequency is a function of your SLA minus the worst-case window.

Two constraints shape design:

1. **No multi-turn tool calling inside a batch.** There is no conversation within a batch request, so each request must be self-contained, with everything it needs included up front.
2. **Every request carries a `custom_id`** so responses can be matched to requests, failures resubmitted individually rather than wholesale, and oversized documents chunked and retried on their own.

One more habit: refine your prompt on a small sample set before batching ten thousand documents. Discovering a systematic extraction flaw after a full batch means paying to redo it; discovering it on fifty samples costs almost nothing. Maximize first-pass success before volume, not after.

## 4.6 Design multi-instance and multi-pass review architectures

### Why self-review is weak

The tempting approach is asking the same session that generated code or analysis to critique it. It is structurally weak: the model retains its generation reasoning — the chain of choices that produced the output — and is reluctant to question decisions it remembers making. Extended thinking and sterner instructions don't fix this; the blind spot is the shared context itself.

An **independent instance**, given the work without the reasoning that produced it, reviews with genuinely fresh eyes and catches subtler problems. Same principle as human peer review, same reason.

### Multi-pass beats one giant pass

Scale adds a second dimension. One review spanning many files dilutes attention, and findings from early files contradict findings from later ones. Split it:

1. **Per-file passes** for local issues — each with a coherent, focused scope.
2. **A cross-file integration pass** for data flow — how a change in one module ripples into others.

Attention stays sharp in each pass, and contradictory findings largely disappear.

### Calibrate confidence, don't just collect it

Have the reviewing model report confidence alongside each finding, then route by it: high-confidence findings flow straight through; uncertain ones go to human eyes, prioritizing limited reviewer capacity where it matters. Over time, compare stated confidence against actual correctness on labeled outcomes to check whether your routing threshold sits in the right place. Confidence you never check is decoration; confidence you calibrate is an instrument.

## Common mistakes

- **Vague instructions doing the work of criteria** — "be conservative" instead of decidable categories with severity anchors.
- **Longer prose where examples would settle it** — instructions growing to fight inconsistency that two targeted examples would fix.
- **Parsing hopeful JSON** — asking for JSON in prose instead of enforcing shape through tool use and schemas.
- **Required fields cornering the model into fabrication** — no nullable option for information the document may not contain.
- **Retrying absent information** — pressuring the model to invent what the source never said.
- **Synchronous prices for overnight work** — paying full price and full latency for latency-tolerant workloads.
- **Sessions grading their own homework** — self-review instead of an independent instance; one diluted mega-review instead of per-file plus integration passes.

Every one is a design decision within your control.

## Recap

- Explicit, decidable criteria beat vague admonitions; severity needs concrete anchors; precision protects the trust everything else depends on — even if that means temporarily disabling a noisy category.
- Few-shot examples, targeted at ambiguity and carrying your format, teach judgment that generalizes to novel cases.
- Tool use with schemas guarantees structure; `tool_choice` sets the strength of the guarantee; optional fields, `"unclear"`, and `"other"` + detail keep that structure honest. Schemas fix syntax, never semantics.
- Validation with specific error feedback powers retries that work; missing information must be flagged, never retried into existence. Feedback fields make quality problems visible in the data.
- Batch processing halves the cost of patient work — plan submission frequency against real deadlines, use `custom_id` for failure handling, and refine on samples before volume.
- Independent, multi-pass, confidence-calibrated review catches what self-review structurally cannot.

Hold onto one sentence: **say exactly what counts, show what good looks like, and enforce the shape of the answer** — and CLD's output stops being a hope and becomes an engineering surface.

## Lessons

| Lesson | Title | Focus |
| --- | --- | --- |
| 4.1 | [Design prompts with explicit criteria to improve precision and reduce false positives](lessons/01-4-1-explicit-criteria/README.md) | Decidable categories, severity anchors, and precision as a trust budget |
| 4.2 | [Apply few-shot prompting to improve output consistency and quality](lessons/02-4-2-few-shot-prompting/README.md) | Targeted contrast-pair examples that teach boundaries and carry format |
| 4.3 | [Enforce structured output using tool use and JSON schemas](lessons/03-4-3-structured-output-schemas/README.md) | Schema-enforced shape, `tool_choice`, and honest escape hatches |
| 4.4 | [Implement validation, retry, and feedback loops for extraction quality](lessons/04-4-4-validation-retry-feedback/README.md) | Specific-error retries, missing-information limits, and feedback fields |
| 4.5 | [Design efficient batch processing strategies](lessons/05-4-5-batch-processing/README.md) | Half-cost patient work, deadline arithmetic, and `custom_id` operations |
| 4.6 | [Design multi-instance and multi-pass review architectures](lessons/06-4-6-multi-pass-review/README.md) | Independent review, per-file plus integration passes, calibrated confidence |

---

**Next module:** [Module 10: Domain 5 — Context Management & Reliability](../10-domain-context-management-reliability/README.md)
