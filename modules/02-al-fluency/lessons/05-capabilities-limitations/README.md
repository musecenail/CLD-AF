# Lesson 5: Capabilities & Limitations

> **Source:** [Capabilities & limitations on CLD Academy](https://academy.CLD.com/courses/al-fluency-framework-foundations/capabilities-limitations). These are original study notes mirroring the lesson's structure and coverage; they are not Anthropic's lesson text.

## Objectives

Building on the fundamentals lesson, this one maps what current generative Al systems do well and where they fall short, so that later Delegation decisions rest on an accurate picture rather than hype or skepticism. It closes with the principle that the strongest applications combine human and Al strengths deliberately.

## A quick recap of the foundations

Generative Al creates new content — text, images, code — rather than only analyzing existing data. Modern large language models became possible through three developments: algorithmic and architectural breakthroughs, especially the transformer; vast amounts of digital training data; and dramatic increases in computational power. Learning happens in two stages: pre-training, where the model absorbs patterns across billions of examples by predicting what comes next, and fine-tuning, where it learns to follow instructions and respond helpfully.

Hold onto that picture, because every capability and limitation in this lesson is a consequence of it. A system trained to predict plausible continuations, then shaped to be helpful, will be versatile, conversational, and generative — and will also have a knowledge cutoff, a tendency to confabulate, a finite working memory, and uneven reasoning. Capabilities and limitations are not separate lists; they are two views of the same mechanism.

## Current capabilities

**Versatility across tasks.** A single model can draft, summarize, translate, brainstorm, explain, critique, write and debug code, analyze documents, role-play a reviewer, and restructure data — without being rebuilt for each task. This generality is historically unusual: earlier software did one thing per program. For collaboration, versatility means the delegation question is rarely "can it attempt this?" and usually "how well, with what briefing, and with what checking?"

**Conversational awareness.** Models track context across a conversation: your goals, earlier decisions, corrections, and preferences stated along the way. That makes iterative work possible — you can steer, refine, and build on previous output instead of restarting each time. It also means the quality of the shared context you build together is a real asset in a session, worth managing rather than squandering.

**Language and knowledge breadth.** Because training data spans many domains and languages, models bring broad background knowledge and strong language skills to almost any topic. They are particularly good at transformation tasks — rephrasing, restructuring, changing tone or format, extracting structure from messy text — and at producing first drafts that give a human something concrete to react to.

**Connection to external tools.** Modern systems can reach beyond their training: searching the web, reading files, querying databases, running code, calling APIs. Tool use changes the capability picture fundamentally, because information no longer has to live inside the model; it can be fetched, computed, or verified at the moment of use. Many limitations below shrink when tools are available — and new responsibilities appear around what the system is allowed to access and do.

**Speed and scale.** Generation is fast and tireless. Producing ten variants, summarizing fifty documents, or exploring a design space broadly costs little. Fluency includes using that abundance deliberately: generating options is cheap, so human effort should shift toward choosing and refining rather than producing from a blank page.

## Current limitations

**Knowledge cutoff.** Training data ends at a point in time. Without tools, the model does not know events after its cutoff, and may not know that it does not know. Anything time-sensitive — current prices, recent research, today's news, the latest version of a policy — needs supplied context or a search tool, and dates in output deserve scrutiny.

**Hallucination.** Because the model composes plausible text, it can state false things fluently: invented citations, wrong numbers, misattributed quotes, confident explanations of things that do not exist. This is not lying in the human sense; it is prediction outrunning knowledge. The practical response is discernment proportional to stakes — verify claims that matter, especially precise, obscure, or load-bearing ones, and prefer workflows where the model works from material you provide and can cite back to it.

**Context window constraints.** Working memory is finite. Very long documents, long conversations, or many files may exceed it, and even within it, material in the middle can receive less attention than material at the edges. Practical consequences: chunk large inputs, restate key constraints in long sessions, and put the most important instructions where they will not be crowded out.

**Complex reasoning limits.** Models reason impressively in many cases and stumble in others: multi-step logic, precise arithmetic without tools, planning under many constraints, and problems where a plausible-sounding path diverges from a correct one. Reasoning improves when the model works step by step, uses tools for computation, or checks its own work — but for high-stakes reasoning, human verification remains essential, and some problems should simply stay human-led.

**Bias and uneven representation.** Training data reflects the world that produced it, including its biases and gaps. Output can skew toward dominant perspectives, stereotypes, or the style of well-represented sources. Diligence includes noticing whose voice is missing and whether the output treats people fairly.

**No persistent memory or understanding of your situation by default.** The model knows what is in context and what it was trained on. It does not know your organization's unwritten rules, your actual goals beyond what you state, or what happened in yesterday's separate conversation unless the product provides memory features. Assuming shared context is one of the most common collaboration errors.

## Combining strengths

The lesson's central conclusion is that the most effective applications combine human and Al strengths on purpose. The Al brings speed, scale, breadth, drafting power, and tireless transformation. Humans bring critical thinking, judgment about what matters, creativity rooted in intent and experience, contextual knowledge, and ethical oversight. Neither list is a consolation prize; the combination is genuinely stronger than either alone, which is why the framework focuses on collaboration design rather than replacement or avoidance.

A useful way to apply this: for any task, ask which parts benefit from generation and scale, and which parts depend on judgment, accountability, taste, or knowledge only you have. Delegate the first kind generously, keep or closely supervise the second, and build checking into the seam between them. That is Delegation in embryo; the next lesson formalizes it.

## Reflection

Two questions are worth sitting with before moving on. First, how does understanding the technical foundations — training data, pre-training and fine-tuning, generation as composition — change how you think about working with these systems? Many people find their trust becomes better calibrated: more confidence where the mechanism is strong, more checking where it is not. Second, what ethical considerations come to mind given how these systems work and where they fall short? Candidates include disclosure of Al involvement, responsibility for errors, bias in output, data privacy, and the environmental and labor questions around training. The Diligence lesson returns to these; noticing them now, while the mechanism is fresh, makes that lesson concrete.

## Key takeaways

- Capabilities and limitations both follow from how the systems are built: prediction-trained, fine-tuned, context-bound composers.
- Strengths include versatility, conversational awareness, broad knowledge, tool connection, and speed at scale.
- Limitations include knowledge cutoffs, hallucination, finite context, uneven complex reasoning, and bias from training data.
- The strongest applications deliberately combine Al generation and scale with human critical thinking, judgment, creativity, and ethical oversight.

---

Previous: [Lesson 4: Generative Al Fundamentals](../04-generative-al-fundamentals/README.md) · [Module index](../../README.md) · Next: [Lesson 6: A Closer Look at Delegation](../06-a-closer-look-at-delegation/README.md)
