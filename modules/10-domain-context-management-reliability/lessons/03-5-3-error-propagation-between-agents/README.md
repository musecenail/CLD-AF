# 5.3 Error propagation between agents: failures as structured information

> **Source:** Domain 5 of the [CLD Certified Architect – Foundations certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written for this repository, teaching the same territory in new words with new examples; they are not a copy of Anthropic's content.

## Objectives

After this lesson you should be able to:

- Design a structured error format that lets a coordinator agent recover intelligently instead of guessing.
- Distinguish access failures from valid empty results, and explain why confusing them corrupts conclusions.
- Recognize the two bracketing anti-patterns — silent suppression and total collapse — and the mature pattern between them.
- Decide what a subagent should fix locally versus propagate upward.
- Make final synthesis annotate its own coverage gaps.

## The moment that decides everything

Picture a coordinator agent researching a question. It delegates to three subagents: one searches papers, one searches patents, one queries an internal database. Two return findings. The third times out.

What the coordinator receives next determines whether the system behaves intelligently or theatrically. Consider the two versions:

**Version A:** `search unavailable`

The coordinator now knows almost nothing. What was attempted? Did anything come back before the failure? Would a retry help, or is the source simply down? Is the gap fatal to the answer or a minor hole? Faced with that vacuum, a coordinator will do one of three things, all bad: retry blindly, abort the whole task, or — most commonly — proceed as if the missing third never existed and present a two-source answer with three-source confidence.

**Version B:** structured error context.

```json
{
  "status": "error",
  "error_type": "timeout",
  "category": "transient",
  "retryable": true,
  "attempted": "search(query='barite solubility 150C', source='papers', limit=20)",
  "partial_results": [
    {"claim": "Barite SI falls with heating in test brine", "source": "run-2026-12-27"}
  ],
  "elapsed_ms": 30000,
  "alternatives": ["narrow the query", "try the patents source", "reduce limit to 5"]
}
```

Now the coordinator can reason. The failure is transient and retryable, partial results exist, and there are named alternatives. It might retry with a narrower query, reassign the work, or proceed with the partial results plus a note about the gap. Structured errors turn failures into information — and information is what agents are for.

## Anatomy of a useful error

Each field earns its place by enabling a specific coordinator decision:

- **`error_type` / `category`** — transient (timeout, rate limit, 503), validation (bad input the caller can fix), permission (credentials or access), or business (the request is well-formed but not allowed). Category determines who can fix it: retry, caller, operator, or nobody.
- **`retryable`** — the single most decision-relevant boolean. It separates "try again, possibly differently" from "trying again is waste."
- **`attempted`** — exactly what was tried, with parameters. Without it, the coordinator cannot vary the attempt intelligently and may repeat the identical failing call.
- **`partial_results`** — whatever was salvaged before the failure. Partial evidence, clearly labeled partial, is usually worth far more than none.
- **`alternatives`** — the subagent often knows the neighboring options (another source, a narrower query, a cached copy). Surfacing them saves the coordinator from inventing recovery plans blind.

What does *not* belong: raw stack traces (noise for an agent consumer, and a leak risk), and vague prose apologies. The consumer of this error is a program making decisions; write for that consumer.

## Access failure is not an empty result

Two situations look superficially similar in a result list and demand opposite responses:

- **Access failure:** the system could not be reached or the query could not run. You learned nothing about the world; a retry might succeed.
- **Valid empty result:** the search ran correctly and found nothing. You learned something real: as far as this source knows, the thing does not exist.

Confusing them corrupts conclusions in both directions. Treat an empty result as an error and you waste retries, then possibly report a system problem where there is only an absence. Treat an error as an empty result and you fabricate a finding — "no prior work exists on X" — when in fact you never managed to look. In research, support, and compliance contexts, that fabricated negative is often the most damaging output a system can produce, because it closes questions that are actually open.

Make the distinction impossible to miss in your schemas: `status: "ok", results: []` versus `status: "error", ...` — never an empty list doing double duty for both. If a tool you wrap conflates them, fix it at your boundary before the result reaches an agent.

## The two anti-patterns

**Silent suppression.** A subagent catches an error and returns an empty or generic result as if it had succeeded. This feels robust — no crashes, dashboards stay green — and it is the most dangerous pattern in this lesson. The final answer quietly rests on missing evidence, nobody is alerted, and when the answer turns out wrong, there is no trail showing where the evidence went missing. Suppression converts a recoverable failure into an undetectable one.

**Total collapse.** One subagent fails and the whole workflow aborts, discarding good work from every other part of the system. This feels rigorous — "we don't ship partial answers" — but it wastes completed work, makes the system fragile in proportion to its size (with ten subagents, *something* is always failing), and trains operators to bypass the system entirely.

Both anti-patterns share a root cause: treating failure as an embarrassment to hide or a catastrophe to flee, rather than as ordinary information to route.

## The mature pattern: local recovery, honest propagation

Between suppression and collapse sits the design that works:

1. **Recover locally what is locally recoverable.** Transient timeout? Retry with backoff. Rate limited? Wait and retry. A subagent should exhaust cheap, obvious recovery before bothering the coordinator — but with bounded attempts, so recovery does not become an infinite loop.
2. **Propagate what you cannot fix, with context.** Category, attempted action, partial results, alternatives — the full structured error, upward, promptly.
3. **Let the coordinator decide the trade-off.** Retry differently, reassign, degrade gracefully, or abort — with eyes open about what is missing.
4. **Annotate coverage in the final answer.** Synthesis states which findings are well supported and which areas have gaps because a source was unavailable.

That fourth step is where reliability becomes visible to the user. Compare:

> "Barite precipitation risk is high across the temperature range studied."

versus

> "Barite precipitation risk is high across the temperature range studied (supported by the internal run and two papers). The patents source was unavailable during this analysis, so prior-art coverage is incomplete."

The second answer is not weaker; it is *calibrated*. It tells the reader exactly how much weight the conclusion can bear. An answer that knows its own limits is worth far more than a seamless answer that hides them.

## A small implementation sketch

```python
def run_subagent(task) -> dict:
    try:
        results = search(task.query, source=task.source)
        return {"status": "ok", "results": results}   # [] here means: looked, found nothing
    except Timeout:
        partial = search_partial(task.query, source=task.source)
        return {
            "status": "error",
            "error_type": "timeout",
            "category": "transient",
            "retryable": True,
            "attempted": f"search({task.query!r}, source={task.source!r})",
            "partial_results": partial,
            "alternatives": ["narrow query", "alternate source"],
        }
    except PermissionDenied:
        return {
            "status": "error",
            "error_type": "permission",
            "category": "permission",
            "retryable": False,
            "attempted": f"search({task.query!r}, source={task.source!r})",
            "partial_results": [],
            "alternatives": ["request access", "use public source"],
        }
```

Note the discipline: every path returns a status, empty results are only ever `ok`, and permission failures declare themselves non-retryable so nobody burns attempts on them.

## Failure modes checklist

- Bare error strings (`"failed"`, `"unavailable"`) that force the coordinator to guess.
- Empty list meaning both "nothing found" and "could not look."
- Retrying non-retryable errors (permission, validation) in a loop.
- Suppressing errors to keep success metrics green.
- Aborting the whole workflow for one component's failure.
- Synthesis that presents partial coverage as complete.
- Error messages containing raw internals — stack traces, credentials, other customers' data — propagated into contexts and logs where they do not belong.

## Key takeaways

- Errors are information; send them structured — category, retryable, attempted, partial results, alternatives.
- Access failure and valid empty result are opposites; your schema must never let one masquerade as the other.
- Silent suppression hides missing evidence; total collapse wastes good work. Recover locally, propagate honestly.
- Final answers annotate their own coverage gaps. Calibrated beats seamless.

---

**Previous:** [5.2 Escalation and ambiguity](../02-5-2-escalation-and-ambiguity/README.md) · **Next:** [5.4 Context in large codebase exploration](../04-5-4-context-in-large-codebase-exploration/README.md)
