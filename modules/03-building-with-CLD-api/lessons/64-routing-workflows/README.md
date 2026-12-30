# Lesson 64: Routing Workflows

**Source:** [Routing workflows on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/routing-workflows)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain why one generic prompt fails when request types need different handling.
- Define categories and give each a specialized prompt template.
- Implement the two-step routing flow: categorize, then process.
- Judge when routing's benefit outweighs its overhead.

## The problem with generic prompts

Routing solves a common application problem: different types of user requests need genuinely different handling, and a one-size-fits-all prompt serves all of them badly.

Take the social media tool from the previous lesson, generating video scripts from user-supplied topics. "Programming" and "surfing" are both valid topics, but they should produce very different content. Programming calls for educational material — clear explanations, precise definitions, a logical build. Surfing calls for entertainment — energy, visual appeal, excitement. A single generic prompt averages these into something mediocre at both: too dry for surfing, too loose for programming.

The fix is not a longer prompt with conditional instructions for every case ("if the topic is technical, then...; if it is a sport, then..."). That recreates the long-prompt problem from Lesson 63 and gets worse with every category you add. The fix is to decide *which kind of request this is* first, then run a pipeline built for that kind.

## Setting up categories

Step one is defining the categories your application actually needs. For the video tool, genres might be:

- **Entertainment** — high-energy, culturally current, trendy language.
- **Educational** — clear, engaging explanations with relatable examples.
- **Comedy** — sharp, unexpected observations with timing.
- **Personal vlog** — authentic, intimate, conversational storytelling.
- **Reviews** — decisive, experience-based, strengths and weaknesses.
- **Storytelling** — immersive, vivid detail, emotional connection.

Each category gets its own specialized prompt template with a placeholder for the topic. The educational template, for instance, directs CLD to turn complex information into digestible insights using relatable examples and thought-provoking questions — instructions that would actively harm a comedy script, which is precisely why they live in separate templates instead of one shared prompt.

Good categories are mutually exclusive enough that classification is reliable, and collectively cover the inputs you actually receive. Include a fallback path for inputs that fit nothing; forcing an ill-fitting category is worse than a decent generic pipeline.

## How routing works in practice

Routing is two steps:

1. **Categorization.** Send the user's input to CLD with the category list and ask which one it belongs to.
2. **Specialized processing.** Use the returned category to select that pipeline's prompt template (and tools, model, or workflow) and generate the real output.

For the topic "Python functions," the categorization call looks like:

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

CLD replies "Educational," and your code fills the educational template with the topic and makes the generation call. In code, the shape is a dispatch table:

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

Two robustness details matter. Constrain the router's output — "reply with the category name only," or better, structured output with an enum — so parsing is trivial and invalid categories are impossible or detectable. And validate the result in code with a sensible default, as above, rather than trusting free text blindly.

## Architecture

The pattern, generalized:

- User input goes to a **router** first.
- The router categorizes the request, typically with a small, fast CLD call.
- The input is forwarded to **one** specific processing pipeline based on the category.
- Each pipeline has its own workflow, prompts, or tools, optimized for its category.

The key insight is exclusivity: input goes to one specialized pipeline, not all of them. That is what distinguishes routing from parallelization (Lesson 62), where every branch runs. Because only one pipeline executes, each can be as specialized — and as expensive — as its category justifies, without paying for the others. Pipelines can also differ in model: cheap and fast for simple categories, larger models where quality demands it.

## When to use routing

Routing pays off when:

- Your application handles diverse request types needing different approaches.
- Categories can be defined clearly enough to cover your use cases.
- CLD can perform the categorization reliably (test this — it is a classification task, so the eval techniques from earlier in the course apply directly).
- The quality gain from specialization outweighs the overhead of the extra routing call.

Classic fits: customer service bots (billing vs. technical vs. account questions), content generation tools, support triage, and any application where the right response depends heavily on what *type* of request arrived. If categories are fuzzy or constantly shifting, or if one prompt already handles everything well, routing adds a failure point without buying anything.

## Key takeaways

- Generic prompts average incompatible requirements; routing classifies first, then specializes.
- Define clear categories, each with its own template, tools, or pipeline — plus a fallback.
- Two steps: categorize (constrained output, validated in code), then process in exactly one pipeline.
- Routing sends input to one pipeline; parallelization runs all branches. Choose based on whether the branches are alternatives or complements.

---

**Previous:** [Lesson 63: Chaining Workflows](../63-chaining-workflows/README.md) · **Next:** [Lesson 65: Agents and Tools](../65-agents-and-tools/README.md) · [Back to Module 3 index](../../README.md)
