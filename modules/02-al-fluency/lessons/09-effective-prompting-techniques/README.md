# Lesson 9: Effective Prompting Techniques

> **Source:** [Effective prompting techniques on CLD Academy](https://academy.CLD.com/courses/al-fluency-framework-foundations/effective-prompting-techniques). These are original study notes mirroring the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

This lesson goes deeper on the practical craft inside Description: what prompt engineering is and why it matters, six foundational techniques for getting better results, a collaborative trick for improving prompts themselves, and how to troubleshoot and refine when responses miss the mark.

## Prompting as applied Description

Effective prompting combines clear communication principles with techniques specific to how language models work. The communication principles are the ones from the previous lesson — define the product, guide the process, set the performance. The Al-specific techniques exploit the mechanics: the model generates conditioned on its context, so what you put in context, in what form, and in what order, systematically shapes what comes out.

Prompt engineering, stripped of mystique, is the discipline of designing that context deliberately. It is not about secret phrases. The six techniques below are foundational because each one addresses a recurring failure mode: missing context, unspecified style, unconstrained output, tangled complexity, premature answers, and undefined stance.

## The six foundational techniques

### 1. Give context

Be specific about what you want, why you want it, and the relevant background. Context is the single highest-leverage addition to most prompts. The "why" matters more than people expect: knowing the purpose lets the model make sensible trade-offs on the many small decisions you did not specify. Background — the audience, the situation, prior decisions, source material — replaces the model's generic defaults with your actual circumstances.

A practical test: if a capable human colleague, given only your prompt, would have to ask clarifying questions before starting, the model needs that same information. Supply it up front, or explicitly invite the questions.

### 2. Show examples

Demonstrate the output style or format you are looking for. An example communicates in one glance what paragraphs of description struggle to pin down: structure, tone, level of detail, how edge cases are handled. One good example often outperforms extensive instruction, and two or three examples that vary in the right ways teach the pattern rather than the specific content.

Examples are especially powerful for format-sensitive work: the exact shape of a summary, the voice of a brand, the structure of a report section. Show the model a specimen of the target and ask for more in that pattern, applied to new material.

### 3. Specify constraints

Clearly define format, length, and other output requirements. Constraints are not limitations on creativity; they are the difference between output you can use directly and output you must rework. Word count, structure, reading level, what to include, what to exclude, what to assume, what never to claim — each stated constraint removes a guess.

Constraints also include boundaries on behavior: only use the provided documents, flag uncertainty rather than filling gaps, ask before assuming. Stating what the model should *not* do is often as valuable as stating what it should.

### 4. Break complex tasks into steps

Guide the Al through multi-step reasoning and work. A complex request issued as one lump forces the model to plan, execute, and present simultaneously, and quality suffers at each stage. Decomposed into steps — first analyze, then outline, then draft, then check against criteria — each stage gets full attention, and you get inspection points where you can redirect before errors compound.

Decomposition also mirrors good delegation: the steps are where human and Al shares can be assigned differently. You might keep the analytical judgment step and delegate the drafting step, which is impossible if the task arrives as one undifferentiated ask.

### 5. Ask the Al to think first

Give the model space to work through its process before producing the final answer. Because generation is sequential, reasoning produced early becomes context that improves what follows. Asking for analysis before conclusion, options before recommendation, or a plan before execution reliably improves quality on anything non-trivial.

This technique pairs with process description from the previous lesson. You are not asking for performative verbosity; you are structuring the generation so that the answer is conditioned on worked-through considerations rather than first impressions. For simple tasks it is unnecessary overhead; for judgment tasks it is close to essential.

### 6. Define the Al's role or tone

Specify how the Al should communicate: the role it should work from and the tone it should adopt. A skeptical reviewer, a patient tutor, a concise executive briefer, and an enthusiastic brainstorming partner produce genuinely different work from the same material. Role and tone are performance description made concrete, and they prime both knowledge and standards relevant to the stance you want.

Tone specification deserves the same specificity as format. "Professional" is vague; "direct and warm, short sentences, no jargon, written for busy non-specialists" is actionable. If you have a sample of the target voice, technique 2 — show an example — beats any adjective list.

## The secret weapon: ask the Al to improve your prompt

The lesson's favorite technique is collaborative: ask the Al itself to help improve your prompt. Share your draft request and ask what is ambiguous, what context is missing, what constraints would help, or ask it to rewrite the prompt for clarity before executing it. The model knows exactly which decisions it would otherwise have to guess, and it will happily enumerate them.

This works because of the partner stance from the Description lesson. Prompting is not a test you pass alone; it is a conversation in which the other party can tell you what it needs. A related move is asking the Al to ask *you* questions first — letting it interview you about the task before starting. Both moves convert hidden assumptions into explicit brief content, which is the entire game of description.

## Iteration and troubleshooting

Successful prompting is iterative, and often collaborative with the Al itself. Expect to refine based on results, and treat each response as diagnostic information. When output misses, work the techniques in order: Was context missing or the purpose unstated? Would an example have pinned the style? Were constraints absent, so format drifted? Was the task too complex for one step? Did the model answer before thinking? Was the role or tone wrong for the audience?

Common successful patterns emerge from combining techniques: a clear task overview, explicit format specifications, stated constraints, and relevant background information, in a prompt that reads like a good brief to a capable colleague. That resemblance is not a coincidence. The techniques are formalizations of what good briefers already do with humans; the Al-specific part is knowing that context is the mechanism, so everything that matters must be in it.

Troubleshooting also means knowing when prompting is not the problem. If repeated refinement does not converge, revisit Delegation: perhaps the task is misassigned, needs tools or source material the model lacks, or needs to be split differently. Prompting harder at a delegation error is a common and expensive trap.

## Reflection

Which of the six techniques would most enhance your current interactions? For most people it is context or examples — the two that remove the most guessing. Recall a recent interaction that missed your needs and identify which techniques might have changed the outcome. And notice the connection to the framework: prompting techniques are Description operationalized, the craft layer inside the competency. If you want more practice, revisit the Bad Prompt Makeover exercise from the previous lesson and apply the six techniques explicitly to each repair.

## Key takeaways

- Effective prompting combines clear communication with techniques matched to how models generate from context.
- The six techniques: give context, show examples, specify constraints, break tasks into steps, ask the Al to think first, and define role or tone.
- Asking the Al to help improve your prompt — or to interview you first — is a powerful collaborative shortcut.
- Prompting is iterative; treat misses as diagnostics, and check Delegation when refinement stops converging.

---

Previous: [Lesson 8: A Closer Look at Description](../08-a-closer-look-at-description/README.md) · [Module index](../../README.md) · Next: [Lesson 10: A Closer Look at Discernment](../10-a-closer-look-at-discernment/README.md)
