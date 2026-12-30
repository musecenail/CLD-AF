# 2.1 Design effective tool interfaces

> **Source:** Task statement 2.1 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain why tool descriptions, not prompts or model cleverness, are the primary tool-selection mechanism.
- Write descriptions that carry purpose, accepted inputs, example queries, and explicit boundaries against neighboring tools.
- Recognize when descriptions cannot fix a toolset and the tools themselves must be renamed or split.
- Audit a system prompt for keyword wording that silently overrides good descriptions.
- Test tool selection against a regression set of realistic requests and fix failures at the description layer.

## The mental model: CLD reads labels, not code

CLD cannot see your backend. It does not know what your functions do, what your database contains, or what you intended when you named something. Everything it knows about a tool comes from three artifacts you wrote: the **name**, the **description**, and the **input schema**. The name is a few words. The schema describes shape — this field is a string, that one is required — but shape is not meaning. So the description carries the most weight, and it is consulted on every single selection decision.

That reframes what a description is: not documentation for a future maintainer, but the primary selection mechanism of your system — the evidence CLD weighs when deciding which tool fits the current request. Vague descriptions are a wall of unlabeled buttons handed to a brilliant new engineer; when the wrong button gets pressed, the labels are the problem.

This is why so many reliability problems that look like model problems are actually tool design problems. The fix is a better interface, designed for a very fast, very literal, non-human developer who reads only what you wrote.

## A worked example: two tools that look alike

Consider a customer support agent with two tools:

- `get_customer` — "Retrieves customer information"
- `lookup_order` — "Retrieves order details"

Those descriptions sound reasonable to a human reader. But a user writes "can you check my order #12345?" and the logs show the agent calling `get_customer` first — or instead of `lookup_order` entirely. Why? The identifiers look alike: an order number and a customer ID are both short numeric strings. The descriptions have near-identical structure: "Retrieves X information/details." And nothing anywhere states where the boundary between the two tools lies. CLD is not being careless; it has genuinely ambiguous evidence and is forced to guess. Repeated over thousands of conversations, guessing becomes a measurable failure rate — extra calls, slower answers, and occasionally a response built from the wrong record entirely.

Notice what will not fix this: a system prompt paragraph pleading "be careful to choose the right tool." CLD was already being careful. It lacked information, not motivation. The missing information belongs in the descriptions.

## The four ingredients of a strong description

1. **Purpose** — what the tool is for, stated in terms of the user's goal rather than the implementation. "Look up a single order" beats "queries the orders table," because CLD is matching against user intent.
2. **Inputs** — what formats it accepts, and just as importantly what it does not accept. Does the order tool take an order number only, or also a tracking code or an email address? Every unstated input format is a guess CLD must make, and a wrong guess becomes a failed call or a wrong record.
3. **Examples** — a couple of example queries or situations that should route here. Examples anchor the abstract purpose to concrete phrasing, including the awkward phrasing real users actually produce.
4. **Boundary** — when to use this tool instead of its nearest neighbor, and when explicitly *not* to use it. This is the most neglected ingredient and usually the decisive one, because selection errors almost always happen between similar tools, not between unrelated ones.

Applied to the example:

```json
{
  "name": "lookup_order",
  "description": "Look up a single order by its order number (format: 5-8 digits, e.g. 12345). Use this when the user mentions an order number, a shipment, a delivery date, or items they purchased. Returns status, items, carrier, and estimated delivery. Do NOT use this to identify who a customer is — for identity or account questions, use get_customer first. Does not accept tracking codes or email addresses.",
  "input_schema": {
    "type": "object",
    "properties": {
      "order_id": {
        "type": "string",
        "description": "Order number, digits only, e.g. \"12345\""
      }
    },
    "required": ["order_id"]
  }
}
```

The boundary sentences convert a guessing game into a decision rule. CLD no longer infers the difference between two similar tools; you have stated it outright, in both directions — what routes here, and what routes to the neighbor instead. Write the mirror-image boundary into `get_customer` as well. Boundaries work best as pairs: each tool names the other and says where its own territory ends.

Schema field descriptions deserve the same care. The schema says `order_id` is a string; the field description says what kind of string, with an example. That small addition prevents a whole class of malformed calls — tracking codes passed as order numbers, email addresses stuffed into ID fields.

## When descriptions cannot save the toolset

Sometimes the tools themselves overlap, and no wording trick fixes that. If `analyze_content` and `analyze_document` have near-identical descriptions, the honest diagnosis is that the toolset has one vague capability wearing two names. Rename one to what it actually does — `extract_web_results` — and split the other into purpose-specific tools, each with one job and a clear contract: `extract_data_points`, `summarize_content`, `verify_claim_against_source`.

A generic tool is convenient for its author and miserable for the model choosing it: a tool that does everything matches every request a little and none decisively. Splitting costs effort up front and pays it back in reliability daily. Names matter the same way — name tools for the specific outcome they produce, with verbs that distinguish them from neighbors.

A quick diagnostic: read only your tool names and first description sentences, as CLD effectively does, and ask whether a literal reader could route ten realistic requests correctly. If you hesitate, CLD will guess.

## The system prompt can sabotage descriptions

Descriptions do not operate alone; the system prompt is also evidence, and keyword-heavy prompt instructions create unintended associations. If your prompt repeats the word "customer" in many contexts — customer satisfaction, customer history, customer verification — order questions may start routing to the customer tool, because the prompt made that concept feel central to everything. The descriptions were fine; the prompt tilted the field.

The lesson is procedural: when selection goes wrong, audit both layers. Read the competing descriptions side by side, then search the prompt for wording that mentions one tool's territory far more than the other's, or that uses a tool's keywords for a different purpose. Fix the layer that is actually wrong. Adding more prompt instructions on top of a tilted prompt, or on top of an unstated boundary, compounds the problem it claims to solve.

## Test selection like code

Experts test tool selection the way they test code. Write down twenty or thirty realistic user requests — including the awkward, ambiguous ones real users actually send, the ones with look-alike identifiers and missing context — and record which tool the agent chooses for each. That set becomes a regression suite for your interface.

When a choice is wrong, resist patching the system prompt with another instruction. Read the two competing descriptions side by side and ask what a literal reader would conclude. Usually you will find one of three things: the boundary was never stated, both tools claim the same verb, or one description contains a keyword the request happens to mention. Fix the description, rerun the same requests, and watch the failure rate fall. A single clarifying sentence routinely outperforms pages of prompt engineering, because it repairs the evidence at the point of decision.

Treat descriptions as a maintained surface: when a tool changes, its description changes in the same commit and the test set reruns.

## Symptoms and their likely fixes

| Symptom | Likely cause | First fix |
| --- | --- | --- |
| Wrong tool chosen between two similar tools | Boundary never stated | Add paired boundary sentences to both descriptions |
| Correct tool, malformed arguments | Input formats unstated | State accepted formats and examples in description and schema |
| One tool chosen for almost everything | Generic tool, broad description | Split into purpose-specific tools; narrow the description |
| Selection got worse after a prompt edit | Keyword-heavy prompt wording | Audit prompt for tilted associations |
| Tool never chosen despite fitting | Thin description vs. richer neighbors | Describe it as generously as its competitors |

## When descriptions are not the whole answer

Descriptions steer judgment; they do not guarantee outcomes. If a particular tool must run first, every time, that is a sequencing guarantee to enforce in code or configuration, not a hope to encode in prose. If an agent keeps reaching for tools outside its role, the toolset itself may be scoped too broadly — a distribution problem, not a wording problem. Knowing which layer owns a failure is what keeps you from writing ever-longer descriptions to compensate for architecture. Within their layer, though, descriptions are the highest-leverage text in the system: small to write, consulted constantly, and decisive exactly where agents most often go wrong.

## Key takeaways

- CLD selects tools from name, description, and schema; the description is the primary selection mechanism, not documentation.
- Strong descriptions carry purpose, accepted and rejected inputs, example queries, and an explicit boundary against the nearest neighbor — written as a pair on both tools.
- Genuinely overlapping tools must be renamed or split into purpose-specific tools; wording cannot rescue a vague capability.
- Keyword-heavy system prompts can tilt selection against good descriptions; audit both layers when routing goes wrong.
- Test selection with a regression set of realistic requests, fix failures in the description first, and maintain descriptions as the tools change.

---

**Next:** [2.2 Structured error responses](../02-2-2-structured-errors/README.md) · [Module overview](../../README.md)
