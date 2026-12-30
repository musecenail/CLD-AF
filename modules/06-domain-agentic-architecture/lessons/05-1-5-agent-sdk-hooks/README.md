# 1.5 Agent SDK hooks

> **Source:** Task statement 1.5 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain where hooks sit in the agentic loop and what each direction of interception is for.
- Use post-tool-use hooks to normalize inconsistent tool results before CLD reasons over them.
- Use pre-call hooks to block policy violations deterministically and redirect the flow to a safe alternative.
- Decide, for a given rule, whether it belongs in a hook, in a prompt, or inside the tool itself.
- Recognize the failure modes hooks introduce when they mutate data silently or block without explanation.

## The mental model: checkpoints on a road CLD drives

In an agentic system, CLD proposes actions and your code executes them. That handoff happens twice per tool call: once on the way out, when CLD emits a tool call with chosen arguments, and once on the way back, when the tool's result is appended to the conversation for CLD to read. A **hook** is your code stationed at one of those two handoffs, with the authority to inspect, transform, or stop what passes through.

Picture a road with two checkpoints. The outbound checkpoint examines every vehicle before it leaves: is this trip allowed, is the cargo within limits, has the driver shown the required credentials? The inbound checkpoint examines everything coming back: it translates foreign paperwork into the local format, removes anything that should not enter, and summarizes loads too large to inspect whole. CLD still drives — it chooses destinations and interprets what it learns — but it cannot drive around the checkpoints, because they are part of the road, not advice painted on a sign.

That last distinction is the whole point. A system prompt instruction such as "never refund more than $500" is a sign. CLD reads signs and almost always obeys them, but "almost always" is a property of guidance, not of guarantees. A hook is a gate. When the rule must hold every single time — because money, safety, law, or irreversible state is involved — the gate is the correct mechanism, and the prompt becomes a courtesy that helps CLD avoid bumping into it.

## Post-tool-use hooks: normalize what CLD reads

Real backends are inconsistent. One service returns timestamps as Unix epoch seconds, another as ISO 8601 strings, a third as a local time with no timezone. One returns status code `7`, another returns `"SHIPPED"`, a third returns a nested object with forty fields of which four matter. If those raw payloads go straight into the conversation, CLD must spend reasoning effort on format archaeology: converting units, guessing what code `7` means, scanning past irrelevant fields. Worse, inconsistency invites errors — comparing an epoch timestamp against an ISO string as if they were the same kind of thing, or treating cents as dollars.

A post-tool-use hook intercepts the result after the tool runs but before CLD sees it, and rewrites it into one canonical shape:

```python
STATUS_LABELS = {1: "placed", 2: "packed", 7: "shipped", 9: "delivered"}

def normalize_order_result(result: dict) -> dict:
    """One shape out, whatever the backend sent in."""
    return {
        "order_id": result["id"],
        "placed_at": to_iso8601(result["created"]),  # epoch or ISO in, ISO out
        "status": STATUS_LABELS.get(result["status_code"], "unknown"),
        "total_usd": round(result["total_cents"] / 100, 2),
        "items": [
            {"sku": i["sku"], "qty": i["quantity"]}
            for i in result["line_items"]
        ],
    }
```

Four kinds of normalization do most of the work:

- **Format unification** — one timestamp format, one currency representation, one casing convention, so comparisons are always apples to apples.
- **Code translation** — numeric or terse codes become readable labels, so CLD reasons about "shipped" rather than memorizing a code table it may misremember.
- **Trimming** — enormous payloads are cut to the fields that matter, protecting the context window and focusing attention. A 200-field customer record becomes the eight fields the task can act on.
- **Redaction** — secrets, internal notes, or other customers' data that a backend carelessly includes are stripped before they ever enter the conversation, where they could be quoted back to the wrong person.

The payoff compounds: cleaner inputs, more reliable decisions, shorter prompts, and one hook to fix when a backend changes format.

## Pre-call hooks: block what must not happen

The outbound checkpoint inspects CLD's intended tool call — the tool name and its arguments — before anything executes. Its verdicts are typically three: **allow** the call as-is, **block** it with a reason CLD can act on, or **redirect** the flow to a safe alternative such as human escalation.

```python
def guard_refund(call: dict, session: dict) -> dict:
    """Deterministic policy the model cannot talk its way past."""
    if call["name"] != "process_refund":
        return {"decision": "allow"}
    if not session.get("verified_customer_id"):
        return {"decision": "block",
                "reason": "Identity is not verified yet. "
                          "Verify the customer before any refund."}
    if call["input"]["amount"] > 500:
        return {"decision": "escalate",
                "reason": "Refunds above $500 exceed agent authority. "
                          "Explain this and offer a human specialist."}
    return {"decision": "allow"}
```

Notice that a block is not a dead end; it is information. The reason travels back into the conversation, and CLD uses it to choose a better next step — verify identity first, or explain the limit and offer escalation. A well-written block reason therefore reads like a good error message: what rule was hit, and what to do instead. A bare "denied" invites CLD to retry the same call, rephrase it, or apologize without progress.

Pre-call hooks are the natural home for threshold rules (amounts, quantities, rate limits), prerequisite rules (verification before financial tools, approval before destructive ones), and scope rules (this agent may read but never write, may touch this customer's records but no one else's). Each is a rule where a single violation is unacceptable, which is exactly the test for code over prompt.

## Choosing the right layer

Hooks are powerful, which makes them tempting for everything. Resist. Each layer has a job:

| Concern | Right layer | Why |
| --- | --- | --- |
| Tone, style, general approach | System prompt | Judgment calls; occasional variation is fine |
| Rule that must never be violated | Pre-call hook / gate | Deterministic; CLD cannot argue past it |
| Messy or inconsistent tool output | Post-tool-use hook | Fix once, centrally, before reasoning |
| Business logic of the operation itself | Inside the tool | The tool owns its own correctness |
| Helping CLD choose well among allowed options | Tool descriptions + prompt | Guidance, not enforcement |

Two boundary cases deserve care. First, if you control the tool's implementation, normalizing inside the tool is usually cleaner than a hook — the hook earns its keep when the tool is someone else's (a vendor API, an MCP server, a legacy service) and you cannot change what it returns. Second, a hook should enforce policy about *whether and how* a call happens; the moment it starts reimplementing the tool's own logic, you have two sources of truth that will drift apart.

## Worked example: one support conversation, both directions

A customer asks about a late order and wants a refund. CLD calls the order service, which returns epoch timestamps, a numeric status, and totals in cents. The post-tool-use hook normalizes all three, so CLD correctly tells the customer the order shipped two days ago and cost $86.40 — not "status 7, total 8640." CLD then attempts a $620 refund. The pre-call hook blocks it: above authority. The reason tells CLD to explain and offer a specialist, so the customer hears a clear explanation and a handoff offer instead of a mysterious failure or, worse, an unauthorized refund. Neither intervention required CLD to remember a rule or decode a format. The architecture carried both.

## Failure modes

- **Silent mutation.** A hook that quietly changes values — rounding amounts, dropping fields CLD needed, rewriting an identifier — creates a reality CLD cannot see. Normalize formats freely; never alter meaning without leaving a trace CLD can reason about.
- **Over-trimming.** Cutting a payload to save context, then watching CLD call the tool again because the field it needed was removed. Trim to what the task needs, and test against real requests.
- **Blocking without a reason.** CLD retries, loops, or gives up. Every block needs a next step.
- **Hooks as a junk drawer.** Business logic, formatting, logging, and policy tangled into one untestable function. Keep hooks small, single-purpose, and unit-tested like any other code — they are code, with code's failure modes.
- **Latency and fragility.** A hook that makes its own slow network call sits on every tool call's critical path. Keep hooks fast and make their failure behavior explicit: if the guard itself errors, does the call proceed or stop? For policy gates, fail closed.
- **Logging secrets.** Hooks see everything, which makes them a tempting place to log — and a dangerous one. Log decisions and identifiers, not credentials or full payloads.

## When not to use hooks

Skip hooks when the rule is genuinely a judgment call ("prefer concise answers"), when you own the tool and can fix the problem at the source, and when a simpler mechanism — a better tool description, a narrower toolset — removes the need for interception entirely. A hook is a checkpoint; checkpoints cost time and complexity, so build them where the cargo justifies inspection.

## Key takeaways

- Hooks are deterministic checkpoints at the two handoffs of every tool call: outbound calls and inbound results.
- Post-tool-use hooks normalize timestamps, codes, units, and payload size, and redact what CLD should never see — so reasoning happens over clean, consistent data.
- Pre-call hooks block or redirect policy violations (thresholds, prerequisites, scope) and return a reason CLD can act on.
- Must-never rules belong in hooks and gates; guidance belongs in prompts; the operation's own logic belongs in the tool.
- Hooks fail like code: test them, keep them small, fail closed on policy, and never mutate meaning silently.

---

**Previous:** [1.4 Enforcement and human handoff](../04-1-4-enforcement-human-handoff/README.md) · **Next:** [1.6 Task decomposition strategies](../06-1-6-task-decomposition/README.md) · [Module overview](../../README.md)
