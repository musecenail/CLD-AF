# 1.6 Task decomposition strategies

> **Source:** Task statement 1.6 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Explain why decomposition is a reliability decision, not just an organizational preference.
- Choose between fixed pipelines and dynamic decomposition based on how predictable the work is.
- Split multi-aspect work to avoid attention dilution, then recombine results with an integration pass.
- Design adaptive investigation plans whose subtasks are generated from what each step reveals.
- Set granularity, dependencies, and stopping criteria so a decomposition neither fragments nor sprawls.

## Why decomposition decides quality

Hand CLD one enormous prompt — "review this entire codebase," "research this market from every angle," "resolve everything in this customer's message" — and you reliably get a shallower result than the same work split into focused pieces. The failure has a name: **attention dilution**. A single pass must hold every aspect in mind at once, so each aspect gets a fraction of the care, findings contradict each other because no single thread of reasoning owned them, and the output drifts toward generic summary. It is the same reason a human reviewer asked to check security, performance, style, and correctness in one read-through catches less than four focused passes.

Decomposition is how you spend CLD's attention deliberately. Each subtask gets a clear goal, a bounded slice of context, and criteria for done. The architectural question is not whether to decompose — complex work always benefits — but *who decides the pieces, and when*: you, in advance, or CLD, as the work unfolds. Those are the two strategies, and choosing between them is a genuine design decision with different failure modes on each side.

## Fixed pipelines: when the shape of the work is known

A **fixed pipeline** (prompt chaining) is a predetermined sequence of steps, designed by you, executed the same way every time. It suits predictable, multi-aspect work: the aspects are known in advance, even if their content is not.

The classic example is reviewing a large codebase. A sound pipeline analyzes each file on its own first — one focused pass per file, looking for local defects — and then runs a separate cross-file integration pass that examines how the pieces interact: mismatched interfaces, duplicated logic, a change in one module that breaks an assumption in another. Neither pass alone suffices. Per-file review misses integration problems; a single whole-codebase pass dilutes attention across everything and misses both. The pipeline gets depth first, then breadth, in that order, every time.

Fixed pipelines shine when:

- The aspects of the work are enumerable in advance (files, sections, criteria, customer concerns).
- Consistency matters — every run should cover the same ground the same way, so results are comparable.
- Steps have known dependencies: extract before analyze, analyze before synthesize.
- You want predictable cost and latency, because the number of steps is bounded by design.

The cost is rigidity. A pipeline cannot notice that step two uncovered something demanding a step you never planned. When the work's shape is genuinely unknown, a fixed sequence either wastes effort on irrelevant stages or, worse, marches past the discovery that mattered.

## Dynamic decomposition: when the work must reveal its shape

**Dynamic decomposition** lets CLD generate the subtasks from what it finds. It suits open-ended investigation, where the steps cannot be known in advance because each answer changes the next question.

Adding comprehensive tests to an unfamiliar legacy codebase is the canonical case. Nobody can write the plan up front: you do not yet know the structure, which areas are critical, where the dependencies hide, or which modules are already covered. So the agent maps the structure first, identifies high-impact areas, then builds a prioritized plan — and revises that plan as exploration reveals tangled dependencies or surprising dead code. The plan is a living artifact, not a contract.

Dynamic decomposition shines when:

- The problem is exploratory: debugging an unknown failure, researching an unfamiliar topic, auditing a system you have not seen.
- Early findings should redirect later effort — there is no point polishing a plan built on wrong assumptions.
- Coverage matters more than uniformity: you want the agent to follow the interesting threads.

Its costs are unpredictability and drift. An agent generating its own subtasks can wander, duplicate work, chase tangents, or keep decomposing forever. That is why dynamic plans need explicit guardrails: a stated goal, quality criteria, a budget of steps or effort, and a stopping rule — coverage sufficient, questions answered, returns diminishing.

## Choosing, and mixing

| Signal | Lean fixed | Lean dynamic |
| --- | --- | --- |
| Can you list the aspects in advance? | Yes | No — discovery comes first |
| Must every run cover identical ground? | Yes | No — follow the evidence |
| Do early results change later steps? | Rarely | Constantly |
| Cost/latency predictability needed? | High | Flexible |
| Typical work | Code review, document processing, multi-concern triage | Legacy exploration, root-cause hunts, open research |

Most production systems mix both: a **fixed outer pipeline with dynamic investigation inside a stage**. A support system might always decompose a message into concerns, verify identity, investigate, and synthesize — fixed stages — while the investigation stage itself adapts to what each concern turns out to involve. A research system might fix the arc (scope, gather, analyze, synthesize, write) while letting the gather stage generate its own subtopics. The outer shape gives you control and observability; the inner freedom gives you adaptability where it pays.

## Granularity, dependencies, and recombination

Three details separate a good decomposition from a pile of fragments.

**Granularity.** Pieces that are too large reintroduce attention dilution inside each piece. Pieces that are too small create coordination overhead: context must be re-explained to every fragment, results arrive as confetti, and nobody owns the whole. A useful test: each subtask should have one clear goal, fit comfortably in one focused pass, and produce an output the next stage can consume without re-reading the raw material.

**Dependencies.** Map which pieces need which results. Independent pieces should run in parallel — three customer concerns investigated at once, ten files reviewed at once — because parallelism is free speed. Dependent pieces must be sequenced, and the dependency should be explicit in what you pass forward: the synthesis step receives findings *with* their sources and metadata, not a blended summary that has already lost attribution.

**Recombination.** Decomposition without a deliberate integration step produces disjoint fragments: three separate replies to one customer, per-file findings that never get checked against each other. Always design the merge: who synthesizes, against what criteria, and what happens when pieces disagree or leave gaps. In coordinator architectures, the coordinator owns this — reviewing coverage, noticing thin areas, and re-delegating targeted follow-ups until the whole is sufficient. Decomposition is a loop, not a one-way split.

A compact way to represent a plan, fixed or dynamic, makes dependencies and status inspectable:

```python
plan = [
    {"id": "map",      "goal": "Map module structure and entry points",
     "depends_on": [], "status": "done"},
    {"id": "hotspots", "goal": "Rank modules by change frequency and risk",
     "depends_on": ["map"], "status": "done"},
    {"id": "tests-core", "goal": "Write tests for billing and auth modules",
     "depends_on": ["hotspots"], "status": "in_progress"},
    {"id": "tests-rest", "goal": "Cover remaining high-impact modules",
     "depends_on": ["hotspots"], "status": "pending"},
]
```

Whether you wrote that list or CLD generated it, having it explicit means progress can be checked, resumed, and corrected — instead of living invisibly inside a long conversation.

## Worked example: two decompositions of "review this system"

Asked to review a payment service, a fixed pipeline runs the same aspects every time: per-file correctness, security pass, error-handling pass, then cross-file integration. It is boring, comparable across runs, and catches the known categories reliably. Asked instead to find why the service intermittently double-charges customers, no pipeline fits: the agent forms hypotheses, instruments, follows evidence from logs to a retry path to a race condition, generating each next step from the last discovery. Same system, same model — opposite strategies, chosen by how much of the work's shape is known before starting. Choosing wrong in either direction is expensive: a pipeline hunting an unknown bug checks everything except the cause; a free-form exploration doing routine review covers different ground every run and cannot be trusted for completeness.

## Failure modes

- **One giant prompt** for multi-aspect work: attention dilution, shallow and self-contradictory findings.
- **Over-decomposition:** slices so thin that coverage gaps have no owner and context is re-explained endlessly.
- **Duplication:** overlapping subtasks doing the same work because scope was never partitioned.
- **Premature lock-in:** a dynamic plan treated as fixed, executed faithfully after its assumptions died.
- **Endless replanning:** the agent revises the plan instead of doing the work; no stopping criteria.
- **No integration pass:** fragments delivered as-is, contradictions and gaps unexamined.
- **Serial execution of independent work:** correct but slow; parallelize what does not depend on itself.

## Key takeaways

- Decomposition spends attention deliberately; one giant prompt invites attention dilution and shallow, contradictory results.
- Fixed pipelines suit predictable, multi-aspect work — per-file analysis, then a cross-file integration pass — and give consistency and bounded cost.
- Dynamic decomposition suits open-ended investigation, where subtasks are generated and revised from what each step reveals, within explicit guardrails and stopping criteria.
- The selection rule: fixed when the shape of the work is known, dynamic when the work must reveal its shape; production systems often fix the outer stages and free the inner ones.
- Design granularity, dependencies, parallelism, and the recombination step as carefully as the split itself — decomposition is a loop with an integration pass, not a one-way fragmentation.

---

**Previous:** [1.5 Agent SDK hooks](../05-1-5-agent-sdk-hooks/README.md) · **Next:** [1.7 Session state: resumption and forking](../07-1-7-session-state/README.md) · [Module overview](../../README.md)
