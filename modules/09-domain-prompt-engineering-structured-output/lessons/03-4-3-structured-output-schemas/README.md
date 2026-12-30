# 4.3 Enforce structured output using tool use and JSON schemas

> **Source:** Task statement 4.3 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain why asking for JSON in prose is fragile, and how tool use with a schema enforces structure mechanically.
- Choose among `tool_choice` settings — `auto`, `any`, and forced — based on how much freedom a step genuinely has.
- Design schemas that stay honest: nullable fields, `"unclear"` and `"other"` escape hatches, and normalization rules.
- State the limit plainly: schemas eliminate syntax errors, not semantic ones, and plan validation accordingly.
- Structure multi-schema pipelines where document type is unknown or one extraction must run first.

## From hoping to guaranteeing

The naive pipeline asks CLD to "respond with JSON only" and parses the reply. It works in demos and fails in production in familiar ways: JSON wrapped in a friendly explanation, a trailing comma, a code fence your parser did not expect, output truncated mid-object, a field renamed because the prose description was ambiguous. Every one of these is a *request* being approximately honored.

Tool use changes the mechanism. You define a tool whose input schema describes exactly the data you want — field names, types, required versus optional — and CLD returns its answer as a structured tool call conforming to that schema. Your code reads the tool call's input object. Structure is now enforced by the interface rather than requested in prose, and JSON syntax errors essentially disappear. The tool does not need to do anything in the real world; it is a shaped container for the answer, and "calling" it is how the model hands you data.

```python
import anthropic

client = anthropic.Anthropic()

extract_invoice = {
    "name": "extract_invoice",
    "description": "Extract structured data from an invoice document.",
    "input_schema": {
        "type": "object",
        "properties": {
            "vendor": {"type": "string"},
            "invoice_date": {
                "type": ["string", "null"],
                "description": "ISO 8601 date (YYYY-MM-DD), or null if not stated",
            },
            "currency": {"type": "string",
                         "enum": ["USD", "EUR", "GBP", "other"]},
            "currency_detail": {
                "type": ["string", "null"],
                "description": "The actual currency when currency is 'other'; else null",
            },
            "line_items": {
                "type": "array",
                "items": {
                    "type": "object",
                    "properties": {
                        "description": {"type": "string"},
                        "amount": {"type": "number"},
                    },
                    "required": ["description", "amount"],
                },
            },
            "stated_total": {"type": "number"},
            "confidence": {"type": "string",
                           "enum": ["high", "medium", "unclear"]},
        },
        "required": ["vendor", "line_items", "stated_total"],
    },
}

response = client.messages.create(
    model="CLD-sonnet-4-5",
    max_tokens=1024,
    tools=[extract_invoice],
    tool_choice={"type": "tool", "name": "extract_invoice"},
    messages=[{"role": "user",
               "content": f"Extract this invoice:\n\n{invoice_text}"}],
)
data = next(b.input for b in response.content if b.type == "tool_use")
```

## `tool_choice` sets the strength of the guarantee

| Setting | Behavior | Use when |
| --- | --- | --- |
| `"auto"` | Model may reply in plain text instead of calling a tool | Conversation; a tool call is genuinely optional |
| `"any"` | Model must call some tool, chooses which | Several schemas exist and the document type is unknown in advance |
| Forced: `{"type": "tool", "name": "..."}` | That specific tool is called | A particular extraction must run, e.g. before enrichment steps that depend on it |

`auto` in a data pipeline is a latent outage: most calls return structured data, and the occasional prose reply breaks the consumer. Conversely, forcing a tool in an open-ended assistant removes its ability to just answer. Match the setting to the freedom the step actually has. The `any` setting deserves emphasis because it enables a clean routing pattern: define `extract_invoice`, `extract_contract`, and `extract_receipt`, let the model pick based on the document, and branch on which tool was called — classification and extraction in one step, with each result already schema-shaped.

## Schema design is a craft

A schema is a contract about what the world may look like. Design it for the documents you actually receive, including their gaps and ambiguities, or the model will paper over the mismatch for you — silently.

**Nullable fields defend against fabrication.** If `invoice_date` is required and the document never states one, the model is cornered: it must produce a string, so it invents a plausible date. Make the field nullable and describe when to use `null`, and honesty becomes representable. Audit every required field with one question: *could a legitimate document lack this?* If yes, it should be optional or nullable, however inconvenient that is for downstream code. A `null` you handle beats a fabrication you trust.

**Escape hatches keep classification honest.** An enum without `"unclear"` forces a confident label onto genuinely ambiguous input; the resulting data looks clean and is wrong. Similarly, `"other"` paired with a detail string lets real categories extend without misclassification, and the detail strings tell you when a new enum value deserves promotion. Forced-choice cleanliness is a data-quality anti-pattern.

**Normalization rules ride alongside the schema.** Real documents write dates six ways, mix currencies and units, and spell numbers as words. State the canonical form in field descriptions and the prompt: ISO dates, amounts as plain numbers in the stated currency, measurements converted to metric. Downstream systems are rigid; absorb the variance at extraction time, where the context to resolve it still exists.

**Descriptions are part of the schema.** Field names alone under-specify: `total` might be pre-tax or post-tax, `date` might be issued or due. A one-line description per ambiguous field prevents a whole class of semantic errors at near-zero cost.

## The honest limit: shape, not truth

Schemas eliminate syntax errors, not semantic ones. Perfectly valid output can still have line items that do not sum to the total, a value faithfully copied from the wrong paragraph, or a date that is well-formed and wrong. Structure guarantees the answer fits the container; it says nothing about whether the contents are correct. That is why this lesson is immediately followed by validation and retry (4.4): schema first, then checks that compare fields against each other and against the source. Anyone who treats "it parsed" as "it is right" has built a faster way to ingest errors.

A related limit: a schema cannot express every constraint. Cross-field rules ("`currency_detail` required exactly when currency is `other`"), arithmetic ("items sum to total"), and referential rules ("this ID must exist") belong in validation code, with the schema carrying what it can and descriptions hinting at the rest.

## Failure modes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Occasional prose instead of data | `tool_choice: "auto"` in a pipeline | Force the tool, or use `"any"` across schemas |
| Plausible values for absent information | Required field the document may lack | Make it nullable; describe when to return `null` |
| Confident labels on ambiguous input | Enum with no escape hatch | Add `"unclear"`; add `"other"` + detail for open categories |
| Dates/units in mixed formats downstream | No normalization rules | State canonical forms in descriptions and prompt |
| Valid JSON, wrong numbers | Treating shape as truth | Add semantic validation and retry (Lesson 4.4) |

## Key takeaways

- Tool use with a schema enforces structure mechanically; asking for JSON in prose only requests it.
- `tool_choice` controls the guarantee: `auto` for conversation, `any` when the model should choose among schemas, forced when one extraction must run.
- Nullable fields, `"unclear"`, and `"other"` + detail keep structured output honest instead of cornering the model into fabrication or forced classification.
- Normalization rules and field descriptions prevent semantic drift that types alone cannot.
- Schemas fix syntax, never semantics — validation is a separate, necessary layer.

---

**Previous:** [4.2 Apply few-shot prompting to improve output consistency and quality](../02-4-2-few-shot-prompting/README.md) · **Next:** [4.4 Implement validation, retry, and feedback loops for extraction quality](../04-4-4-validation-retry-feedback/README.md) · [Module overview](../../README.md)
