# Module 10: Domain 5 — Context Management & Reliability

> **Source:** [CLD Certified Architect – Foundations certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification)
>
> These are original study notes written for this repository. They teach the same territory as the source material in new words, with new examples; they are not a copy of Anthropic's content.

## Overview

Earlier modules were about giving an agent capability: loops, tools, prompts, configuration. This module is about keeping that capability trustworthy over time. In production, agents rarely fail because the model was not clever enough. They fail because a long conversation quietly lost a number, an error was hidden instead of surfaced, a system escalated at the wrong moment, or an answer sounded certain when the evidence underneath it was thin.

Context management and reliability is the discipline of preventing exactly those failures. It covers six connected habits:

1. Preserve critical information across long interactions.
2. Escalate and resolve ambiguity on the right signals.
3. Propagate errors honestly between agents.
4. Manage context during large codebase exploration.
5. Calibrate human review instead of guessing where it is needed.
6. Preserve provenance so claims stay attached to their sources.

Each habit is a design decision you make before deployment, not a rescue you improvise afterward. Together they are the difference between a brilliant demo and a system you would let talk to customers unattended.

## Table of contents

- [Module map](#module-map)
- [1. Preserving critical information](#1-preserving-critical-information)
- [2. Escalation and ambiguity](#2-escalation-and-ambiguity)
- [3. Error propagation between agents](#3-error-propagation-between-agents)
- [4. Context in large codebase exploration](#4-context-in-large-codebase-exploration)
- [5. Human review and confidence calibration](#5-human-review-and-confidence-calibration)
- [6. Provenance and uncertainty in synthesis](#6-provenance-and-uncertainty-in-synthesis)
- [Common mistakes](#common-mistakes)
- [Key takeaways](#key-takeaways)
- [Next module](#next-module)

## Module map

| # | Topic | One-line summary |
|---|-------|------------------|
| 5.1 | Manage conversation context | Keep load-bearing facts verbatim, outside summarized prose, and trim tool output before it crowds out the conversation. |
| 5.2 | Escalation and ambiguity | Escalate on explicit requests, policy gaps, and genuine dead ends — never on sentiment or self-reported confidence. |
| 5.3 | Error propagation | Send structured failure context upward so a coordinator can recover intelligently instead of guessing. |
| 5.4 | Large codebase exploration | Externalize memory into scratchpads and summaries so long sessions do not drift into generic answers. |
| 5.5 | Human review and calibration | Measure accuracy by segment and calibrate confidence before using it to route work. |
| 5.6 | Provenance and uncertainty | Carry claim-to-source mappings through synthesis and annotate conflicts instead of silently picking a winner. |

## 1. Preserving critical information

### The context window is working memory, not long-term memory

The model remembers whatever you put in front of it on each request. Everything the agent knows about a conversation has to be carried there deliberately. That has a sharp consequence: as conversations grow, teams compress them, and summarization is where precision goes to die.

Consider a customer who says: *"My order arrived on the 4th, the refund promised was $86.40, and I need this resolved before Friday."* A summary might turn that into *"a customer with a delivery issue expecting a refund soon."* The amount is gone. The date is gone. The deadline is gone. The model will then reason fluently over that vague summary and may invent plausible replacements, because filling gaps is what language models do. The failure is silent, and it usually surfaces as a confident, wrong, oddly specific answer.

### Separate facts from narrative

The defense is a persistent **case-facts block**: a small, structured set of transactional details that must survive verbatim — identifiers, amounts, dates, statuses, and commitments made to the user. That block lives outside the summarized history and is included in every prompt, unchanged by compression. The conversation around it can be summarized as aggressively as you like, because the load-bearing details are no longer stored in prose.

```python
case_facts = {
    "customer_id": "C-10482",
    "order_id": "ORD-77341",
    "refund_promised_usd": 86.40,
    "delivered_on": "2026-12-04",
    "deadline": "Friday",
    "status": "awaiting_refund",
}

def build_prompt(summary: str, latest_message: str) -> str:
    facts = "\n".join(f"- {k}: {v}" for k, v in case_facts.items())
    return (
        "## Case facts (authoritative, do not infer beyond these)\n"
        f"{facts}\n\n## Conversation summary\n{summary}\n\n"
        f"## Latest message\n{latest_message}"
    )
```

A useful mental model is a pilot's checklist clipped to the dashboard. The flight may be long and cockpit conversation may wander, but the checklist is always in view and never rewritten from memory. When you design an agent, ask which five or ten facts would cause real harm if they blurred, and give those facts a permanent, structured home.

### Tool output is the second leak

An order lookup may return forty fields — internal codes, warehouse notes, marketing flags. If only five matter, the other thirty-five are not harmless: they consume context, dilute attention, and over a long session accumulated tool output can crowd out the actual conversation. Trim at the boundary, shaping each response to the fields the agent needs.

Position matters too. Models use information at the beginning and end of a long input more reliably than information buried in the middle — the **lost-in-the-middle** effect. Design around it: key findings first, clear section headers, important material easy to find. Context design is information architecture for a reader who reads everything and remembers unevenly.

## 2. Escalation and ambiguity

Good escalation is a feature, not a failure, but it has to trigger on the right signals. There are three legitimate triggers:

1. **The person asks for a human.**
2. **Policy is silent or ambiguous** about the request, so the agent would have to invent a rule to proceed.
3. **The agent cannot make meaningful progress** despite reasonable attempts.

Notice what is not on that list: a long conversation, an angry-sounding user, or the model reporting low confidence in itself. Sentiment is a poor proxy for difficulty — furious customers often have trivial problems, and calm customers sometimes have genuinely hard ones. Self-reported confidence is also unreliable; a model can be confidently wrong and hesitantly right. Routing on those signals escalates easy cases, keeps hard ones, and teaches you nothing from either.

### Demand versus frustration

If someone explicitly demands a human, honor that immediately. Arguing, or insisting on one more attempt, converts a service interaction into a power struggle. But frustration is not the same as a demand. When someone is venting and the fix is straightforward and within the agent's authority, acknowledge the frustration plainly, offer to resolve it right now, and escalate only if they repeat the request. The principle underneath both cases is respect for the person's stated preference, read accurately.

### Ambiguity: ask, don't guess

Suppose a lookup for a name returns three matching customers. The tempting engineering move is a heuristic — pick the most recent, or the one with an open order. Resist it. Acting on the wrong account is far worse than asking one clarifying question. Whenever the cost of guessing wrong exceeds the cost of asking, ask. That single rule prevents a remarkable share of production incidents.

When you do escalate, hand over a structured summary — who the customer is, what was tried, what the root cause appears to be, and what action you recommend — because the human picking up the case does not have your transcript in their head.

## 3. Error propagation between agents

Imagine a coordinator delegating research to three subagents, and one times out. What the coordinator receives next determines everything. A bare `search unavailable` tells it almost nothing: not what was attempted, not whether partial results exist, not whether retrying could help.

Structured error context turns failures into information:

```python
{
    "status": "error",
    "error_type": "timeout",          # transient | validation | permission | business
    "retryable": True,
    "attempted": "search(query='barite solubility 150C', source='papers')",
    "partial_results": [{"claim": "...", "source": "https://..."}],
    "alternatives": ["narrow the query", "try the patents source"],
}
```

With that, the coordinator can retry with a narrower query, route the work elsewhere, or proceed with two sources and note the gap.

### Access failure is not an empty result

Two situations look similar and demand opposite responses. An **access failure** means a system could not be reached and a retry might succeed. A **valid empty result** means the search worked and found nothing. Treating an empty result as an error wastes retries; treating an error as an empty result fabricates the conclusion that nothing exists. Your error design should make that distinction impossible to miss.

### The two anti-patterns

- **Silent suppression:** a subagent catches an error and returns an empty or generic result as if it succeeded. Dashboards stay green; the final answer quietly rests on missing evidence.
- **Total collapse:** one subagent fails and the whole workflow aborts, discarding good work everywhere else.

The mature pattern sits between them. Subagents recover locally from transient problems and propagate upward only what they cannot fix, together with what they tried and what they salvaged. The final synthesis then annotates its own coverage: which findings are well supported, and which areas have gaps because a source was unavailable. An answer that knows its own limits is worth far more than a seamless answer that hides them.

## 4. Context in large codebase exploration

Codebase exploration is one of the most context-hungry tasks there is, and long sessions degrade recognizably. Early on, the model cites specific classes it actually found; hours later, it describes "typical patterns" — what codebases like this usually do — instead of what this one does. The answers read beautifully and are wrong in the details that matter.

Countermeasures:

- **Scratchpad files.** Record key findings on disk, where they survive context compaction and can be re-read on demand.
- **Delegation.** Subagents investigate narrow questions ("trace how a refund flows through the system") and return summaries, while the main agent keeps hold of the overall map.
- **Phase summaries.** Summarize each exploration phase before starting the next, and inject that summary into the next phase's context.
- **Structured state export.** Agents write their state to a known location with a manifest, so a crashed session resumes from what was known rather than from zero.
- **Compaction on purpose.** When verbose discovery output fills the window, compact deliberately instead of letting the platform truncate whatever happens to be oldest.

The theme is the same as section 1: memory that matters should live somewhere structured and durable, not only in an ever-growing transcript.

## 5. Human review and confidence calibration

Consider an extraction pipeline reporting 97% overall accuracy. That number feels like permission to remove humans from the loop — but aggregate accuracy hides weak segments. Perhaps one document type fails a third of the time, or one field is systematically misread when it appears in a footnote. The average stays pretty while an important slice quietly bleeds.

Before reducing review:

- **Measure by segment** — accuracy by document type, by field, by source.
- **Audit what you trust.** Use stratified random sampling of high-confidence output, sampling across segments so novel error patterns surface instead of hiding in the majority class. Targeted checks find the errors you already imagine; random audits find the ones you do not.

### Confidence is not accuracy until calibrated

Asking the model for a confidence score per field and routing low-confidence items to reviewers is a good instinct with a catch: raw confidence means little until you compare it against actual correctness on labeled data. Perhaps a stated 90% really means 90% in your pipeline. Perhaps it means 70%. Thresholds set on uncalibrated confidence are decoration.

Once calibrated, routing becomes rational: low-confidence extractions and contradictory sources go to humans first, because reviewer capacity should be spent where it changes outcomes. The goal is neither maximum automation nor maximum review, but a measured allocation of human attention to where errors are likely and costly.

## 6. Provenance and uncertainty in synthesis

Attribution is usually the first casualty of summarization. A research agent gathers findings from a dozen documents, a synthesis step compresses them into a clean report, and somewhere in that compression the link between each claim and its source is dropped. The result reads authoritatively and cannot be verified. If a number is wrong, nobody can find where it came from.

The fix is structural. Require subagents to emit **claim-to-source mappings** as structured data, and require synthesis to preserve and merge them:

```json
{
  "claim": "Barite solubility rises modestly with pressure at 150°C",
  "source": "internal-run-2026-12-27",
  "excerpt": "SI moved 1.72 -> 1.32 from 10 to 1000 bar",
  "published": "2026-12-27",
  "confidence": "well-supported"
}
```

Provenance has to be data the system carries, not a hope the prompt expresses.

### Conflicts and dates

When two credible sources report different figures, the worst outcome is the agent silently choosing one and presenting it as settled fact. Present both, annotated with sources and dates, and let the coordinator or reader reconcile them. Dates matter: a figure from three years ago and a figure from last quarter are not necessarily contradicting each other, and without publication or collection dates, synthesis misreads change over time as disagreement.

Organize reports so well-established findings are separated from contested ones, and match format to content — financial data in tables, narrative in prose, technical findings as structured lists. These are not cosmetic choices; they are how a reader audits your agent's work, and auditability is what turns output into something an organization can rely on.

## Common mistakes

- **Summarizing everything, including the numbers.** Amounts, dates, and IDs belong in a structured facts block, not in prose that gets compressed.
- **Returning raw tool payloads.** Forty fields in, attention diluted, context gone. Trim at the boundary.
- **Escalating on sentiment or self-confidence.** Both are weak signals that misroute work in both directions.
- **Guessing through ambiguity.** Picking one of three matching customers by heuristic instead of asking.
- **Silent suppression and total collapse.** Hiding subagent errors, or aborting everything because one part failed.
- **Trusting aggregate accuracy.** A 97% average can hide a segment failing a third of the time.
- **Routing on uncalibrated confidence.** A threshold is only meaningful after you know what the score means.
- **Dropping attribution in synthesis.** Clean prose, unverifiable claims.

## Key takeaways

- Facts that must not blur get a permanent structured home outside summarized prose.
- Tool output is trimmed before it accumulates; key findings go first, with clear headers.
- Escalation triggers on explicit requests, policy gaps, and genuine inability to progress — and ambiguity is resolved by asking.
- Errors travel as structured information; access failures are never confused with empty results; final answers annotate their own coverage gaps.
- Long explorations externalize memory into scratchpads, summaries, and manifests.
- Accuracy is measured by segment, confidence is calibrated before it routes work, and every claim keeps its source attached, with conflicts annotated rather than arbitrated.

Build those habits in and your agents will not merely be capable — they will be honest about what they know, which is the foundation every other module stands on.

## Lessons

One file per task statement, at full teaching depth:

| # | Lesson |
|---|--------|
| 5.1 | [Manage conversation context](lessons/01-5-1-manage-conversation-context/README.md) |
| 5.2 | [Escalation and ambiguity](lessons/02-5-2-escalation-and-ambiguity/README.md) |
| 5.3 | [Error propagation between agents](lessons/03-5-3-error-propagation-between-agents/README.md) |
| 5.4 | [Context in large codebase exploration](lessons/04-5-4-context-in-large-codebase-exploration/README.md) |
| 5.5 | [Human review and confidence calibration](lessons/05-5-5-human-review-and-confidence-calibration/README.md) |
| 5.6 | [Provenance and uncertainty in synthesis](lessons/06-5-6-provenance-and-uncertainty-in-synthesis/README.md) |

## Next module

Everything so far concerned how to design CLD systems; the final two modules concern where they run. Continue to [Module 11: CLD with Amazon Bedrock](../11-CLD-with-amazon-bedrock/README.md).
