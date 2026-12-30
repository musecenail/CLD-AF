# 1.4 Enforcement and human handoff

> **Source:** Task statement 1.4 from the official exam guide for CLD Certified Architect – Foundations. These are original study notes, not Anthropic's text. See the [CLD Certified Architect – Foundations certification](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification).

## Objectives

After this lesson you will be able to:

- Sort rules into those that belong in prompts and those that must be enforced in code, and defend the sorting.
- Build programmatic prerequisite gates — for example, blocking refunds and order lookups until identity is verified.
- Decompose a multi-concern request, investigate concerns in parallel with shared verified context, and synthesize one unified resolution.
- Decide when to escalate to a human, and compile a structured handoff summary the human can act on without re-interviewing the customer.

## Prompts guide; code guarantees

Suppose identity must be verified before a refund is processed. You can write that rule in the system prompt, clearly and firmly, perhaps in capital letters. CLD will follow it almost always. *Almost always* is the problem. A prompt is guidance to a probabilistic system: it shifts behavior strongly, but it cannot promise that on the ten-thousandth conversation, with an unusual phrasing and a persuasive customer, the rule holds. When money moves, occasionally is too often.

The architectural fix is to move the rule into code as a **programmatic gate**: deterministic logic that intercepts the tool call and blocks it unless its prerequisites are satisfied. The model can ask; the code decides whether the asking may proceed. This is the central sentence of the whole domain applied at its sharpest point — judgment in the model, guarantees in the code.

The sorting rule for any requirement is a single question: **what does one violation cost?**

| Rule type | Examples | Where it lives |
|---|---|---|
| A single violation is unacceptable | Verify identity before refunds; never exceed refund authority; never disclose another customer's data; legal or safety constraints | Code: gates, hooks, tool design |
| Violations are quality defects | Tone, formatting, preferred greeting, order of explanation, general approach | Prompt: system prompt, examples |
| Judgment within boundaries | Which remedy fits, how to phrase an apology, whether evidence is sufficient | Model, inside code-enforced boundaries |

Confusing the first row with the second is the most consequential mistake in agentic architecture, because it fails rarely, silently, and exactly where the stakes are highest. Confusing them the other way — encoding style preferences as rigid code — produces a brittle system that cannot adapt its phrasing to the situation. Both directions matter; only one of them loses money.

## Building a prerequisite gate

A gate needs three parts: **state** recording what has been established, a **check** evaluated before the protected tool runs, and a **response** that tells the model what to do instead. The blocked call should return an instructive error, not a dead end, so the agent can recover by completing the prerequisite.

```python
class Session:
    verified_customer_id: str | None = None

PROTECTED = {"process_refund", "lookup_order", "change_address"}

def gate(tool_name: str, tool_input: dict, session: Session) -> dict | None:
    """Return a blocking tool_result, or None to allow the call."""
    if tool_name in PROTECTED and not session.verified_customer_id:
        return {
            "type": "tool_result",
            "is_error": True,
            "content": (
                "Blocked: identity is not verified. Call get_customer "
                "and confirm the verification details first."
            ),
        }
    if tool_name == "process_refund" and tool_input["amount"] > 500:
        return {
            "type": "tool_result",
            "is_error": True,
            "content": "Blocked: amount exceeds agent authority. Escalate to a human.",
        }
    return None

def run_tool(name, tool_input, session):
    blocked = gate(name, tool_input, session)
    if blocked:
        return blocked
    result = execute(name, tool_input)
    if name == "get_customer" and result.get("verified"):
        session.verified_customer_id = result["customer_id"]
    return result
```

Several details carry weight. The gate checks **state established by tool results**, not claims in the conversation — a customer saying "I already verified" or the model believing verification happened does not set `verified_customer_id`; only a successful `get_customer` result does. The protected set includes read tools like `lookup_order`, not just the money-moving one, because disclosing order details to an unverified party is itself the violation. The amount threshold is a second, independent gate: verification answers *who*, authority answers *how much*, and conflating them leaves one unguarded. And the blocking message is written for the model as a recovery instruction, naming the exact next step.

Design gates so the safe path is also the easy path. If verification is one tool call away and the error message names it, the agent recovers in one iteration and the customer never notices the machinery.

## Multi-concern requests: decompose, parallelize, unify

Real customers rarely have one tidy problem. A single message might contain a damaged item, a billing question, and an address change. Handled naively by one agent working linearly, the concerns tangle: context from one bleeds into another, one gets answered and another forgotten, or the customer receives three disjoint replies.

The structured approach mirrors the orchestration patterns of lessons 1.2 and 1.3:

1. **Decompose** the message into distinct concerns, each with its own goal.
2. **Verify once.** Identity verification happens a single time, behind the gate, and the resulting verified context is shared explicitly with every parallel investigation — nobody re-verifies, nobody proceeds unverified.
3. **Investigate in parallel.** Order lookup, billing history, and account details proceed concurrently, each briefed with the shared verified context and its own concern.
4. **Synthesize one unified resolution.** The reply addresses every concern in one coherent message, with amounts and actions consistent across concerns — for instance, a refund going to the corrected address's account, not the old one.

The gate is what makes the parallelism safe: because verification is enforced in code before any protected tool runs, spawning three investigations at once cannot create a race where one touches financial data before identity is established.

## Human handoff: escalation as a designed output

Escalation is not failure; refusing to escalate is. An agent that struggles on past its competence produces worse outcomes than a prompt, well-briefed human. Escalate when:

| Trigger | Why the agent should stop |
|---|---|
| The customer explicitly demands a human | Continuing argues with the customer and burns trust |
| Policy is ambiguous or silent on the situation | The agent would be inventing policy; a human can exercise discretion |
| The agent cannot make meaningful progress | Repeated failed attempts signal a problem outside its tools or knowledge |
| The action exceeds agent authority | The gate blocked it; only a human can approve |
| High emotional distress or vulnerability | Judgment and empathy beyond the agent's remit |

The handoff itself is a first-class output, because the human taking over usually cannot see the conversation. Compile a **structured summary** containing everything needed to continue without making the customer repeat themselves:

```json
{
  "customer_id": "cust_4821",
  "identity_verified": true,
  "issue_summary": "Damaged item in order 9917; requests refund of $640.",
  "root_cause": "Item arrived cracked; photos provided and consistent with transit damage.",
  "already_tried": [
    "Verified identity via get_customer",
    "Confirmed delivery date and item condition evidence",
    "Checked replacement stock: none available"
  ],
  "amounts": {"requested_refund_usd": 640, "agent_authority_usd": 500},
  "recommended_action": "Approve full refund; no replacement available to offer.",
  "urgency": "normal"
}
```

Each field earns its place. Customer ID and verification status save re-identification. Root cause separates diagnosis from symptoms. "Already tried" prevents the human from repeating steps the customer has endured. Amounts and the authority limit explain *why* this escalated. A recommended action lets the human approve rather than reconstruct. What the summary should not contain: the raw transcript dumped wholesale, speculation presented as fact, or sensitive data the human does not need for this decision. Structure is a courtesy to a busy colleague and, through them, to the customer.

Route deliberately, too: the summary's urgency and category should determine which queue receives it, and the customer should be told plainly that a human is taking over, what will happen next, and roughly when — never left believing the agent is still working.

## Failure modes

- **Must-never rules in prompts** — firm wording mistaken for a guarantee.
- **Gates keyed on conversation claims** instead of state set by verified tool results.
- **Protecting only the write tool** while leaving sensitive reads unguarded.
- **Dead-end blocks** with no recovery instruction, leaving the agent to guess its way out.
- **Linear handling of multi-concern messages** — concerns dropped, tangled, or answered in disjoint replies; or re-verifying identity per concern.
- **Escalating without a summary**, or with a raw transcript instead of a structured brief — the customer repeats everything.
- **Refusing to escalate** when policy is silent, so the agent invents policy instead.
- **Over-escalation** of routine work the agent could finish, which trains customers to demand humans immediately.

## When gates are the wrong tool

Not every rule deserves a gate. Gating a preference — exact greeting wording, response length, explanation order — freezes behavior that should flex with context and multiplies code paths for no safety gain. Gates also cannot encode genuine judgment: "refund when it feels fair" is not a checkable prerequisite, and pretending otherwise produces arbitrary blocks. The craft is in the sorting: deterministic prerequisites and hard limits in code, everything else as guidance the model applies with judgment. When a rule resists sorting, ask what one violation costs and who bears it; the answer usually decides.

## Key takeaways

- Prompt guidance is probabilistic; code gates are deterministic. Any rule where one violation is unacceptable belongs in code.
- Prerequisite gates check state set by verified tool results, protect sensitive reads as well as writes, and return recovery instructions when they block.
- Multi-concern requests: decompose, verify once behind the gate, investigate in parallel with shared verified context, synthesize one unified resolution.
- Escalate on explicit demand, ambiguous policy, stalled progress, or exceeded authority — and treat the structured handoff summary as a designed output, not an afterthought.

---

**Previous:** [1.3 Subagent invocation and context passing](../03-1-3-subagent-invocation-context/README.md) · **Next:** [1.5 Agent SDK hooks](../05-1-5-agent-sdk-hooks/README.md) · [Module 6 overview](../../README.md)
