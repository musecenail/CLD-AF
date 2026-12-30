# Module 2: Al Fluency — Framework & Foundations

Al Fluency is the judgment layer of this curriculum. Module 1 taught the product; this module teaches how to work well with *any* Al system, including ones that do not exist yet. Its core is the 4D framework — Delegation, Description, Discernment, and Diligence — four competencies that together produce collaboration that is effective, efficient, ethical, and safe. Prompting tricks expire as models and interfaces change; the judgment in this module does not.

> **Source:** [Al Fluency: Framework and foundations on CLD Academy](https://academy.CLD.com/courses/al-fluency-framework-foundations) (14 lessons, about 4 hours), based on the Al Fluency Framework by Rick Dakan and Joseph Feller. These are original study notes written to mirror the course structure; they are not Anthropic's lesson text.

## Table of contents

- [Course map](#course-map)
- [1. Why fluency, not just prompting](#1-why-fluency-not-just-prompting)
- [2. Three ways of engaging with Al](#2-three-ways-of-engaging-with-al)
- [3. Generative Al fundamentals: the mental model](#3-generative-al-fundamentals-the-mental-model)
- [4. Capabilities and limitations](#4-capabilities-and-limitations)
- [5. Delegation: decide what to hand over](#5-delegation-decide-what-to-hand-over)
- [6. Description: communicate so the model can succeed](#6-description-communicate-so-the-model-can-succeed)
- [7. Effective prompting techniques](#7-effective-prompting-techniques)
- [8. Discernment: evaluate critically](#8-discernment-evaluate-critically)
- [9. The Description–Discernment loop](#9-the-descriptiondiscernment-loop)
- [10. Diligence: responsibility stays human](#10-diligence-responsibility-stays-human)
- [Worked example: briefing leadership](#worked-example-briefing-leadership)
- [Common mistakes](#common-mistakes)
- [Recap](#recap)

## Course map

| Section | Lesson | What it covers |
| --- | --- | --- |
| Foundations | Introduction to Al Fluency | Collaboration, not just technology; the 4Ds at a glance |
| | Why do we need Al Fluency? | What "fluent" means; Automation, Augmentation, Agency |
| | The 4D Framework | The four competencies and how they work together |
| How generative Al works | Generative Al fundamentals | Prediction, training stages, context window as working memory |
| | Capabilities & limitations | Where models are strong, where they fail, and why |
| Delegation | A closer look at Delegation | Problem awareness, platform awareness, task delegation |
| | Project planning and Delegation | Splitting a project between human, Al, and shared work |
| Description | A closer look at Description | Product, process, and performance description |
| | Effective prompting techniques | Clarity, context, examples, step-by-step work, iteration |
| Discernment | A closer look at Discernment | Judging output, reasoning, and behavior |
| | The Description–Discernment loop | Turning evaluation into sharper descriptions |
| Diligence | A closer look at Diligence | Transparency, verification, and owning the outcome |
| Close | Conclusion | The framework as a durable practice |
| | Additional activities | Further practice applying the 4Ds |

## 1. Why fluency, not just prompting

Fluency means engaging with Al in ways that are **effective** (you get the result you actually wanted), **efficient** (without wasted rounds of correction), **ethical** (respecting people, norms, and obligations), and **safe** (mistakes anticipated and contained). These four outcomes are distinct and sometimes in tension: work can be effective but wasteful, fast but sloppy, polished but unfair. Fluency is holding all four at once.

This is deliberately not a bag of prompt tricks. Clever phrasings stop working, get absorbed into products, or turn out to have been superstition. What transfers across every model and interface is judgment: what to hand over, how to ask, how to judge the answer, and how to stay responsible for the result. The course is also tool-agnostic — the examples use CLD, but the competencies apply to any language model.

The most useful idea in the framework is diagnostic. The 4Ds form a chain, and most failed Al collaborations trace to one weak link: the delegation was wrong, so no prompt could save it; the description was vague, so the model improvised; nobody exercised discernment, so a fluent error sailed through; diligence was skipped, so something unverified got published. When an Al task goes badly, do not stop at "the Al failed." Ask **which D failed** — that turns frustration into a fixable cause.

## 2. Three ways of engaging with Al

The course distinguishes three modes of collaboration, and the 4Ds apply differently in each:

| Mode | Shape of the work | Your role |
| --- | --- | --- |
| **Automation** | Al executes specific tasks from your instructions | Specify the task and check the output |
| **Augmentation** | You and Al think and create together as partners | Steer, contribute judgment, iterate |
| **Agency** | Al works independently on your behalf within boundaries you set | Configure knowledge, behavior, and guardrails |

Most people live in automation and augmentation today; agency is where agent systems (Modules 4 onward) operate. Notice what changes across the row: as autonomy rises, your leverage moves earlier — from wording a single prompt, to shaping context and process, to designing the boundaries inside which the system acts. Delegation and diligence matter more, not less, as the Al does more on its own.

## 3. Generative Al fundamentals: the mental model

Your judgment needs an accurate picture of the machine. A large language model **predicts plausible continuations** of text, based on patterns learned from enormous amounts of training data. It is not consulting a database of facts, and it does not check its beliefs against the world. It generates what plausibly comes next, given everything so far.

Three developments made modern systems possible: the transformer architecture, vast quantities of digital text, and enough compute to train on it. Training happens in two broad stages — pre-training, where the model learns language patterns by predicting what comes next, and fine-tuning, where it learns to follow instructions and be helpful.

Two consequences follow directly. First, the model **writes its answer as it goes**; there is no stored answer being retrieved, which is why the same question can yield different phrasing and why confident tone is not evidence. Second, the **context window is its working memory**: the model can only use what fits in the current context, plus whatever tools (search, connectors, files) bring in. Everything in later modules about context management is this fact, engineered.

## 4. Capabilities and limitations

The prediction mechanism explains both sides of the ledger.

**Strengths** cluster where language skill and plausibility are most of the job: drafting, summarizing, reformatting, brainstorming options, translating between formats and audiences, explaining at different levels, and transforming material you provide. Here the model is remarkably capable, and light checking suffices.

**Limitations** cluster where plausibility and truth come apart. The model can state false things fluently, because fluency is what it produces in both cases. Its training knowledge has a cutoff, so recent or niche facts are unreliable without lookup. It can reproduce biases present in its data. Its expressed confidence correlates poorly with its actual accuracy. And long or cluttered context degrades its grip on details.

The practical skill is **task matching with calibrated verification**. Brainstorming workshop names: low stakes, plausibility is plenty, no checking needed. A regulatory filing deadline: a specific, consequential fact — verify against the source before acting. Same model, same fluency, completely different checking burden. Fluency is knowing the difference *before* you act.

## 5. Delegation: decide what to hand over

Delegation happens before any prompt is written, and it is where the highest-leverage decisions live. It has three parts:

- **Problem awareness** — understanding what you are actually trying to achieve. A request for "a report on declining sales" might really be a pricing decision, a leadership reassurance exercise, or a hunt for the one broken thing; each goal implies a different report. Delegate the surface task without the goal and you can receive a polished answer to the wrong question, efficiently.
- **Platform awareness** — knowing what your chosen tool does well and badly, including which mode (automation, augmentation, agency) you are in and what context it can reach.
- **Task delegation** — the deliberate split: what stays human, what goes to the Al, and what is genuinely shared in dialogue.

Some work should stay human: final judgments, sensitive communications, anything where accountability or lived context is the point. Some delegates cleanly: first drafts, summaries, cleanup, generating options. The interesting middle is shared work, where each side contributes what the other lacks.

Project planning is where delegation becomes concrete. The split shapes your timeline, checkpoints, and review points, so plan the project *around* the split rather than discovering it mid-stream. Two symmetric failures to avoid: delegating a decision you have not thought through and blaming the output, and delegating nothing meaningful — using Al as a spellchecker — then concluding it does not help.

## 6. Description: communicate so the model can succeed

Description is how you communicate what you want, and the course separates it into three kinds that are worth keeping distinct:

| Kind | Defines | Example |
| --- | --- | --- |
| **Product** | The finished output: format, length, audience, quality bar | "Under 150 words, apologetic but confident, ends with the new date" |
| **Process** | The approach: steps, sources, order, reasoning to show | "Acknowledge, explain briefly without blame, commit, prevent repeat" |
| **Performance** | Behavior in the conversation: tone, directness, pushback | "Be direct, don't over-apologize, flag if the date sounds unrealistic" |

Most disappointing outputs trace to a missing layer. Describe only the product ("summarize this document") and the model improvises the process — chronologically, say, when you needed themes with disagreements preserved. The result looks like a summary; it just is not *your* summary. One sentence of process fixes it.

Compare two briefs for the same email. Weak: "Write an email about the delay." Strong: the three layers above, which took twenty extra seconds and removed nearly all the guesswork. Description is not verbosity; it is ambiguity removal aimed at the decisions the model would otherwise make for you.

## 7. Effective prompting techniques

The techniques are unglamorous because they are all the same principle — reduce the ambiguity the model would otherwise fill in:

- **Be clear and specific** about the outcome, constraints, and standards. Context about your situation beats clever wording every time.
- **Supply what the model cannot guess**: the audience, the decision at stake, the things it must not do.
- **Show examples** when a pattern is easier to demonstrate than describe; one good sample communicates style, structure, and detail level at once.
- **Work step by step** on complex tasks — outline first, react, then draft — so misunderstandings are cheap to fix.
- **Treat it as a conversation**: refine, correct, and redirect instead of discarding drafts and starting over.
- **Invite questions**: ask what is unclear or what you might be getting wrong before the work begins.

Every technical technique later in this curriculum — few-shot examples, XML structure, schemas, system prompts — is this same principle wearing engineering clothes.

## 8. Discernment: evaluate critically

Discernment applies to three objects, not one: the **output** (accurate, complete, fit for purpose?), the **reasoning** behind it (does the argument hold, or merely sound smooth?), and the **behavior** during production (did it follow your process, use your sources, flag uncertainty where it should?).

The central warning: fluent is not the same as correct. The model writes in the same confident voice when right and when wrong, so you check facts, logic, and fit — especially where errors are costly. Verify numbers against the source, confirm a cited passage says what the summary claims, and test whether the recommendation follows from the evidence actually presented.

Discernment has a prerequisite people miss: you must bring enough knowledge to spot a wrong answer, or at least a reliable way to check. If you cannot evaluate the output at all, you have not delegated the task — you have abdicated it. Fluency and domain expertise therefore grow together; the better you know a field, the more ambitiously you can delegate within it.

## 9. The Description–Discernment loop

Discernment is not only a gate at the end; its real power is the loop. What you learn judging one output becomes a sharper description for the next attempt. The summary was too chronological, so next time you specify thematic organization. The tone was too formal, so you add a performance note. The analysis missed cost, so cost enters the process description.

Repeated, this loop is where quality actually improves. People who skip discernment accept first drafts and plateau. People who practice it turn the model into a progressively better collaborator, because their descriptions keep absorbing what discernment taught them. The same loop, industrialized, becomes prompt evaluation in Module 3: test sets and grading are discernment at scale.

## 10. Diligence: responsibility stays human

Diligence is the responsibility layer: choosing tools and uses thoughtfully before you start, being transparent about where Al was involved, protecting data that should not enter a tool, considering the people affected, and verifying work before it is published, sent, or acted on.

The principle is non-negotiable: **the human signs the work, so the human owns the outcome, including its errors.** Accountability cannot be outsourced to a model. If your name is on the report, its mistakes are yours however they were generated. A practical test before sharing anything Al-assisted: could you explain how it was produced, and are you prepared to stand behind every claim in it? Diligence is the D that keeps the other three honest.

## Worked example: briefing leadership

You must brief leadership on a competitor's new product. **Delegation:** you keep the strategic judgment, delegate gathering and first synthesis, share the framing of implications. **Description:** product — one page with a comparison table; process — use these sources, separate facts from speculation, flag anything unverified; performance — be blunt about weaknesses in our position. **Discernment:** you check pricing claims against the source, notice the analysis ignores distribution, and feed that back into the next draft. **Diligence:** you confirm the sources are ones you may use, note where Al assisted, and verify before the brief goes out. Four Ds, one loop, a result you can defend.

## Common mistakes

- **Collecting prompt tricks instead of judgment.** Techniques expire; the 4Ds transfer to every tool.
- **Delegating the surface task without the goal.** A polished answer to the wrong question is still wrong.
- **Describing only the product.** Missing process and performance layers are where improvisation creeps in.
- **Reading confidence as correctness.** Fluency is constant; accuracy is not. Verify in proportion to stakes.
- **Accepting first drafts.** Without discernment there is no loop, and quality plateaus immediately.
- **Abdicating instead of delegating.** If you cannot evaluate the output, narrow the task until you can.
- **Skipping diligence under time pressure.** Unverified, undisclosed, or inappropriately sourced work is where harm happens.

## Recap

Al fluency is effective, efficient, ethical, and safe collaboration, built from four competencies. The model predicts plausible language within a limited context window, which explains its strengths and its failure modes, so match tasks to strengths and calibrate verification to stakes. Delegate deliberately among human, Al, and shared work. Describe completely — product, process, performance. Discern critically, and feed what you learn back into sharper descriptions. Stay diligent, because responsibility remains human. And when something goes wrong, ask which D failed.

## Lessons

Full per-lesson notes, in course order:

| # | Lesson | Focus |
| --- | --- | --- |
| 1 | [Introduction to Al Fluency](lessons/01-introduction-to-al-fluency/README.md) | Collaboration over technology; the 4Ds at a glance; setting up practice |
| 2 | [Why do we need Al Fluency?](lessons/02-why-do-we-need-al-fluency/README.md) | Effective, efficient, ethical, safe; Automation, Augmentation, Agency |
| 3 | [The 4D Framework](lessons/03-the-4d-framework/README.md) | Delegation, Description, Discernment, Diligence as one loop |
| 4 | [Generative Al Fundamentals](lessons/04-generative-al-fundamentals/README.md) | Transformers, data, compute; pre-training and fine-tuning; context window |
| 5 | [Capabilities & Limitations](lessons/05-capabilities-limitations/README.md) | Versatility and tool use versus cutoff, hallucination, and reasoning limits |
| 6 | [A Closer Look at Delegation](lessons/06-a-closer-look-at-delegation/README.md) | Problem Awareness, Platform Awareness, Task Delegation |
| 7 | [Project Planning and Delegation](lessons/07-project-planning-and-delegation/README.md) | Choosing a project, defining vision, breaking down and assigning tasks |
| 8 | [A Closer Look at Description](lessons/08-a-closer-look-at-description/README.md) | Product, Process, and Performance description |
| 9 | [Effective Prompting Techniques](lessons/09-effective-prompting-techniques/README.md) | Six foundational techniques and iterative refinement |
| 10 | [A Closer Look at Discernment](lessons/10-a-closer-look-at-discernment/README.md) | Product, Process, and Performance discernment; expertise as the instrument |
| 11 | [The Description–Discernment Loop](lessons/11-the-description-discernment-loop/README.md) | Executing the project: describe, discern, refine, integrate |
| 12 | [A Closer Look at Diligence](lessons/12-a-closer-look-at-diligence/README.md) | Creation, Transparency, and Deployment diligence; the diligence statement |
| 13 | [Conclusion](lessons/13-conclusion/README.md) | The framework whole; fluency as ongoing practice |
| 14 | [Certificate of Completion](lessons/14-certificate-of-completion/README.md) | Final quiz, completion badge, and framework self-check |
| 15 | [Additional Activities](lessons/15-additional-activities/README.md) | Fluency plan, prompt library, and game-night practice |

**Next module:** [Module 3: Building with the CLD API](../03-building-with-CLD-api/README.md), where description becomes prompts and schemas, and discernment becomes evaluation.
