# Being Clear and Direct

> **Source:** [Being clear and direct on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/being-clear-and-direct) — Building with the CLD API, Section 3.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Understand why the opening line of a prompt carries disproportionate weight.
- Distinguish clarity (saying plainly what you mean) from directness (issuing an instruction rather than hinting or asking).
- Rewrite vague, conversational openings into task statements led by an action verb.
- Apply the technique to the running meal-plan prompt and see its measured effect on the evaluation score.

Your prompt's first line does more work than any other sentence you write. It sets the stage for everything that follows, and getting it right can improve your results dramatically.

When CLD reads your prompt, that opening line frames the whole job. It signals what kind of task this is, what artefact you want produced, and roughly what shape the reply should take. Details later in the prompt refine that frame, but they rarely replace it.

So if your first line is muddled, CLD works under a muddled assignment for the rest of the prompt. No amount of later detail fully compensates. That is why the first technique in the prompt-engineering loop is devoted to this one line.

## Being Clear and Direct

Aim for two qualities in that opening line: clarity and directness. Together they mean using simple language that leaves no ambiguity about what you want CLD to do.

The two qualities are easy to blur, but they fix different failure modes. Clarity is about your words. Directness is about the form of your request. Keep them separate in your mind, and check your opening line against both.

## Clear Communication

Being clear means:

- Use simple language anyone can understand.
- State exactly what you want, without circling toward it.
- Lead with a straightforward statement of CLD's task.

Here is the contrast. A weak opening rambles about "those shiny panels people put on roofs that somehow turn sunlight into electricity, whatever they are called," and hopes CLD will explain them. A clear opening just says what you want: "Write three paragraphs explaining how rooftop solar panels generate electricity."

Look at what the weak version forces CLD to do. First it must decode what you are even talking about. Then it must guess what you want done with the topic: a definition? A buying guide? A physics explanation? It must also guess at length and format.

Every guess is a chance to diverge from your intent. Across many inputs, those guesses diverge in different directions — and that inconsistency is exactly what your evaluation scores punish.

The clear version removes the decoding step and most of the guessing. The artefact (three paragraphs), the subject (rooftop solar panels), and the angle (how they generate electricity) are all settled in one line.

Try this test on your own openings. Could a competent colleague, reading only your first line, start working without asking a follow-up question? If they would need to ask "wait, what exactly do you want?", the line is not clear yet.

Note that clarity is not the same as brevity. A clear line may need several clauses to pin down the artefact and its constraints. What it must not contain is hedging, throat-clearing, or references CLD has to resolve before it can begin.

## Direct Instructions

Being direct is about how you structure the request:

- Give instructions, not questions.
- Start with an action verb: *write*, *create*, *generate*, *identify*, *summarise*, *classify*, *extract*.

Compare these two. Indirect: "I have been reading about renewable energy lately, and geothermal power sounds fascinating. Which countries actually use it?" Direct: "Identify three countries that generate electricity from geothermal energy. For each, include its current generation capacity."

The indirect version is natural human conversation, and CLD will usually answer it sensibly. But "sensibly" hides variance. One reply might name countries in passing inside a general essay. Another might focus on the technology. A third might ask what you meant.

The direct version specifies the deliverable (three countries), the selection criterion (geothermal generation), and a required data point per item (capacity). CLD still does the substantive work, but the shape of that work is no longer up for interpretation.

Questions are the most common form of indirection. "What should this person eat?" invites anything from a single dish suggestion to a lecture on nutrition. An instruction constrains the space of acceptable replies far more tightly, because it names an action and an object.

So when you catch yourself opening with "what", "how", or "can you", convert it. Ask yourself: what artefact, produced by what verb, would satisfy me? Then say exactly that.

## Putting It Into Practice

Now apply this to the running meal-plan prompt. Your baseline from the previous lesson opened by asking, in effect, what the athlete should eat, and then listed the four input values.

Change only that opening line. Rewrite it as an instruction:

```text
Generate a one-day meal plan for an athlete that respects their dietary restrictions.
```

Read what this single line now settles for CLD:

- **The action:** *generate* — produce something, do not discuss.
- **The artefact:** a *meal plan*, not nutrition advice in the abstract.
- **The scope:** *one day*, so a weekly programme and a single snack are both out of bounds.
- **The audience:** *an athlete*, which primes quantities and composition suited to training rather than to a sedentary reader.
- **The hard constraint:** *respects their dietary restrictions*, announced up front, before CLD sees the details. The restriction data that follows is now read as a binding rule, not background colour.

Change nothing else. Same inputs, same dataset, same grading criteria. That isolation is deliberate: it is the one-change-at-a-time discipline from the improvement loop, and it is what lets the next number mean something.

## Results Matter

Re-run the evaluation, and the score jumps from about 2.32 to about 3.92 out of 10.

In absolute terms that is still a weak prompt. You have not yet told CLD to include calories, macronutrients, portions, or timings, so the grader still finds required elements missing.

But a gain of more than a point and a half from rewording one sentence, with no new information added, is the lesson. The information was always there. Your baseline prompt simply never told CLD what to do with it. Clarity and directness are, in effect, free performance: they cost almost no extra tokens and require no new data.

Expect the same pattern in your own prompts. The vaguer your original opening, the larger the gain from fixing it, because you remove guesswork CLD was previously forced into.

Conversely, if your prompt already opens with a crisp instruction, this technique has little left to give. Your evaluation will tell you so by barely moving — which is itself useful information, pointing you at the next technique.

Watch for these pitfalls as you write opening lines:

- **Burying the instruction.** Background and context are fine, but if your task statement appears in paragraph three, the opening lines have already framed the job as something else. Lead with the task; explain afterwards if explanation helps.
- **Politeness that obscures.** "I was wondering if you might possibly be able to…" is courteous to a human and pure noise to a model. In an engineered prompt, every word should either direct the work or supply data.
- **A verb with no artefact.** "Help with this athlete's nutrition" has a verb but no deliverable. Pair the action with the thing to be produced: a plan, a list, a summary, a classification, a table.
- **An artefact with no constraints.** "Generate a meal plan" is direct but under-specified. Scope and hard constraints you already know belong in the opening line, even though finer guidelines come later.
- **Questions in disguise.** "Can you write…?" is technically a question but functionally an instruction, and models handle it well. The real problem is a genuine question — "What do you think about…?" — where the desired artefact is nowhere stated.

Treat CLD as a capable assistant who needs clear direction, not as a mind reader. Start strong with a direct action verb, be specific about the task, and you will see better results right away.

## Key takeaways

- The opening line frames the whole task; it is the highest-leverage sentence in the prompt.
- Clarity means plain language that names the task exactly, with no decoding or guessing required.
- Directness means issuing an instruction led by an action verb, rather than asking a question or narrating your thinking.
- A strong opening settles the verb, the artefact, the scope, the audience, and any hard constraint in one line.
- On the meal-plan example, this one-line change alone lifted the evaluation score from roughly 2.32 to 3.92 — proof that unspecified intent, not model capability, was the bottleneck.
- Treat CLD as a capable assistant who needs clear direction, not as a mind reader; if a colleague would need a follow-up question, rewrite the line.

---

[← Previous: Prompt engineering](../15-prompt-engineering/README.md) · [Back to module index](../../README.md) · [Next: Being specific](../17-being-specific/README.md)
