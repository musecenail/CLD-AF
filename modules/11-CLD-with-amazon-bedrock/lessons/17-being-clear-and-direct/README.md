# Lesson 17: Being clear and direct

**Source:** [Being clear and direct — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/being-clear-and-direct)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why the first line of a prompt carries disproportionate weight.
- Distinguish clarity (simple, unambiguous language) from directness (instructions, not questions).
- Rewrite a vague opening line into a direct instruction with an action verb.
- Measure the effect of the rewrite on an evaluation score.

In this lesson, let's look at the opening line of your prompt, because it is the most important sentence in the whole request. That first line sets the stage for everything after it: it tells CLD what kind of task this is, what artifact to produce, and which constraints govern the rest. Every later detail, whether inputs, guidelines, or examples, gets interpreted inside the frame that first line establishes. Get it wrong and the rest of your prompt spends its length correcting a misunderstanding. Get it right and the details slot into place.

## Being Clear and Direct

When you craft that first line, focus on two principles: clarity and directness. They sound like synonyms, but notice that they fix different failure modes. Clarity is about your language, and directness is about the form of your request. Together they mean using simple wording that leaves CLD no room to guess what you want.

## Clear Communication

Being clear means three things:

- Use simple language that anyone could follow.
- Say exactly what you want, without circling around it.
- Lead with a straightforward statement of CLD's task.

The opposite of clarity is a prompt that narrates your thought process instead of stating your request. Imagine writing something like: "I need to know about those things people put on their roofs that use the sun, solar panel things I think they're called." CLD can usually decode that, but decoding is effort spent on your phrasing instead of your problem, and every ambiguity becomes a coin flip about what you meant.

Now compare a clear version: "Write three paragraphs explaining how rooftop solar panels generate electricity." Task, quantity, topic. There is nothing to decode, and that near-boring quality is exactly what you want.

Here is a useful test. Could a competent new colleague, given only your first line, start working without asking a clarifying question? If they would have to ask what exactly you want, the line is not clear yet. Notice that CLD rarely asks that question. It guesses, and then produces something fluent. That fluency hides the guess, which is why unclear prompts so often return polished answers to the wrong question.

## Direct Instructions

Being direct is about how you structure the request:

- Give instructions rather than asking questions.
- Open with an action verb such as *Write*, *Create*, *Generate*, *Identify*, *Extract*, or *Summarize*.

Consider the difference between these two. An indirect version might say: "I was reading about renewable energy and geothermal sounds neat. Which countries use it?" A direct version says: "Name three countries that generate geothermal power, and give a production figure for each."

The first version is a conversation opener. It does not say how many countries you want, whether statistics matter, or even firmly that a list is wanted, so CLD improvises all three. The second version specifies the deliverable and one content requirement in two short sentences. Questions invite discussion; instructions commission work. When you are building an application, you are commissioning work.

This matters even more in code than in chat. A prompt template inside an application is not a conversation, and nobody is there to answer CLD's implicit questions. Every underspecified choice becomes variance in your output, and variance is exactly what your evaluation score is measuring.

## Putting It Into Practice

Let's apply this to the meal-plan prompt from the previous lesson. The baseline opened with a question: "What should this person be eating?" Now rebuild that line from the two principles:

- **Action verb:** *Generate*
- **Deliverable:** a one-day meal plan
- **Subject and key constraint:** for an athlete, respecting their dietary restrictions

That gives you: "Generate a one-day meal plan for an athlete that respects their dietary restrictions." Notice what this revision tells CLD right away: what action to take, what to create, and the key constraints of one day, an athlete, and the restrictions. The four inputs still follow, unchanged. Only the first line changed, which is exactly the experimental discipline from the previous lesson: one change, then re-measure.

In code, the revision is a one-line diff inside `run_prompt`:

```python
def run_prompt(prompt_inputs):
    prompt = f"""
    Generate a one-day meal plan for an athlete that respects their dietary restrictions.

    - Height: {prompt_inputs["height"]}
    - Weight: {prompt_inputs["weight"]}
    - Goal: {prompt_inputs["goal"]}
    - Dietary restrictions: {prompt_inputs["restrictions"]}
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)
```

Everything else, the dataset, criteria, grader, and concurrency, stays frozen, so any movement in the score is attributable to the new opening line.

## Results Matter

This simple change can make a real difference. In the lesson's evaluation, rewriting that one line moved the average score from about 2.32 to about 3.92 out of 10. That is a large gain for a single sentence, so let's understand why. The baseline question never told CLD to produce a *plan* at all, let alone a one-day plan that honours restrictions, so the outputs wandered into general nutrition advice, multi-day suggestions, and foods the athlete could not eat, all of which the grader correctly penalized. The direct instruction aligned the shape of the output with the criteria before any detailed guidelines were added.

Two lessons hide in that result. First, cheap structural fixes beat clever wording: naming the deliverable and the hard constraint did more than persuasive phrasing ever would. Second, the score is still only 3.92, so clear and direct is necessary but not sufficient. You now get a one-day plan, but calorie totals, macro breakdowns, portions, and timing are still not guaranteed. Those arrive with the next technique, being specific.

The takeaway is to treat CLD like a capable assistant who needs clear direction, not someone who should have to guess. Start strong with a direct action verb, be specific about the task, and you will see better results right away.

Before you spend evaluation runs, read your first line and check:

1. Does it start with an action verb?
2. Does it name the deliverable, such as a plan, list, summary, extraction, or report?
3. Does it state the hard constraints that would make an output wrong if violated?
4. Could it be misread as a request for discussion rather than a work product?
5. Is there any word a new colleague would need explained?

If any answer is wrong, fix the line before moving on to later techniques. There is little point adding examples to a prompt whose basic commission is fuzzy. Watch out, too, for common mistakes: burying the task under three sentences of background, padding with politeness like "could you possibly help me with," cramming two or three deliverables into one line instead of sequencing or splitting them, and assuming shared context that does not exist in an application prompt. Direct is not rude; it is precise.

## Key takeaways

- The first line frames the whole task; invest in it first.
- Clarity = simple language, exact request, no narration of your thought process.
- Directness = instructions starting with action verbs, not questions.
- Name the deliverable and the hard constraints in the opening line.
- Measure the change: in the running example, one rewritten line lifted the score from ~2.3 to ~3.9.

---

[← Previous: Prompt engineering](../16-prompt-engineering/README.md) · [Module index](../../README.md) · [Next: Being specific →](../18-being-specific/README.md)
