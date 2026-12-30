# 5.1 Manage conversation context: preserve critical information across long interactions

> **Source:** Domain 5 of the [CLD Certified Architect – Foundations certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written for this repository, teaching the same territory in new words with new examples; they are not a copy of Anthropic's content.

## Objectives

After this lesson you should be able to:

- Explain why summarization is the single most dangerous operation in a long-running agent, and what it destroys first.
- Design a persistent "case facts" block that keeps identifiers, amounts, dates, and commitments verbatim outside summarized prose.
- Trim tool output at the boundary so accumulated results do not crowd out the conversation.
- Arrange long inputs so the model actually uses the important parts, accounting for the lost-in-the-middle effect.
- Decide, for a given system, which facts are load-bearing and what happens when each one blurs.

## The starting fact: the model remembers only what you send

CLD has no memory of your conversation between requests. Everything the agent "knows" about an interaction is whatever your application places in the context window on each call. The context window is working memory, not long-term memory — and that distinction drives every design decision in this lesson.

Working memory has two enemies: size and compression. Conversations grow. Tool results pile up. Eventually something has to give, and the standard move is summarization: replace earlier turns with a compact prose recap. That move is reasonable, common, and quietly destructive, because summarization preserves *gist* and discards *precision* — and in transactional systems, precision is usually the part that matters.

## How precision dies: a worked example

Imagine a support conversation. The customer writes:

> "The replacement unit arrived on March 4th, but it was the wrong model. Your colleague promised a refund of $86.40 plus the return shipping, and I need this closed before Friday because I'm traveling."

Forty turns later, after two rounds of summarization, the history the model sees reads something like:

> "Customer received a replacement, was unhappy with it, and is expecting a refund soon. They mentioned a deadline."

Count what vanished: the delivery date (March 4th), the exact amount ($86.40), the fact that return shipping was included, and the specific deadline (Friday, with a reason). None of those details felt like "the point" of the conversation to a summarizer, so none survived. But each one is exactly the kind of detail the agent will later need — to check a refund status, to confirm an amount, to prioritize the case.

Worse, the model does not respond to the gap by saying "I don't know the amount." Language models fill gaps fluently. Asked "how much was I promised?", the agent over a vague summary may produce a confident, specific, invented number. The failure is silent, plausible, and discovered by the customer.

**Decision rule:** any fact whose corruption would cause real harm — a wrong amount, a missed deadline, a broken commitment, a mismatched identity — must never live only in prose that can be summarized.

## The case-facts block: facts outside narrative

The standard defense is to separate *facts* from *narrative*. Maintain a small, structured block of transactional details that is stored outside the conversation history, updated by your application logic (not by the summarizer), and injected into every prompt verbatim:

```python
case_facts = {
    "customer_id": "C-10482",
    "order_id": "ORD-77341",
    "issue": "wrong replacement model delivered",
    "delivered_on": "2026-03-04",
    "refund_promised_usd": 86.40,
    "return_shipping_covered": True,
    "deadline": "Friday (customer traveling)",
    "status": "awaiting_refund",
}

def build_context(summary: str, recent_turns: list[dict]) -> str:
    facts = "\n".join(f"- {k}: {v}" for k, v in case_facts.items())
    return (
        "## Case facts (authoritative — use these exact values; "
        "do not infer or alter them)\n"
        f"{facts}\n\n"
        f"## Conversation summary (background only)\n{summary}\n\n"
        + "\n".join(f"{t['role']}: {t['text']}" for t in recent_turns)
    )
```

Three properties make this work:

1. **It is structured, not prose.** Key–value pairs survive copying exactly; sentences get paraphrased.
2. **It lives outside the summarized region.** You can compress the conversation as aggressively as you like because the load-bearing details are no longer stored there.
3. **It is labeled authoritative.** The prompt tells the model which source wins when the summary and the facts disagree — and they eventually will.

A useful mental model is a pilot's checklist clipped to the dashboard. The flight is long, cockpit conversation wanders, but the checklist is always in view and is never rewritten from memory. When designing an agent, ask: *which five to ten facts would cause harm if they blurred?* Those facts get a permanent structured home. Everything else is narrative and can be compressed freely.

### What belongs in the block — and what does not

Good candidates: identifiers (customer, order, ticket, account), amounts and quantities, dates and deadlines, statuses, commitments made to the user ("we promised X by Y"), constraints the user stated ("only contact me by email"), and decisions already taken ("customer declined a replacement; wants refund").

Poor candidates: sentiment, conversational color, reasoning traces, anything you could re-derive, and anything long. If the block grows to fifty fields, it becomes the problem it was meant to solve — another wall of context competing for attention. Keep it small enough to read at a glance. If you need more, tier it: a short always-present block plus details retrievable by tool call when relevant.

### Updating the block

Facts change: the refund gets issued, the deadline moves. Update the block through explicit application logic or a dedicated extraction step with validation — never by letting the summarizer "refresh" it, which reintroduces exactly the paraphrase risk you removed. When a fact changes, record the new value and, where it matters, the old one with a timestamp ("refund_promised_usd: 86.40 → 96.40 on 2026-03-06, shipping added"). Commitments have history; overwriting silently makes the agent contradict what the customer was told.

## The second leak: tool output

Summarization is not the only way context degrades. Tool results accumulate. An order lookup returns forty fields — internal warehouse codes, marketing flags, fraud scores, legacy status strings. If five fields matter, the other thirty-five are not harmless filler. They consume window space, dilute attention across irrelevant tokens, and over a long session can literally crowd the conversation out of the window, forcing earlier turns to be dropped or compressed harder.

Trim at the boundary: shape each tool response to the fields the agent needs before it enters the context.

```python
KEEP = {"order_id", "status", "delivered_on", "total_usd", "carrier", "tracking_id"}

def shape_order(raw: dict) -> dict:
    return {k: raw[k] for k in KEEP if k in raw}
```

This is a design decision per tool, made once, in code — not a hope expressed in the prompt ("please ignore irrelevant fields" does nothing about the tokens already spent). Where a tool legitimately returns a lot — a search over documents, a long log — return a summary plus handles: the top results, counts, and identifiers the agent can use to fetch detail on demand. The principle is *progressive disclosure*: context holds what is needed now; the rest stays one tool call away.

Watch for the slow version of this failure. Each individual tool result looks reasonable; the accumulation is what kills you. Budget context the way you budget latency: know roughly how much of the window tool output may occupy, and enforce it.

## Position matters: lost in the middle

Models use information near the beginning and end of a long input more reliably than information buried in the middle. This "lost-in-the-middle" pattern means *where* you put things is part of context design:

- Put the case-facts block and key findings **first**, under a clear header.
- Use section headers so the structure is scannable.
- Repeat truly critical constraints near the end, close to the latest user message, when the input is long.
- Order retrieved documents by relevance rather than dumping them in arbitrary order, and keep the most relevant material at the edges.

Think of context design as information architecture for a reader who reads everything and remembers unevenly. You cannot make the reader perfect; you can make the important things easy to find.

## Failure modes to design against

- **The fluent invention.** Summary lost the amount; model invents one. Prevented by the facts block plus an explicit instruction to use its values or say they are unknown.
- **The stale fact.** The block says "awaiting_refund" after the refund was issued, and the agent apologizes for a delay that no longer exists. Prevented by updating facts from system-of-record events, not from conversation inference.
- **The bloated block.** Fifty fields, half irrelevant, attention diluted. Prevented by the five-to-ten-fact discipline and tiering.
- **Tool-output flooding.** Twenty lookups × forty fields evict the conversation. Prevented by boundary trimming and context budgets.
- **Summary–facts contradiction.** The summary says one thing, the block another, and the model picks the summary. Prevented by labeling the block authoritative.

## Key takeaways

- The context window is working memory; everything the agent knows is what you send, every time.
- Summarization preserves gist and destroys precision — amounts, dates, IDs, and commitments die first.
- Load-bearing facts live in a small structured block outside summarized prose, injected verbatim and labeled authoritative.
- Trim tool output at the boundary; accumulate handles, not payloads.
- Place critical material at the edges of long inputs with clear headers; design for uneven memory.

---

**Previous:** [Module overview](../../README.md) · **Next:** [5.2 Escalation and ambiguity](../02-5-2-escalation-and-ambiguity/README.md)
