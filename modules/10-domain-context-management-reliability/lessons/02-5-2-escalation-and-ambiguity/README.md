# 5.2 Escalation and ambiguity: hand off on the right signals, ask instead of guessing

> **Source:** Domain 5 of the [CLD Certified Architect – Foundations certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written for this repository, teaching the same territory in new words with new examples; they are not a copy of Anthropic's content.

## Objectives

After this lesson you should be able to:

- Name the three legitimate escalation triggers and explain why each one justifies a human handoff.
- Explain why sentiment, conversation length, and self-reported confidence are poor escalation signals.
- Distinguish an explicit demand for a human from frustration, and respond correctly to each.
- Apply the ask-versus-guess rule when a lookup is ambiguous, especially for identity.
- Produce a structured handoff summary that lets a human continue without re-reading the transcript.

## Escalation is a feature with a trigger problem

An agent that never escalates will eventually invent a policy, act on the wrong account, or grind against a problem it cannot solve. An agent that escalates too easily is an expensive answering machine. The design question is not *whether* to escalate but *on what signal* — and most production mistakes come from wiring escalation to signals that feel intuitive but correlate poorly with actual need.

## The three legitimate triggers

**1. The person asks for a human.** This is a preference, and preferences do not need to be justified. If someone explicitly requests a human agent, the correct response is to comply promptly and gracefully. Arguing, bargaining, or insisting on "one more try" converts a service interaction into a power struggle and destroys trust far beyond the original issue.

**2. Policy is silent or ambiguous.** If the governing rules do not cover the request — a refund category that does not exist, an exception nobody has defined — the agent proceeding anyway means inventing a rule. Invented rules are how one customer gets $200 and the next gets nothing for the same situation. When policy has a gap, a human fills it; the agent's job is to recognize the gap rather than paper over it.

**3. The agent cannot make meaningful progress.** Despite reasonable attempts — the tools keep failing, the information needed does not exist in accessible systems, the request requires authority the agent lacks — the interaction is stuck. Escalation here is not surrender; it is routing work to where it can actually be done.

Notice what these three have in common: each is a fact about the *situation*, observable from outside the model's head.

## Signals that feel right and route wrong

**Sentiment.** An angry-sounding user is not necessarily a hard case. Fury often attaches to trivial problems — a password reset that took three tries. Conversely, the calmest customer in the queue may be describing a genuinely complex billing error across four invoices. Routing on sentiment escalates easy cases to humans (wasting the scarcest resource), keeps hard cases with the agent (where they fail slowly), and teaches you nothing, because the escalated sample is biased by mood rather than difficulty.

**Conversation length.** A long conversation may mean the agent is flailing — or that the customer is methodically working through a multi-part request that is going fine. Length is a reason to *check* progress, not a trigger by itself. The real signal underneath is trigger 3: is meaningful progress still happening?

**Self-reported confidence.** Asking the model "how confident are you?" and escalating below a threshold sounds principled and is not. A model's stated confidence correlates weakly with its actual correctness; it can be serenely confident while wrong and hesitant while right. (Confidence becomes useful only after calibration against labeled outcomes — that is lesson 5.5.) Routing on raw self-confidence systematically keeps the confidently-wrong cases, which are precisely the dangerous ones.

## Demand versus frustration

The first trigger has a subtlety worth teaching carefully, because both errors are common.

- **Explicit demand:** "Get me a human." "Transfer me to a person." → Escalate immediately. Do not attempt a fix first, do not explain why the agent could probably handle it.
- **Frustration without demand:** "This is ridiculous, I've been going in circles for an hour." → This is venting, not necessarily a request to transfer. If the fix is straightforward and within the agent's authority, the better move is to acknowledge the frustration plainly, offer to resolve it right now, and do so. Escalate if they then ask for a human, or repeat the demand.

The principle underneath both cases is respect for the person's stated preference, read accurately. Over-escalating frustration denies the customer a fast resolution they would have preferred; under-escalating an explicit demand denies them a choice they clearly made.

A compact decision procedure:

```python
def escalation_decision(state) -> str:
    if state.user_explicitly_requested_human:
        return "escalate_now"
    if state.policy_gap_or_ambiguity:
        return "escalate_with_context"
    if state.attempts_without_progress >= 2:
        return "escalate_with_context"
    if state.user_frustrated and state.fix_within_authority:
        return "acknowledge_and_resolve"
    return "continue"
```

Note what is absent from that function: sentiment scores, turn counts, confidence values.

## Ambiguity: the ask-versus-guess rule

Escalation is about handing work to a human. Ambiguity resolution is about handing a *question* back to the user — and the governing rule is simple:

**Whenever the cost of guessing wrong exceeds the cost of asking, ask.**

The canonical case is identity. A lookup for "J. Martinez" returns three matching customers. The tempting engineering move is a heuristic: pick the most recent account, or the one with an open order, or the one in the same city. Resist it. Acting on the wrong account — disclosing another person's order details, refunding the wrong card — is a privacy incident. Asking "could you confirm the email on the account, or the order number?" costs one message. The asymmetry is not close.

The same logic applies beyond identity:

- Two products match the description, at very different prices → ask which one.
- The request could mean cancel the subscription or pause it → ask; the outcomes differ irreversibly.
- A date is ambiguous between formats and a deadline hangs on it → ask.

And it has a converse: when the cost of asking exceeds the cost of a wrong guess *and the action is reversible*, proceed and make the assumption visible. "I've booked the morning slot; say the word if you'd rather have afternoon" beats a clarifying-question round trip. The skill is pricing both errors honestly, per decision, rather than adopting a blanket personality of either timidity or boldness.

Two refinements:

- **Ask for a discriminating identifier, not an open question.** "What's the order number or the email you used?" resolves ambiguity in one reply; "can you tell me more?" often does not.
- **Never reveal the ambiguity's contents.** Do not list the three matching customers for the user to pick from — that discloses other people's existence and fragments of their data. Ask for information only the right person would know.

## The handoff itself

When escalation happens, the human picking up the case does not have your transcript in their head — and should not have to reconstruct it. Hand over a structured summary:

```json
{
  "customer_id": "C-10482",
  "issue": "Refund promised ($86.40) not received; deadline Friday",
  "verified_facts": ["order ORD-77341 delivered 2026-03-04", "wrong model"],
  "attempted": ["checked refund status: no record", "searched payment ledger"],
  "likely_root_cause": "Refund approved in chat but never submitted to payments",
  "recommended_action": "Submit refund manually and confirm to customer",
  "escalation_reason": "policy_gap: no procedure for unsubmitted promised refunds"
}
```

Who the customer is, what was tried, what the root cause appears to be, what you recommend, and *why* it escalated. That last field matters beyond the single case: aggregated escalation reasons are how you discover which policy gaps to close and which tools to build. An escalation system that does not record its reasons cannot improve.

## Failure modes

- **Sentiment routing.** Easy-but-angry cases flood humans; hard-but-calm cases fail with the agent.
- **Confidence routing.** Confidently wrong answers sail through; hesitant correct ones get escalated.
- **The heuristic identity pick.** Most-recent-account wins, until it discloses a stranger's data.
- **Arguing with a demand.** One more attempt after "get me a human" costs more trust than the original problem.
- **The naked transfer.** Customer repeats everything to the human because the handoff carried no context — the single most resented escalation experience there is.
- **Escalating to avoid deciding.** Policy is actually clear; the agent escalates anyway. Track escalation reasons and audit a sample, or your human queue becomes a dumping ground.

## Key takeaways

- Escalate on three situational triggers: explicit request, policy gap, genuine inability to progress.
- Sentiment, length, and raw self-confidence misroute in both directions; do not wire escalation to them.
- Honor explicit demands immediately; meet frustration with acknowledgment and a fast fix when one is in reach.
- When guessing wrong costs more than asking, ask — above all for identity, and ask for a discriminating identifier without disclosing other people's data.
- Every escalation carries a structured summary including its reason; reasons, aggregated, are your improvement backlog.

---

**Previous:** [5.1 Manage conversation context](../01-5-1-manage-conversation-context/README.md) · **Next:** [5.3 Error propagation between agents](../03-5-3-error-propagation-between-agents/README.md)
