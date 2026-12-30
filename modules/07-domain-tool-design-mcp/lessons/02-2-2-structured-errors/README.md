# 2.2 Structured error responses for MCP tools

> **Source:** Task statement 2.2 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material, not Anthropic's text.

## Objectives

By the end of this lesson you should be able to:

- Design an error payload that tells an agent what kind of failure occurred and what to do next.
- Distinguish transient, validation, permission, and business errors, and map each to the correct recovery action.
- Decide when an outcome is an error at all, versus a valid empty or partial result.
- Propagate failures from subagents to a coordinator with enough context to recover intelligently.
- Recognize error-handling anti-patterns: bare failure strings, leaked internals, and retry loops.

## Errors are instructions, not log lines

When a human developer sees a stack trace, they bring context the trace does not contain: they know which service is flaky, which policy is absolute, and which input format the API really wants. An agent has none of that. Everything CLD knows about a failure is what your tool returns, and it must immediately choose among four moves: retry, fix the input, explain to the user, or escalate. An error response is therefore not a diagnostic artifact — it is an instruction to a decision-maker, and it should be written like one.

The classic failure mode is the uniform error: every problem, from a network timeout to a policy refusal, comes back as `"Operation failed"` or `"Error: request could not be completed"`. Uniform errors prevent appropriate recovery because they erase the one fact the agent needs — *what kind* of failure this was. Faced with no information, the model improvises. It retries a refund that policy will never allow, burning turns and possibly confusing the customer. Or it gives up after a one-second timeout on a call that would have succeeded on a second attempt. Neither behavior is a model defect; both are the predictable result of an interface that withholds the deciding information.

## The anatomy of a structured error

A structured error returns metadata alongside the message. Four fields carry most of the weight:

```json
{
  "isError": true,
  "errorCategory": "business",
  "isRetryable": false,
  "message": "Refunds above $500 require human approval. Explain this to the customer and offer to escalate to a support specialist."
}
```

- **`isError`** marks the result as a failure rather than data. In MCP this is a first-class flag on the tool result, distinct from a protocol-level error: the call itself succeeded, but the tool is reporting that the operation did not.
- **`errorCategory`** classifies the failure so the agent can select a recovery strategy without parsing prose.
- **`isRetryable`** answers the single most consequential question — could calling again, unchanged, plausibly succeed? Making this explicit removes guesswork.
- **`message`** is written for two audiences at once: it tells the agent what happened and, where relevant, gives it language it can relay to the user.

Optional fields earn their place when they change the agent's next move: a stable `errorCode` for programmatic handling, field-level `details` for validation problems, a `retryAfterMs` hint for rate limits, or a `suggestedAction` naming the alternative tool or escalation path. Add fields that alter behavior; skip fields that merely decorate.

## Four categories, four next actions

The category taxonomy works because each category implies a different correct response:

| Category | Typical causes | Retryable? | Correct next action |
| --- | --- | --- | --- |
| `transient` | Timeout, connection reset, service temporarily unavailable, rate limit | Yes | Retry, ideally after a pause or with backoff |
| `validation` | Malformed identifier, missing required field, out-of-range value | Only after fixing input | Correct the argument and resubmit |
| `permission` | Missing scope, expired credentials, role lacks access | No | Stop trying this path; use an alternative or escalate |
| `business` | Policy limit, rule violation, ineligible request | No | Explain clearly to the user; do not retry — the answer will not change |

Two distinctions in this table deserve emphasis. First, **validation errors are retryable only in a qualified sense**: resubmitting the identical call is pointless, but resubmitting a corrected call is exactly right. Good validation errors therefore name the offending field and the expected format, so the agent can self-correct in one step instead of guessing:

```json
{
  "isError": true,
  "errorCategory": "validation",
  "isRetryable": true,
  "message": "order_id must be 5-8 digits with no prefix. Received 'ORD-12345'; resubmit as '12345'.",
  "details": { "field": "order_id", "expected": "^[0-9]{5,8}$" }
}
```

Second, **permission and business errors look similar but demand different conversations**. A permission error means *this agent* cannot perform the action, though someone or something else might — the remedy is a different path or an escalation with context. A business error means the request itself violates a rule, and no amount of re-routing changes that; the remedy is an honest explanation. Conflating them produces agents that either apologize for policies as if they were technical glitches, or escalate routine policy explanations to humans who cannot override them either.

## A worked example: the refund that should not be retried

Consider a support agent with an `issue_refund` tool and a customer requesting $750 back. With a bare `"Refund failed"` response, the agent's options are all bad: retry (fails again, wastes turns, may look broken to the customer), invent a plausible-sounding reason (risks stating something false about company policy), or give a vague apology that leaves the customer no path forward.

With the structured business error shown earlier, every element steers toward the right behavior. The category says this is a rule, not a malfunction. `isRetryable: false` closes off the retry loop. The message supplies both the fact (the $500 threshold, human approval) and the script (explain, offer escalation). The agent's next message practically writes itself, and it is accurate. That is the standard to hold every error response to: **after reading this error, does the agent know exactly what to do next?**

## Empty results and partial results are not errors

A successful search that finds nothing is a meaningful answer: the thing does not exist, or does not exist under those criteria. Returning it as an error teaches the agent that "nothing found" means "system broken," and it will respond accordingly — retrying the search, trying synonymous queries, or telling the user the lookup failed. Access failures need retry decisions; valid empty results need interpretation. Keep them separate in your return types:

```json
{ "isError": false, "results": [], "message": "No orders found for this customer in the last 90 days." }
```

The same logic applies to **partial success**. If a tool queried three data sources and one timed out, returning a total failure throws away two sources' worth of usable data and forces an all-or-nothing retry. Return what succeeded, flag what did not, and let the agent decide whether the partial picture is enough or worth completing:

```json
{
  "isError": false,
  "partial": true,
  "results": ["...inventory data...", "...pricing data..."],
  "warnings": [{ "source": "shipping_estimates", "errorCategory": "transient", "isRetryable": true }]
}
```

## Recover locally, escalate with context

In multi-agent systems, error design also decides who gets bothered. The principle is **local recovery first**: a subagent should absorb transient failures itself — retry with backoff, try an alternative query formulation, fall back to a secondary source — and involve the coordinator only when it genuinely cannot recover. Escalating every timeout floods the coordinator with noise it cannot act on better than the subagent could.

When a subagent does propagate an error upward, the payload should carry what the coordinator needs to make a recovery decision: what was attempted, what partial results exist, and what alternatives remain. Compare `"search unavailable"` with a report that says the primary index timed out twice, a cached snapshot from yesterday is available, and two of five sub-queries completed. The first forces the coordinator to either abandon the task or restart it blindly; the second lets it choose between proceeding with partial data, waiting, or reassigning the work. Context-rich propagation is what separates a system that degrades gracefully from one that fails in cascade.

## What not to put in an error

Structured does not mean verbose, and it never means leaky. Stack traces, SQL statements, internal hostnames, and raw exception text waste context, can expose sensitive details, and occasionally hand the model text it will faithfully repeat to a user. Translate internal failures into the category taxonomy at the tool boundary and keep diagnostics in your own logs, keyed by an error code or correlation ID the agent can quote but not interpret. Similarly, avoid error messages that instruct the agent to do something unsafe or outside its role — the message field is powerful precisely because the model treats it as guidance, so write it as guidance you actually endorse.

Finally, test your errors the way you test tool selection. For each tool, enumerate its realistic failure modes, confirm each maps to exactly one category, and run the agent against simulated failures to verify it retries only what is retryable, fixes what is fixable, and explains what is final. Error paths are where agents meet reality; design them with the same care as the happy path.

## Key takeaways

- An error returned to an agent is an instruction for its next decision; uniform `"Operation failed"` responses force it to improvise, usually badly.
- Structure every error with `isError`, an `errorCategory`, an `isRetryable` flag, and a message the agent can act on and relay.
- Four categories imply four actions: transient → retry; validation → fix and resubmit; permission → reroute or escalate; business → explain, never retry.
- Empty results are answers, not failures, and partial successes should return usable data with warnings rather than collapsing into total failure.
- Subagents recover from transient failures locally and escalate only with context: what was attempted, what partial results exist, what alternatives remain.
- Keep internals (stack traces, queries, secrets) in your logs; the agent gets categories and guidance, not diagnostics.

---

**Previous:** [2.1 Design effective tool interfaces](../01-2-1-tool-interfaces/README.md) · **Next:** [2.3 Distribute tools across agents and configure tool choice](../03-2-3-tool-distribution-choice/README.md) · [Module overview](../../README.md)
