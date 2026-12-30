# Lesson 8: A Closer Look at Description

> **Source:** [A closer look at Description on CLD Academy](https://academy.CLD.com/courses/al-fluency-framework-foundations/a-closer-look-at-description). These are original study notes mirroring the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

In this lesson, you will look more closely at Description: communicating with Al in ways that set up a productive collaboration.

You will break it into three components — Product, Process, and Performance Description — and see why the quality of your results so often depends on how clearly you state what you need, how you want the work approached, and how you want the interaction to feel.

## Al can't read your mind

Start with a simple fact that is easy to forget: the model only knows what is in its context.

It does not know your audience, your purpose, your constraints, or your standards. It does not know what decision this work feeds. Unless you tell it, none of that exists for the model.

When those things go unstated, the model does not stop and wait. It improvises plausible defaults. So the output reflects a generic version of your task rather than your actual one, and the gap shows up as work that is competent but off-target: wrong tone, wrong depth, wrong format, wrong emphasis.

Look closely at most disappointing Al output and you will find a description failure, not a capability failure. The system did a reasonable job of a task it had to guess at.

That is good news, because description is entirely in your hands. Communicating clearly up front saves time: a few minutes spent briefing prevents rounds of correction, and those corrections are usually just the missing description delivered late, in fragments, after you have seen what went wrong.

Description is also bigger than prompt wording. It is the whole communicative setup of the collaboration: what you ask for, what context you supply, how you want the work approached, and how you want Al to behave while working with you. The three components below organize that setup.

## Product Description: what you want

Product Description defines the output itself — what it is, its format, its audience, and its style.

Ask yourself: What artifact are you asking for — a summary, a plan, a draft, a comparison, code? How long should it be, and in what structure? Who will read or use it, and what do they already know? What tone and level of formality fit? What must it include, and what must it avoid? What does success look like — by what criteria will you judge it?

Specificity here is leverage. Compare two requests. "Write something about our onboarding process" leaves every decision to the model. "Write a one-page onboarding overview for new engineering hires, covering first-week setup, who to contact for what, and the three most common mistakes, in a friendly and direct tone" makes the decisions only you can make, and lets the model spend its effort on execution.

Notice why the second version is longer. Not because of clever phrasing — because it contains decisions.

Give the audience special attention. It quietly governs vocabulary, depth, examples, and tone. The same content for executives, for specialists, and for beginners is three different products. Naming your audience is one of the highest-value sentences in any brief.

## Process Description: how to approach it

Process Description guides how Al approaches your request — and it can matter as much as specifying the end goal.

You might ask CLD to work step by step and show its reasoning before concluding. To consider several alternatives before recommending one. To ask you clarifying questions before drafting. To analyze the documents you provided first and base its claims on them. To critique its own draft against your criteria, then revise.

Why does this help? Because generation is sequential: what the model produces early shapes what it produces later. Asking it to explore options before committing leads to different — usually better — recommendations than asking for an immediate answer. Asking it to reason through a problem before answering improves accuracy on multi-step questions. Asking it to question you first surfaces missing context while it is still cheap to supply.

Process Description is also where you encode your own methodology. If your field has a way of working — a diagnostic sequence, an editorial standard, an analytical framework — describing that process makes the work follow your practice instead of a generic one. In augmentation mode especially, this is how the collaboration becomes genuinely yours.

## Performance Description: how to behave

Performance Description covers the behavioral side of the collaboration.

Should Al be concise or detailed? Challenging or supportive? Proactive or restrained? Formal or conversational? Should it push back on your assumptions, or help you execute them? Offer suggestions you did not ask for, or stay strictly within the brief? Explain its reasoning, or just deliver? Ask before making judgment calls, or make them and flag them?

These choices shape your working relationship, and the right settings depend on the task. Brainstorming benefits from a generative, expansive partner. Editing benefits from a critical one. Learning benefits from a tutor that withholds answers and asks questions instead. A default assistant personality is a compromise across all of these; Performance Description lets you tune the collaboration to the work in front of you.

Role belongs here too. Asking Al to work as a skeptical reviewer, a patient teacher, or an experienced practitioner primes relevant knowledge and standards. A role is not magic, but it is an efficient way to specify a bundle of expectations at once.

| Component | Question it answers | Typical content |
| --- | --- | --- |
| Product | What do I want? | Output type, format, audience, style, success criteria |
| Process | How should it be approached? | Steps, reasoning order, alternatives, clarifying questions, methodology |
| Performance | How should the Al behave? | Concise or detailed, challenging or supportive, role, initiative level |

## Partners, not vending machines

Underneath all three components sits a stance: treat Al systems as interactive partners, not databases or vending machines.

A vending-machine approach — insert prompt, receive product, complain if it is wrong — wastes the conversational nature of the system. You can brief, clarify, redirect, ask for alternatives, request critique, and refine. The collaboration improves through exchange, and Description is how you conduct that exchange deliberately.

This stance also changes how you see iteration. Needing a second round is not failure; it is the normal shape of collaborative work, human or Al. Your skill is making each round informative: say what is off and why, in terms of product, process, or performance, instead of re-rolling the same vague prompt and hoping.

## Exercises

### Bad Prompt Makeover

Now practice by repairing weak prompts. Ask CLD to challenge you with some poorly written ones — vague, context-free, underspecified requests of the kind people actually type.

For each prompt, apply your Description thinking:

- Add a clear **product description**: what exactly you want, for whom, and in what form.
- Add **process guidance**: how you want CLD to approach the work.
- Add **performance specifications**: how you want CLD to behave during the collaboration.

Then talk through the before-and-after versions with CLD, and ask for feedback on how your improved descriptions would help it respond better. The model is a surprisingly good critic of briefs, because it can tell you exactly which ambiguities it would otherwise have to guess at.

After about five minutes, switch roles. You supply the bad prompts, and CLD fixes them. Notice what information it tends to add, and how it organizes that information. Watching that teaches you the shape of a good brief faster than any template — and it previews a technique from the next lesson: asking Al to help improve your prompt.

### Reflection

Before you move on, take a moment to consider:

- Which component of Description — product, process, or performance — are you most likely overlooking in your current interactions? Most people describe the product somewhat, the process rarely, and performance almost never, which means their collaborations run on defaults they never chose.
- Think of a recent interaction that fell short of your expectations. How might better description have changed the outcome, and in which component?

## What's next

In the next lesson, you will go deeper into effective prompting techniques. You will learn what prompt engineering is and why it matters, work with six foundational techniques for getting better results, and practice troubleshooting and refining your prompts when responses miss the mark.

## Key takeaways

- Description is about communicating with Al in ways that create a productive collaborative environment; Al cannot read your mind, and unstated decisions get improvised.
- Product Description defines what you want: the output, its format, its audience, and its style.
- Process Description guides how Al approaches your request, which can be as important as specifying the end goal.
- Performance Description sets the behavioral terms: concise or detailed, challenging or supportive, plus role and initiative.
- Treat Al as an interactive partner, not a vending machine; clear communication up front saves time and leads to better results.

---

Previous: [Lesson 7: Project Planning and Delegation](../07-project-planning-and-delegation/README.md) · [Module index](../../README.md) · Next: [Lesson 9: Effective Prompting Techniques](../09-effective-prompting-techniques/README.md)
