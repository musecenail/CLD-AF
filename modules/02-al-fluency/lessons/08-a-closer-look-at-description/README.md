# Lesson 8: A Closer Look at Description

> **Source:** [A closer look at Description on CLD Academy](https://academy.CLD.com/courses/al-fluency-framework-foundations/a-closer-look-at-description). These are original study notes mirroring the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

Description is the competency of communicating with Al in ways that create a productive collaborative environment. This lesson breaks it into three components — Product, Process, and Performance description — and makes the case that result quality often comes down to how clearly you articulate your needs, your preferred approach, and your desired interaction style.

## Al cannot read your mind

The starting fact is simple and constantly forgotten: the model knows only what is in its context. It does not know your audience, your purpose, your constraints, your standards, or the decision this work feeds — unless you tell it. When those things go unstated, the model does not stop; it improvises plausible defaults. The output then reflects a generic version of your task rather than your actual one, and the gap shows up as work that is competent but off-target: wrong tone, wrong depth, wrong format, wrong emphasis.

Most disappointing Al output is, on inspection, a description failure rather than a capability failure. The system did a reasonable job of a task it had to guess at. That is good news, because description is entirely within your control, and clear communication up front reliably saves time: minutes spent briefing prevent rounds of correction, and the corrections themselves are usually just the missing description delivered late, in fragments, after seeing what went wrong.

Description is also more than prompt wording. It is the whole communicative setup of the collaboration: what you ask for, what context you supply, how you want the work approached, and how you want the Al to behave while working with you. The three components below organize that setup.

## Product Description: what you want

Product Description defines the output: what it is, its format, its audience, and its style. It answers questions like: What artifact am I asking for — a summary, a plan, a draft, a comparison, code? How long and in what structure? Who will read or use it, and what do they already know? What tone and level of formality fit? What must it include, and what must it avoid? What does success look like — by what criteria will I judge it?

Specificity here is leverage. "Write something about our onboarding process" leaves every decision to the model. "Write a one-page onboarding overview for new engineering hires, covering first-week setup, who to contact for what, and the three most common mistakes, in a friendly and direct tone" makes the decisions that only you can make and lets the model spend its effort on execution. Notice that the second version is not longer because of clever phrasing; it is longer because it contains decisions.

Audience deserves special emphasis, because it silently governs vocabulary, depth, examples, and tone. The same content for executives, specialists, and beginners is three different products. Naming the audience is one of the highest-value sentences in any brief.

## Process Description: how to approach it

Process Description guides how the Al approaches the request, and it can matter as much as specifying the end goal. Examples: work step by step and show reasoning before concluding; consider several alternatives before recommending one; ask clarifying questions before drafting; analyze the provided documents first and base claims on them; critique your own draft against these criteria and revise.

Why does process guidance help? Because generation is sequential: what the model produces early conditions what it produces later. Asking it to explore options before committing produces different — usually better — recommendations than asking for an immediate answer. Asking it to reason through a problem before answering improves accuracy on multi-step questions. Asking it to ask you questions first surfaces missing context while it is still cheap to supply.

Process description is also where you encode your methodology. If your field has a way of working — a diagnostic sequence, an editorial standard, an analytical framework — describing that process makes the Al's work follow your practice rather than a generic one. In augmentation mode especially, process description is how the collaboration becomes genuinely yours.

## Performance Description: how to behave

Performance Description defines the behavioral aspects of the collaboration: whether the Al should be concise or detailed, challenging or supportive, proactive or restrained, formal or conversational. Should it push back on your assumptions or help you execute them? Offer unsolicited suggestions or stay strictly within the brief? Explain its reasoning or just deliver? Ask before making judgment calls, or make them and flag them?

These choices shape the working relationship, and the right settings depend on the task and your intent. Brainstorming benefits from a generative, expansive partner. Editing benefits from a critical one. Learning benefits from a tutor that withholds answers and asks questions. A default assistant personality is a compromise across all of these; performance description lets you tune the collaboration to the work at hand.

Performance description also covers role: asking the Al to work as a skeptical reviewer, a patient teacher, or an experienced practitioner in a field primes relevant knowledge and standards. Role is not magic, but it is an efficient way to specify a bundle of expectations at once.

| Component | Question it answers | Typical content |
| --- | --- | --- |
| Product | What do I want? | Output type, format, audience, style, success criteria |
| Process | How should it be approached? | Steps, reasoning order, alternatives, clarifying questions, methodology |
| Performance | How should the Al behave? | Concise or detailed, challenging or supportive, role, initiative level |

## Partners, not vending machines

Underlying all three components is a stance: Al systems are interactive partners, not databases or vending machines. A vending machine model of interaction — insert prompt, receive product, complain if wrong — wastes the conversational nature of the system. You can brief, clarify, redirect, ask for alternatives, request critique, and refine. The collaboration improves through exchange, and description is how you conduct that exchange deliberately.

This stance also reframes iteration. Needing a second round is not failure; it is the normal shape of collaborative work, human or Al. The fluency skill is making each round informative: saying what is off and why, in terms of product, process, or performance, rather than re-rolling the same vague prompt and hoping.

## Exercise: Bad Prompt Makeover

Practice description by repairing weak prompts. Ask CLD to challenge you with some poorly written prompts — vague, context-free, underspecified requests of the kind people actually type. For each one, apply Description thinking to improve it:

- Add a clear **product description**: what exactly is wanted, for whom, in what form.
- Add **process guidance**: how CLD should approach the work.
- Add **performance specifications**: how it should behave during the collaboration.

Then discuss the before-and-after versions with CLD and ask for feedback on how your improved descriptions would help it respond better. The model is a surprisingly good critic of briefs, because it can tell you exactly which ambiguities it would otherwise have to guess at.

After about five minutes, switch roles: you provide bad prompts and CLD fixes them. Notice what information it tends to add and how it organizes that information. That observation teaches the shape of a good brief faster than any template — and it previews a technique from the next lesson, asking the Al to help improve your prompt.

## Reflection

Which component of Description — product, process, or performance — do you most likely overlook in your current interactions? Most people describe the product somewhat, the process rarely, and performance almost never, which means their collaborations run on defaults they never chose. Then recall a recent interaction that fell short of expectations and re-diagnose it: how might better description, in which component, have changed the outcome?

## Key takeaways

- Description creates the collaborative environment; the Al cannot read your mind, and unstated decisions get improvised.
- Product Description defines the output: type, format, audience, style, and success criteria.
- Process Description guides the approach and can matter as much as the end goal.
- Performance Description sets behavior: concise or detailed, challenging or supportive, role and initiative.
- Treat Al as an interactive partner, not a vending machine; clear communication up front saves time and improves results.

---

Previous: [Lesson 7: Project Planning and Delegation](../07-project-planning-and-delegation/README.md) · [Module index](../../README.md) · Next: [Lesson 9: Effective Prompting Techniques](../09-effective-prompting-techniques/README.md)
