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

When your prompt carries a lot of content, CLD can struggle to tell which pieces belong together and what each section is supposed to represent.

Give your prompt structure with XML tags. It is a simple fix, and it matters most when you interpolate large amounts of data into a template.

## Why Structure Matters

Your real prompts are rarely just an instruction. They are an instruction plus material: records to analyze, code to debug, documentation to consult, user input to transform.

Interpolate that material as plain text and the seams disappear. CLD sees one continuous stream and has to infer which sentences are your instructions, which are data, and which are examples of something else entirely.

Picture the sales example. You ask for a decision report on a 30% sales drop, you paste twenty pages of sales records into the middle of the prompt, and you put five analysis steps after them.

Where do the records end and your instructions resume? If the records contain text that looks like an instruction — a note in a CRM field, a comment in a spreadsheet export — will CLD treat it as data, or obey it?

Without boundaries, you rely on CLD's guesswork at exactly the point where your prompt is largest and least predictable.

Fix that by wrapping each distinct portion of your prompt in a named container:

```text
Write a one-page decision report on why sales dropped 30% last quarter.

<sales_records>
{records}
</sales_records>

Follow these steps:
1. ...
```

Now your structure is unambiguous. Your instruction sits outside the tags. Your data sits inside them.

And the tag name itself tells CLD what the enclosed material is. `<sales_records>` does not just delimit the block; it labels it.

You invent these tag names yourself. There is no fixed vocabulary for you to memorize. Name each container after what it holds: `<sales_records>`, `<my_code>`, `<docs>`, `<athlete_information>`, `<contract>`, `<support_ticket>`.

A descriptive name does double duty. It marks where the content starts and ends, and it tells CLD the role that content plays, so CLD does not have to deduce that role from the contents alone.

A few naming habits will keep your prompts readable:

- Use lowercase words joined by underscores, and use them consistently.
- Name the role, not just the format. `<reference_docs>` tells CLD more than `<text2>` ever will.
- Keep names stable across prompt versions, so your diffs stay meaningful and any downstream parsing of tagged output keeps working.
- Nest tags when your content has real sub-structure — `<examples>` holding several `<example>` blocks, for instance — but do not build deep hierarchies for their own sake.

## A Practical Example

Here is a sharper case. You paste your buggy code into a debugging prompt, and right after it you paste documentation for the library you are using.

Leave both untagged and they run together. CLD has to guess which lines are the code under repair and which lines are reference material describing how the API should be used.

Guess wrong and you get a familiar failure. CLD "fixes" your documentation, or treats your buggy code as the correct pattern.

Tag the two blocks and the same prompt explains itself:

```text
My pipeline code below throws an error when loading a CSV.
Use the documentation to identify what I'm doing wrong.

<my_code>
from datavortex import Pipeline, DataSource

def load_rows(path):
    source = DataSource.from_csv(path)
    pipeline = Pipeline()
    return pipeline.run(source)
</my_code>

<docs>
# Creating a data source
csv_source = DataSource.from_csv("data.csv")
</docs>
```

Now CLD knows what to debug, what to trust as reference, and what your task is, because your instruction sits outside both blocks.

Nothing about your content changed. Only its labeling did. That is the whole technique, and its power grows with how much material your prompt carries.

## Applying Structure to Your Prompts

Do not save tags only for twenty-page dumps. Even small inputs benefit.

Look at your meal-planning prompt. The athlete's details are just four lines, but you should still wrap them:

```python
def build_meal_prompt(athlete: dict) -> str:
    guidelines = [
        "Include an accurate daily calorie total.",
        "Show protein, fat, and carbohydrate amounts.",
        "Specify when to eat each meal.",
        "Use only foods that fit the restrictions.",
        "List all portion sizes in grams.",
        "Keep it budget-friendly if the inputs mention a budget.",
    ]
    numbered = "\n".join(
        f"{i}. {rule}" for i, rule in enumerate(guidelines, start=1)
    )
    return (
        "Generate a one-day meal plan for an athlete "
        "that meets their dietary restrictions.\n\n"
        "<athlete_information>\n"
        f"- Height: {athlete['height']}\n"
        f"- Weight: {athlete['weight']}\n"
        f"- Goal: {athlete['goal']}\n"
        f"- Dietary restrictions: {athlete['restrictions']}\n"
        "</athlete_information>\n\n"
        f"Guidelines:\n{numbered}\n"
    )
```

Your tag marks those four lines as external input about a person, distinct from your instructions and your guidelines.

That distinction matters more than it looks. Input values are untrusted, variable, and sometimes adversarial or malformed. Your instructions are yours.

Labeling the boundary is your first step toward treating the two differently — a theme that returns in earnest when tools and retrieved documents enter the picture later in the course.

## Key Benefits

Reach for XML structure when your prompt mixes kinds of content:

- **Large interpolated data** — records, logs, transcripts, documents.
- **Multiple sources** you must not let CLD confuse — code versus docs, draft versus style guide, question versus context passages.
- **Examples** — sample inputs and ideal outputs, which you will structure with tags in the next lesson.
- **User-supplied input** embedded in a template, where the boundary between your instructions and their text should be explicit.
- **Long prompts generally**, where visible sections help both CLD and the humans maintaining the prompt.

Skip the tags when your prompt is short, single-purpose, and carries no interpolated material. There, they add ceremony without benefit.

Use this rule of thumb: if a reader could mistake one part of your prompt for another, tag the parts.

You also get a human benefit. A tagged template reads like a document with sections. You can find the guidelines, swap the data block, or add an examples section without re-reading the whole string.

When an evaluation regresses, you can diff your versions section by section. Your prompts in production are code, and structure is what makes code maintainable. CLD parses tagged prompts more reliably, and so do your teammates.

Keep one caution in mind. Tags delimit; they do not sanitize. Wrapping untrusted input in `<user_input>` tags helps CLD distinguish it from your instructions, but it is not a security boundary by itself.

Treat tags as clarity, not armor.

## Key takeaways

- Interpolated content erases prompt boundaries; XML tags restore them with named containers.
- Invent descriptive tag names — `<sales_records>`, `<my_code>`, `<docs>` — the name labels the content's role.
- Most valuable with large data, multiple sources, examples, and embedded user input; unnecessary for short single-purpose prompts.
- Even four lines of athlete data benefit from being marked as input, distinct from instructions.
- Tagged prompts are easier for the model to parse and for humans to maintain and diff.

---

**Previous:** [Lesson 18: Being Specific](../18-being-specific/README.md) · **Next:** [Lesson 20: Providing Examples](../20-providing-examples/README.md) · [Back to Module 12 index](../../README.md)
