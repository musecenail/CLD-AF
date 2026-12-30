# Lesson 19: Structure with XML Tags

> **Source:** [Structure with XML tags — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/structure-with-xml-tags)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why interpolated content blurs prompt boundaries and causes misreading.
- Wrap data, code, documents, and inputs in descriptive XML tags.
- Choose tag names that carry meaning about the content they contain.
- Decide when XML structure is worth adding and when it is unnecessary.

## The boundary problem

Real prompts are rarely just an instruction. They are an instruction plus material: records to analyze, code to debug, documentation to consult, user input to transform. When you interpolate that material into a prompt as plain text, the seams disappear. The model sees one continuous stream and must infer which sentences are your instructions, which are data, and which are examples of something else entirely.

Sometimes the inference is easy. Often it is not. Imagine asking for a decision report on a 30% sales drop, with twenty pages of sales records pasted into the middle of the prompt and five analysis steps after them. Where do the records end and your instructions resume? If the records contain text that looks like instructions — a note in a CRM field, a comment in a spreadsheet export — will the model treat it as data or obey it? Without boundaries, you are relying on the model's guesswork at exactly the point where your prompt is largest and least predictable.

XML tags solve this by making the boundaries explicit. You wrap each distinct portion of the prompt in a named container:

```text
Write a one-page decision report on why sales dropped 30% last quarter.

<sales_records>
{records}
</sales_records>

Follow these steps:
1. ...
```

Now the structure is unambiguous: the instruction is outside the tags, the data is inside them, and the tag name itself tells the model what the enclosed material is.

## Tag names are information

The tags are yours to invent. There is no fixed vocabulary to memorize; you name containers after what they hold — `<sales_records>`, `<my_code>`, `<docs>`, `<athlete_information>`, `<contract>`, `<support_ticket>`. A descriptive name does double duty: it delimits the content and labels it, so the model does not have to deduce the role of a block from its contents alone.

A few naming habits keep prompts readable:

- Use lowercase words joined by underscores, consistently.
- Name the role, not just the format: `<reference_docs>` beats `<text2>`.
- Keep names stable across prompt versions, so diffs stay meaningful and any downstream parsing of tagged output keeps working.
- Nest tags when content has real sub-structure — for example, `<examples>` containing several `<example>` blocks — but do not build deep hierarchies for their own sake.

## Worked example: code versus documentation

The lesson's sharpest example is a debugging prompt. The user pastes their buggy code and, right after it, documentation for the library they are using. Untagged, the two run together: the model must guess which lines are the code under repair and which are reference material describing how the API should be used. Guessing wrong produces a familiar failure — the model "fixes" the documentation, or treats the buggy code as the correct pattern.

Tagged, the same prompt is self-explaining:

```text
My pipeline code below throws an error when loading a CSV.
Use the documentation to identify what I'm doing wrong.

<my_code>
from datavortex import Pipeline, DataSource

def process_data(input_file, output_file):
    pipeline = Pipeline()
    source = DataSource.from_csv(input_file)
    ...
</my_code>

<docs>
# Creating a data source
csv_source = DataSource.from_csv("data.csv")
</docs>
```

The model now knows what to debug (`<my_code>`), what to trust as reference (`<docs>`), and what the task is (the instruction outside both). Nothing about the content changed — only its labeling. That is the whole technique, and its power is proportional to how much material your prompt carries.

## Even small inputs benefit

Structure is not only for twenty-page dumps. In the meal-planning prompt, the athlete's details are just four lines, but wrapping them still helps:

```python
def meal_plan_prompt(inputs: dict) -> str:
    return f"""Generate a one-day meal plan for an athlete that meets their dietary restrictions.

<athlete_information>
- Height: {inputs["height"]}
- Weight: {inputs["weight"]}
- Goal: {inputs["goal"]}
- Dietary restrictions: {inputs["restrictions"]}
</athlete_information>

Guidelines:
1. Include an accurate daily calorie total.
2. Show protein, fat, and carbohydrate amounts.
3. Specify when to eat each meal.
4. Use only foods that fit the restrictions.
5. List all portion sizes in grams.
6. Keep it budget-friendly if the inputs mention a budget.
"""
```

The tag marks those four lines as *external input about a person*, distinct from your instructions and guidelines. That distinction matters more than it looks: input values are untrusted, variable, and sometimes adversarial or malformed, while instructions are yours. Labeling the boundary is the first step toward treating them differently — a theme that returns in earnest when tools and retrieved documents enter the picture later in the course.

## When to reach for tags

XML structure earns its tokens when a prompt mixes kinds of content:

- **Large interpolated data** — records, logs, transcripts, documents.
- **Multiple sources** that must not be confused — code vs. docs, draft vs. style guide, question vs. context passages.
- **Examples** — sample inputs and ideal outputs, which the next lesson structures with tags.
- **User-supplied input** embedded in a template, where the boundary between your instructions and their text should be explicit.
- **Long prompts generally**, where sections benefit from visible organization for both the model and the humans maintaining the prompt.

For a short, single-purpose prompt with no interpolated material, tags add ceremony without benefit. The rule of thumb: if a reader could mistake one part of your prompt for another, tag the parts.

## Maintainability is a real benefit

There is a human side to this. A tagged prompt template reads like a document with sections; you can find the guidelines, swap the data block, or add an examples section without re-reading the whole string. When an evaluation regresses, you can diff versions section by section. Prompts in production are code, and structure is what makes code maintainable. The model parses tagged prompts more reliably, and so do your teammates.

One caution: tags delimit, they do not sanitize. Wrapping untrusted input in `<user_input>` tags helps the model distinguish it from instructions, but it is not a security boundary by itself. Treat it as clarity, not armor.

## Key takeaways

- Interpolated content erases prompt boundaries; XML tags restore them with named containers.
- Invent descriptive tag names — `<sales_records>`, `<my_code>`, `<docs>` — the name labels the content's role.
- Most valuable with large data, multiple sources, examples, and embedded user input; unnecessary for short single-purpose prompts.
- Even four lines of athlete data benefit from being marked as input, distinct from instructions.
- Tagged prompts are easier for the model to parse and for humans to maintain and diff.

---

**Previous:** [Lesson 18: Being Specific](../18-being-specific/README.md) · **Next:** [Lesson 20: Providing Examples](../20-providing-examples/README.md) · [Back to Module 12 index](../../README.md)
