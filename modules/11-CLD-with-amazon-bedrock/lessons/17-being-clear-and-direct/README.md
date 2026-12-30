# Lesson 17: Being clear and direct

**Source:** [Being clear and direct — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/being-clear-and-direct)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why the first line of a prompt carries disproportionate weight.
- Distinguish clarity (simple, unambiguous language) from directness (instructions, not questions).
- Rewrite a vague opening line into a direct instruction with an action verb.
- Measure the effect of the rewrite on an evaluation score.

## The first line sets the stage

The opening line of your prompt is the most important sentence in it. It tells CLD what kind of task this is, what artifact to produce, and what constraints govern everything after. Every later detail — inputs, guidelines, examples — is interpreted in the frame the first line establishes. Get it wrong and the rest of the prompt spends its length correcting a misunderstanding; get it right and the details slot into place.

Two principles govern that first line: be **clear** and be **direct**. They sound like synonyms but they fix different failure modes.

## Clarity: leave nothing to guess

Clarity is about language. Use simple words, state exactly what you want, and lead with a straightforward statement of the task. The opposite of clarity is the prompt that narrates your thought process instead of stating your request — the classic example being something like "I need to know about those things people put on their roofs that use sun, solar panel things I think they're called." CLD can usually decode that, but decoding is work spent on your phrasing instead of your problem, and every ambiguity is a coin flip about what you meant.

The clear version is almost boring: "Write three paragraphs about how solar panels work." Task, quantity, topic. Nothing to decode.

A useful test: could a competent new colleague, given only your first line, start working without asking a clarifying question? If they would have to ask "wait, what exactly do you want?", the line is not clear yet. Note that CLD rarely asks that question — it guesses and produces something fluent. Fluency hides the guess, which is why unclear prompts so often yield polished answers to the wrong question.

## Directness: instructions, not questions

Directness is about form. Give instructions rather than asking questions, and start with an action verb: *Write*, *Create*, *Generate*, *Identify*, *Extract*, *Summarize*. Compare:

- Indirect: "I was reading about renewable energy and geothermal sounds neat. What countries use it?"
- Direct: "Identify three countries that use geothermal energy. Include generation statistics for each."

The indirect version is a conversation opener. It does not say how many countries, whether statistics matter, or even firmly that a list is wanted — so CLD improvises all three. The direct version specifies the deliverable and one content requirement in two short sentences. Questions invite discussion; instructions commission work. When you are building an application, you are commissioning work.

This matters even more in code than in chat. A prompt template inside an application is not a conversation; nobody is there to answer CLD's implicit questions. Every underspecified choice becomes variance in your output, and variance is what your evaluation score is measuring.

## Applying it to the meal-plan prompt

Recall the baseline from the previous lesson. Its opening line was a question: "What should this person eat?" Apply the two principles:

- **Action verb:** *Generate*
- **Deliverable:** a one-day meal plan
- **Subject and key constraint:** for an athlete, meeting their dietary restrictions

That produces: "Generate a one-day meal plan for an athlete that meets their dietary restrictions." The four inputs still follow, unchanged. Only the first line changed — which is exactly the experimental discipline from Lesson 16: one change, then re-measure.

In code, the revision is a one-line diff inside `run_prompt`:

```python
def run_prompt(prompt_inputs):
    prompt = f"""
    Generate a one-day meal plan for an athlete that meets their dietary restrictions.

    - Height: {prompt_inputs["height"]}
    - Weight: {prompt_inputs["weight"]}
    - Goal: {prompt_inputs["goal"]}
    - Dietary restrictions: {prompt_inputs["restrictions"]}
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

Everything else — dataset, criteria, grader, concurrency — stays frozen, so any score movement is attributable to the new opening line.

## The measured effect

In the lesson's evaluation, that single-line rewrite moved the average score from about 2.32 to about 3.92 out of 10. That is a large gain for changing one sentence, and it is worth understanding why. The baseline question did not tell CLD to produce a *plan* at all, let alone a one-day plan honoring restrictions — so outputs wandered into general nutrition advice, multi-day suggestions, and foods the athlete could not eat, all of which the grader correctly penalized. The direct instruction aligned the output's shape with the criteria before any detailed guidelines were added.

Two lessons hide in that result. First, cheap structural fixes beat clever wording: naming the deliverable and the hard constraint did more than any amount of persuasive phrasing would have. Second, the score is still only 3.92 — clear and direct is necessary, not sufficient. The output now is a one-day plan, but it still lacks guaranteed calorie totals, macro breakdowns, portions, and timing. Those arrive with the next technique, being specific.

## A checklist for opening lines

Before running an evaluation, read your first line and check:

1. Does it start with an action verb?
2. Does it name the deliverable (plan, list, summary, extraction, report)?
3. Does it state the hard constraints that would make an output wrong if violated?
4. Could it be misread as a request for discussion rather than a work product?
5. Is there any word a new colleague would need explained?

If any answer is wrong, fix the line before spending evaluation runs on later techniques. There is little point adding examples to a prompt whose basic commission is fuzzy.

## Common mistakes

- **Burying the task.** Three sentences of background before the actual request. Context is fine, but the task statement should come first or be unmistakable.
- **Politeness as padding.** "Could you possibly help me with..." adds tokens and ambiguity, not quality. Direct is not rude; it is precise.
- **Two deliverables, one line.** "Summarize this and also critique it and suggest improvements" is three tasks. Either sequence them explicitly or split the prompt.
- **Assuming shared context.** "Generate the plan we discussed" works in chat; in an application prompt there is no "we discussed." State everything the model needs.

## Key takeaways

- The first line frames the whole task; invest in it first.
- Clarity = simple language, exact request, no narration of your thought process.
- Directness = instructions starting with action verbs, not questions.
- Name the deliverable and the hard constraints in the opening line.
- Measure the change: in the running example, one rewritten line lifted the score from ~2.3 to ~3.9.

---

[← Previous: Prompt engineering](../16-prompt-engineering/README.md) · [Module index](../../README.md) · [Next: Being specific →](../18-being-specific/README.md)
