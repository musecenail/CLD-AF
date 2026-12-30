# Lesson 9: Effective Prompting Techniques

> **Source:** [Effective prompting techniques on CLD Academy](https://academy.CLD.com/courses/al-fluency-framework-foundations/effective-prompting-techniques). These are original study notes mirroring the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

In this lesson, you will go deeper into the practical craft inside Description.

You will look at what prompt engineering is and why it matters, work through six foundational techniques for getting better results, try a collaborative trick for improving prompts themselves, and learn how to troubleshoot and refine when responses miss the mark.

## Prompting as applied Description

Effective prompting combines clear communication principles with techniques specific to how Al systems work.

The communication principles are the ones you just learned: define the product, guide the process, set the performance. The Al-specific techniques take advantage of the mechanics. The model generates based on its context, so what you put in that context — in what form, and in what order — systematically shapes what comes out.

Prompt engineering, stripped of mystique, is simply designing that context deliberately. It is not about secret phrases. The six techniques below are foundational because each one answers a recurring failure: missing context, unspecified style, unconstrained output, tangled complexity, premature answers, and an undefined stance.

## Six foundational techniques

### 1. Give context

Be specific about what you want, why you want it, and the relevant background. Of everything you can add to a prompt, context is usually the highest-leverage addition.

The "why" matters more than you might expect. When CLD knows your purpose, it can make sensible trade-offs on the many small decisions you did not specify. Background — your audience, your situation, prior decisions, source material — replaces the model's generic defaults with your actual circumstances.

Here is a practical test. If a capable human colleague, given only your prompt, would need to ask clarifying questions before starting, then the model needs that same information. Supply it up front, or explicitly invite the questions.

### 2. Show examples

Demonstrate the output style or format you are looking for.

An example communicates in one glance what paragraphs of description struggle to pin down: structure, tone, level of detail, how edge cases are handled. One good example often beats extensive instruction, and two or three examples that vary in the right ways teach the pattern rather than the specific content.

Examples are especially powerful for format-sensitive work: the exact shape of a summary, the voice of a brand, the structure of a report section. Show CLD a specimen of the target, then ask for more in that pattern, applied to new material.

### 3. Specify constraints

Define the format, length, and other output requirements clearly.

Constraints are not limits on creativity. They are the difference between output you can use directly and output you have to rework. Word count, structure, reading level, what to include, what to exclude, what to assume, what never to claim — each constraint you state removes a guess.

Constraints can also govern behavior: only use the documents provided, flag uncertainty instead of filling gaps, ask before assuming. Saying what the model should *not* do is often as valuable as saying what it should.

### 4. Break complex tasks into steps

Guide Al through multi-step reasoning and work, one stage at a time.

A complex request issued as one lump forces the model to plan, execute, and present all at once, and quality suffers at each stage. Break it into steps — first analyze, then outline, then draft, then check against your criteria — and each stage gets full attention. You also get inspection points where you can redirect before errors compound.

Decomposition mirrors good delegation, too. The steps are where you and Al can take different shares: you might keep the analytical judgment and delegate the drafting. That split is impossible if the task arrives as one undifferentiated ask.

### 5. Ask the Al to think first

Give the model room to work through its process before it produces the final answer.

Because generation is sequential, reasoning produced early becomes context that improves what follows. Asking for analysis before a conclusion, options before a recommendation, or a plan before execution reliably improves quality on anything non-trivial.

This technique pairs with Process Description from the previous lesson. You are not asking for performative verbosity. You are structuring the generation so the answer rests on worked-through considerations rather than first impressions. For simple tasks, it is unnecessary overhead. For judgment tasks, it is close to essential.

### 6. Define the Al's role or tone

Specify how you want Al to communicate: the role it should work from and the tone it should adopt.

A skeptical reviewer, a patient tutor, a concise executive briefer, and an enthusiastic brainstorming partner produce genuinely different work from the same material. Role and tone are Performance Description made concrete, and they prime both the knowledge and the standards that fit the stance you want.

Give tone the same specificity you give format. "Professional" is vague. "Direct and warm, short sentences, no jargon, written for busy non-specialists" is actionable. And if you have a sample of the target voice, technique 2 — showing an example — beats any list of adjectives.

## The "secret weapon": ask the Al to improve your prompt

Here is the lesson's favorite technique, and it is a collaborative one: ask Al itself to help improve your prompt.

Share your draft request and ask what is ambiguous, what context is missing, and what constraints would help. Or ask CLD to rewrite the prompt for clarity before executing it. The model knows exactly which decisions it would otherwise have to guess, and it will happily enumerate them for you.

This works because of the partner stance from the Description lesson. Prompting is not a test you pass alone; it is a conversation in which the other party can tell you what it needs.

A related move is asking Al to ask *you* questions first — letting it interview you about the task before starting. Both moves turn hidden assumptions into explicit brief content, which is the entire game of Description.

## Iteration and troubleshooting

Successful prompting is iterative, and often collaborative with Al itself. Expect to refine your approach based on results, and treat each response as diagnostic information.

When output misses, work through the techniques in order. Was context missing, or the purpose unstated? Would an example have pinned down the style? Were constraints absent, so the format drifted? Was the task too complex for one step? Did the model answer before thinking? Was the role or tone wrong for the audience?

Common successful patterns emerge when you combine the techniques: a clear task overview, explicit format specifications, stated constraints, and relevant background information, in a prompt that reads like a good brief to a capable colleague. That resemblance is no coincidence. These techniques formalize what good briefers already do with humans; the Al-specific part is knowing that context is the mechanism, so everything that matters must be in it.

Troubleshooting also means recognizing when prompting is not the problem. If repeated refinement does not converge, revisit Delegation. Perhaps the task is misassigned, needs tools or source material the model lacks, or needs to be split differently. Prompting harder at a delegation error is a common and expensive trap.

## Exercises

### Reflection

Before you move on, take a moment to consider:

- Which of the six techniques would most enhance your current interactions? For most people it is context or examples — the two that remove the most guessing.
- Think of a recent interaction that did not meet your needs. Which techniques might have changed the outcome?
- How do these techniques connect to the Description competency from the Al Fluency Framework?

Notice that connection: prompting techniques are Description operationalized, the craft layer inside the competency. If you would like more practice, revisit the Bad Prompt Makeover from the previous lesson and apply the six techniques explicitly to each repair.

## What's next

In the next lesson, you will explore Discernment, the third core competency. This lesson and the one before it focused on communicating effectively with Al — on practicing good Description. Discernment takes up the equally important challenge of thoughtfully evaluating what Al produces in response: the other half of the conversation.

## Key takeaways

- Effective prompting combines clear communication principles with Al-specific techniques matched to how models generate from context.
- The six foundational techniques: give context, show examples, specify constraints, break complex tasks into steps, ask the Al to think first, and define the Al's role or tone.
- The "secret weapon" is asking the Al itself to help improve your prompt — or to interview you first.
- Successful prompting is iterative and often collaborative; treat misses as diagnostics, and check your Delegation when refinement stops converging.
- Reliable patterns combine a clear task overview, format specifications, explicit constraints, and relevant background information.

---

Previous: [Lesson 8: A Closer Look at Description](../08-a-closer-look-at-description/README.md) · [Module index](../../README.md) · Next: [Lesson 10: A Closer Look at Discernment](../10-a-closer-look-at-discernment/README.md)
