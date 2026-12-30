# Lesson 64: Routing Workflows

**Source:** [Routing workflows on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/routing-workflows)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain why one generic prompt fails when request types need different handling.
- Define categories and give each a specialized prompt template.
- Implement the two-step routing flow: categorize, then process.
- Judge when routing's benefit outweighs its overhead.

Routing solves a problem you'll run into again and again in Al applications: different kinds of user requests need genuinely different handling. Rather than forcing everything through one generic prompt, you categorize each incoming request first and send it to a pipeline built for that kind of request.

## The Problem with Generic Prompts

Take the social media tool from the previous lesson, which turns a topic a user supplies into a video script. A user might type "programming" or "surfing," and although both are perfectly valid topics, you want very different videos out of them.

Programming calls for educational content: clear explanations, precise definitions, a logical build from idea to idea. Surfing calls for entertainment: energy, visual appeal, excitement. A single generic prompt averages those needs into something mediocre at both — too dry for surfing, too loose for programming.

You might be tempted to fix this with a longer prompt full of conditional instructions: if the topic is technical, do this; if it is a sport, do that. Resist that urge. You would be recreating the long-prompt problem from the last lesson, and it gets worse with every category you add. Decide *which kind of request you have* first, then run a pipeline designed for that kind.

## Setting Up Content Categories

Your first step is to define the categories your application actually needs. For the video tool, you might settle on genres like these:

- **Entertainment** — high-energy, culturally current content with trendy language
- **Educational** — clear, engaging explanations built on relatable examples
- **Comedy** — sharp, unexpected observations delivered with timing
- **Personal vlog** — authentic, intimate, conversational storytelling
- **Reviews** — decisive, experience-based takes covering strengths and weaknesses
- **Storytelling** — immersive, vivid detail with an emotional connection

You then give each category its own specialized prompt template, with a placeholder where the topic goes. Your educational template, for instance, might tell CLD to turn complex information into digestible insights using relatable examples and thought-provoking questions. Those instructions would actively harm a comedy script — which is exactly why they belong in separate templates instead of one shared prompt.

As you define your categories, aim for ones that are distinct enough for classification to be reliable and that together cover the inputs you actually receive. Build in a fallback path for anything that fits nothing; forcing an ill-fitting category on a request is worse than sending it down a decent generic pipeline.

## How Routing Works in Practice

Routing happens in two steps:

1. **Categorization** — You send the user's input to CLD along with your category list and ask which one it belongs to.
2. **Specialized processing** — You use the category that comes back to pick that pipeline's prompt template (and its tools, model, or workflow) and generate the real output.

Say a user enters "Python functions" as their topic. Your categorization call might look like this:

```text
Categorize the topic of a video into one of the listed categories.
Reply with the category name only.

<topic>Python functions</topic>

<categories>
- Educational
- Entertainment
- Comedy
- Personal vlog
- Reviews
- Storytelling
</categories>
```

CLD replies "Educational," so you fill in your educational template with the topic and make the generation call. In code, the whole pattern is basically a dispatch table:

```python
TEMPLATES = {
    "Educational": "Write a script that makes {topic} clear and "
                   "engaging, with relatable examples...",
    "Entertainment": "Write a high-energy script about {topic}...",
    # ... one template per category
}

def generate_script(topic: str) -> str:
    category = ask(categorize_prompt(topic)).strip()
    template = TEMPLATES.get(category, TEMPLATES["Educational"])
    return ask(template.format(topic=topic))
```

Two robustness details are worth your attention. Constrain the router's output — ask for the category name only, or better, use structured output with an enum — so parsing stays trivial and invalid categories become impossible or at least detectable. And validate the result in your code with a sensible default, as above, rather than trusting free text blindly.

## Routing Workflow Architecture

Generalized, the pattern looks like this:

- User input goes to a **router** first
- The router categorizes the request, typically with a small, fast CLD call
- Based on the category, you forward the input to **one** specific processing pipeline
- Each pipeline has its own workflow, prompts, or tools, optimized for its category

The key insight is exclusivity: you send the input to one specialized pipeline, not to all of them. That is what separates routing from parallelization, where every branch runs. Because only one pipeline executes, you can make each one as specialized — and as expensive — as its category justifies, without paying for the others. Your pipelines can even use different models: a cheap, fast one for simple categories and a larger one where quality demands it.

## When to Use Routing

Routing pays off for you when:

- Your application handles diverse request types that need different approaches
- You can define categories clearly enough to cover your use cases
- CLD can perform the categorization reliably — test this, since it is a classification task and the evaluation techniques from earlier in the course apply directly
- The quality gain from specialization outweighs the overhead of the extra routing call

You'll find classic fits in customer service bots (billing versus technical versus account questions), content generation tools, support triage, and any application where the right response depends heavily on what *type* of request arrived. If your categories are fuzzy or constantly shifting, or if one prompt already handles everything well, routing only adds a failure point without buying you anything.

## Key takeaways

- Generic prompts average incompatible requirements; routing classifies first, then specializes.
- Define clear categories, each with its own template, tools, or pipeline — plus a fallback.
- Two steps: categorize (constrained output, validated in code), then process in exactly one pipeline.
- Routing sends input to one pipeline; parallelization runs all branches. Choose based on whether the branches are alternatives or complements.

---

**Previous:** [Lesson 63: Chaining Workflows](../63-chaining-workflows/README.md) · **Next:** [Lesson 65: Agents and Tools](../65-agents-and-tools/README.md) · [Back to Module 3 index](../../README.md)
