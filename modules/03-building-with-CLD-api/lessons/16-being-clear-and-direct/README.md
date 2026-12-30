# Being Clear and Direct

> **Source:** [Being clear and direct on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/being-clear-and-direct) — Building with the CLD API, Section 3.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Understand why the opening line of a prompt carries disproportionate weight.
- Distinguish clarity (saying plainly what you mean) from directness (issuing an instruction rather than hinting or asking).
- Rewrite vague, conversational openings into task statements led by an action verb.
- Apply the technique to the running meal-plan prompt and see its measured effect on the evaluation score.

## The first line sets the task

When CLD reads a prompt, the opening line frames everything that follows. It tells the model what kind of job this is, what artefact it is producing, and roughly what shape the reply should take. Details later in the prompt refine that frame, but they rarely replace it. If the first line is muddled, the model spends the rest of the prompt working under a muddled assignment, and no amount of later detail fully compensates.

This makes the opening line the highest-leverage sentence you write, and the first technique in the prompt-engineering loop is devoted to it. The technique has two halves that are easy to blur together: be **clear**, and be **direct**. They fix different failure modes, so it is worth separating them.

## Clarity: say the thing plainly

Clarity is about the words themselves. A clear opening uses simple language, names the task exactly, and leaves no ambiguity about what is being requested. It leads with a straightforward statement of the job rather than circling toward it.

Consider the difference between these two openings for the same underlying need:

- Weak: a rambling description of "those shiny panels people put on roofs that somehow make electricity from sunlight, whatever they are called," followed by a hope that the model will explain them.
- Strong: "Write three paragraphs explaining how rooftop solar panels generate electricity."

The weak version forces CLD to first decode what you are even talking about, then guess what you want done with the topic — a definition? a buying guide? a physics explanation? — and guess at length and format. Every guess is a chance to diverge from your intent, and across many inputs those guesses will diverge in different directions, which is exactly the unreliability evaluation scores punish. The strong version removes the decoding step and most of the guessing: the artefact (three paragraphs), the subject (rooftop solar panels), and the angle (how they generate electricity) are all settled in one line.

A useful test for clarity: could a competent colleague, reading only your first line, start working without asking a follow-up question? If they would need to ask "wait, what exactly do you want?", the line is not clear yet. Note that clarity is not the same as brevity. A clear line may need several clauses to pin down the artefact and its constraints. What it must not contain is hedging, throat-clearing, or references the model has to resolve before it can begin.

## Directness: instruct, do not hint

Directness is about the grammatical mood of the request. A direct opening issues an instruction, typically starting with an action verb: *write*, *create*, *generate*, *identify*, *summarise*, *classify*, *extract*. An indirect opening asks a question, narrates your thought process, or expresses a wish, leaving CLD to infer that an instruction is buried inside.

Compare:

- Indirect: "I have been reading about renewable energy lately and geothermal power sounds fascinating. Which countries actually use it?"
- Direct: "Identify three countries that generate electricity from geothermal energy. For each, include its current generation capacity."

The indirect version is perfectly natural human conversation, and CLD will usually answer it sensibly. But "sensibly" hides variance: one reply might name countries in passing inside a general essay, another might focus on the technology, a third might ask what you meant. The direct version specifies the deliverable (three countries), the selection criterion (geothermal generation), and a required data point per item (capacity). The model still does the substantive work, but the shape of the work is no longer up for interpretation.

Questions are the most common form of indirection. "What should this person eat?" is a question; it invites anything from a single dish suggestion to a lecture on nutrition. Instructions constrain the space of acceptable replies far more tightly than questions do, because an instruction names an action and an object. When you catch yourself writing a prompt that opens with "what", "how", or "can you", try converting it: what artefact, produced by what verb, would satisfy you? Then say that.

## Putting it into practice on the meal plan

The running example from the previous lesson began with a baseline prompt whose entire instruction was, in effect, asking what the athlete should eat, followed by the four input values. Applying clarity and directness changes only that opening line. It becomes an instruction of the form:

```text
Generate a one-day meal plan for an athlete that respects their dietary restrictions.
```

Read what that single line now settles. The verb is *generate*: produce something, do not discuss. The artefact is a *meal plan*, not advice in the abstract. The scope is *one day*, so a weekly programme or a single snack are both out of bounds. The audience is *an athlete*, which primes quantities and composition appropriate to training rather than to a sedentary reader. And the hard constraint, *respects their dietary restrictions*, is announced up front, before the model has seen the details, so the restriction data that follows is read as a binding rule rather than background colour.

Nothing else in the prompt changed — same inputs, same dataset, same grading criteria. That isolation is deliberate: it is the one-change-at-a-time discipline from the improvement loop, and it is what lets the next section's number mean something.

## The measured effect

Re-running the evaluation after this single-line rewrite moved the meal-plan prompt's score from about 2.32 to about 3.92 out of 10. In absolute terms that is still a weak prompt — it has not yet been told to include calories, macronutrients, portions, or timings, so the grader still finds required elements missing. But a jump of more than a point and a half from rewording one sentence, with no new information added, is the lesson. The information was always there; the baseline prompt simply never told CLD what to do with it. Clarity and directness are, in effect, free performance: they cost no extra tokens worth mentioning and require no new data.

Expect the same pattern in your own prompts. The vaguer the original opening, the larger the gain from fixing it, because you are removing guesswork the model was previously forced into. Conversely, if a prompt already opens with a crisp instruction, this technique has little left to give, and the evaluation will tell you so by barely moving — which is itself useful information, pointing you at the next technique.

## Common pitfalls

- **Burying the instruction.** Background, motivation, and context are fine in a prompt, but if the actual task statement appears in paragraph three, the opening lines have already framed the job as something else. Lead with the task; explain afterwards if explanation helps.
- **Politeness that obscures.** "I was wondering if you might possibly be able to…" is courteous to a human and pure noise to a model. Courtesy costs nothing in a chat, but in an engineered prompt every word should either direct the work or supply data.
- **A verb with no artefact.** "Help with this athlete's nutrition" has a verb but no deliverable. Pair the action with the thing to be produced: a plan, a list, a summary, a classification, a table.
- **An artefact with no constraints.** "Generate a meal plan" is direct but under-specified; scope and hard constraints that you already know belong in the opening line, even though finer guidelines come later.
- **Questions in disguise.** "Can you write…?" is technically a question but functionally an instruction, and models handle it well. The real problem is genuine questions — "What do you think about…?" — where the desired artefact is nowhere stated.

## Key takeaways

- The opening line frames the whole task; it is the highest-leverage sentence in the prompt.
- Clarity means plain language that names the task exactly, with no decoding or guessing required.
- Directness means issuing an instruction led by an action verb, rather than asking a question or narrating your thinking.
- A strong opening settles the verb, the artefact, the scope, the audience, and any hard constraint in one line.
- On the meal-plan example, this one-line change alone lifted the evaluation score from roughly 2.32 to 3.92 — proof that unspecified intent, not model capability, was the bottleneck.
- Treat CLD as a capable assistant who needs clear direction, not as a mind reader; if a colleague would need a follow-up question, rewrite the line.

---

[← Previous: Prompt engineering](../15-prompt-engineering/README.md) · [Back to module index](../../README.md) · [Next: Being specific](../17-being-specific/README.md)
