# Lesson 5: Capabilities & Limitations

> **Source:** [Capabilities & limitations on CLD Academy](https://academy.CLD.com/courses/al-fluency-framework-foundations/capabilities-limitations). These are original study notes mirroring the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

Building on the fundamentals lesson, this one maps what current generative Al systems do well and where they fall short, so that later Delegation decisions rest on an accurate picture rather than hype or skepticism. It closes with the principle that the strongest applications combine human and Al strengths deliberately.

## First, a quick recap

Let us reconnect with the foundations before we build on them.

Generative Al creates new content — text, images, code — rather than only analyzing data that already exists. Modern large language models became possible through three developments: algorithmic and architectural breakthroughs, especially the transformer; vast amounts of digital training data; and dramatic increases in computational power. And learning happens in two stages. In pre-training, the model absorbs patterns across billions of examples by predicting what comes next. In fine-tuning, it learns to follow instructions and respond helpfully.

Hold onto that picture, because everything in this lesson is a consequence of it. A system trained to predict plausible continuations, then shaped to be helpful, will be versatile, conversational, and generative. It will also have a knowledge cutoff, a tendency to confabulate, a finite working memory, and uneven reasoning. Capabilities and limitations are not two separate lists. They are two views of the same mechanism — and seeing them that way is what lets you delegate on the basis of an accurate picture rather than hype or skepticism.

## What these systems do well

**Versatility across tasks.** A single model can draft, summarize, translate, brainstorm, explain, critique, write and debug code, analyze documents, role-play a reviewer, and restructure data — without being rebuilt for each task. That generality is historically unusual; earlier software did one thing per program. For you, it means the delegation question is rarely "can it attempt this?" and usually "how well, with what briefing, and with what checking?"

**Conversational awareness.** Models track context across a conversation: your goals, your earlier decisions, your corrections, the preferences you have stated along the way. That is what makes iterative work possible. You can steer, refine, and build on previous output instead of starting over each time. It also means the shared context you build together is a real asset in a session — worth managing rather than squandering.

**Breadth of language and knowledge.** Because training data spans many domains and languages, models bring broad background knowledge and strong language skills to almost any topic you raise. They are especially good at transformation: rephrasing, restructuring, changing tone or format, pulling structure out of messy text. And they are good at first drafts — giving you something concrete to react to instead of a blank page.

**Connection to external tools.** Modern systems can reach beyond their training. They can search the web, read your files, query databases, run code, and call APIs. Tool use changes the capability picture fundamentally, because information no longer has to live inside the model; it can be fetched, computed, or verified at the moment of use. Many of the limitations below shrink when tools are available. New responsibilities appear, too, around what the system is allowed to access and do.

**Speed and scale.** Generation is fast and tireless. Producing ten variants, summarizing fifty documents, or exploring a design space broadly costs you very little. Part of your fluency is using that abundance deliberately: when generating options is cheap, your effort should shift toward choosing and refining.

## Where they fall short

Now the other side of the mechanism. Keep these limitations in view whenever you decide what to hand over.

**Knowledge cutoff.** Training data ends at a point in time. Without tools, the model does not know about events after its cutoff — and it may not know that it does not know. Anything time-sensitive needs supplied context or a search tool: current prices, recent research, today's news, the latest version of a policy. Treat dates in output with scrutiny.

**Hallucination.** Because the model composes plausible text, it can state false things fluently: invented citations, wrong numbers, misattributed quotes, confident explanations of things that do not exist. This is not lying in the human sense; it is prediction outrunning knowledge. Your response is discernment in proportion to the stakes. Verify the claims that matter, especially precise, obscure, or load-bearing ones, and prefer workflows where the model works from material you provide and can point back to it.

**Context window constraints.** Working memory is finite. Very long documents, long conversations, or many files may exceed it, and even within it, material in the middle can receive less attention than material at the edges. So chunk large inputs, restate your key constraints in long sessions, and put your most important instructions where they will not be crowded out.

**Challenges with complex reasoning.** Models reason impressively in many cases and stumble in others: multi-step logic, precise arithmetic without tools, planning under many constraints, problems where a plausible-sounding path quietly diverges from a correct one. Reasoning improves when the model works step by step, uses tools for computation, or checks its own work. But for high-stakes reasoning, your verification remains essential — and some problems should simply stay human-led.

**Bias and uneven representation.** Training data reflects the world that produced it, including its biases and gaps. Output can skew toward dominant perspectives, stereotypes, or the style of well-represented sources. Your diligence includes noticing whose voice is missing and whether the output treats people fairly.

**No built-in knowledge of your situation.** By default, the model knows what is in context and what it was trained on. It does not know your organization's unwritten rules, your actual goals beyond what you state, or what happened in yesterday's separate conversation, unless the product provides memory features. Assuming shared context that is not there is one of the most common collaboration errors you can make.

## The strongest applications combine your strengths with Al's

Here is the conclusion to carry forward: the most effective applications combine human and Al strengths on purpose.

The Al brings speed, scale, breadth, drafting power, and tireless transformation. You bring critical thinking, judgment about what matters, creativity rooted in intent and experience, knowledge of your context, and ethical oversight. Neither list is a consolation prize. The combination is genuinely stronger than either side alone, which is why this framework focuses on designing the collaboration rather than on replacement or avoidance.

Here is a practical way to apply it. For any task, ask yourself which parts benefit from generation and scale, and which parts depend on judgment, accountability, taste, or knowledge only you have. Delegate the first kind generously. Keep the second kind, or supervise it closely. And build your checking into the seam between them. That is Delegation in embryo — the next lesson formalizes it.

## Reflection

Before you move on, take a moment to consider two questions.

First, how does understanding the technical foundations — training data, pre-training and fine-tuning, generation as composition — change how you think about working with these systems? Many people find their trust becomes better calibrated: more confidence where the mechanism is strong, more checking where it is not.

Second, what ethical considerations come to mind, given how these systems work and where they fall short? Candidates include disclosing Al involvement, taking responsibility for errors, bias in output, data privacy, and the environmental and labor questions around training. The Diligence lesson returns to these. Noticing them now, while the mechanism is fresh, will make that lesson concrete.

## What's next

Next, you will take a closer look at the first of the 4D competencies: Delegation. You will learn to make strategic decisions about dividing work between yourself and Al, based on a clear understanding of both your goals and Al's capabilities. That foundation will help you decide, thoughtfully, when and how to bring Al into your creative and problem-solving processes.

## Key takeaways

- Capabilities and limitations both follow from how the systems are built: prediction-trained, fine-tuned, context-bound composers.
- Strengths include versatility, conversational awareness, broad knowledge, tool connection, and speed at scale.
- Limitations include knowledge cutoffs, hallucination, finite context, uneven complex reasoning, and bias from training data.
- The strongest applications deliberately combine Al generation and scale with human critical thinking, judgment, creativity, and ethical oversight.

---

Previous: [Lesson 4: Generative Al Fundamentals](../04-generative-al-fundamentals/README.md) · [Module index](../../README.md) · Next: [Lesson 6: A Closer Look at Delegation](../06-a-closer-look-at-delegation/README.md)
