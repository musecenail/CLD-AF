# Structure with XML Tags

> **Source:** [Structure with XML tags on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/structure-with-xml-tags) — Building with the CLD API, Section 3.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Understand the ambiguity that appears when instructions and interpolated data are blended into one undifferentiated block of text.
- Use XML-style tags as delimiters that mark where each kind of content begins and ends.
- Choose descriptive, custom tag names that tell CLD what a section is for.
- Recognise the situations where tagging matters most, and apply it to the running meal-plan prompt.

The previous two techniques improved *what your prompt says*: a clear, direct opening, plus specific guidelines. This lesson is about *how your prompt is laid out*.

It matters most when your prompts stop being short, self-contained requests and start carrying a lot of content. Then CLD can struggle to tell which pieces of text belong together, or what different sections are supposed to represent. XML tags give you a simple way to add structure and clarity, especially when you are interpolating large amounts of data.

In a real application, your prompt is rarely just an instruction. It is an instruction plus material: documents to summarise, records to analyse, code to debug, a user's details to plan around.

That material usually arrives by interpolation — your code substitutes a variable into a template string. From CLD's point of view, the result is one long stream of text in which your instructions, the substituted data, and any further instructions are simply adjacent. Nothing marks where one kind of content stops and another starts.

## Why Structure Matters

Consider a prompt where you need CLD to analyse many pages of sales records — say twenty pages of them — to explain a sales team's thirty percent performance drop. Without clear boundaries, CLD may have trouble distinguishing your instructions from the data you want analysed.

Your prompt reads as: an opening request, then a wall of records, then a list of analysis steps. CLD must work out for itself that the wall of numbers is evidence to be examined, not instructions to follow, and that the steps after it are the method to apply.

When the interpolated material is short, CLD can usually infer the boundaries from context. When it is long or heterogeneous, that inference gets unreliable. CLD may treat part of the data as an instruction, lose track of which values belong together, or struggle to tell whether a paragraph is something to analyse or something to obey.

Fix this by making the boundaries explicit. Wrap the records in a tag pair:

```text
Write a one-page decision report on the sales team's 30% performance drop.

<sales_records>
{records}
</sales_records>

Follow these steps:
1. Examine market-level metrics.
2. Look for industry-wide shifts.
3. Review changes within the team.
4. Check organisational changes around the team.
5. Weigh customer feedback.
```

Now your prompt has three visibly distinct regions — task, data, method — and the tag name itself announces what the middle region is. CLD no longer spends effort reconstructing the layout.

Just as importantly, neither does the next engineer who reads your template. Structure you add for the model doubles as documentation for humans.

## Practical Example: Code and Documentation

Here is a more dramatic case. You ask CLD to debug a piece of code, and you supply both the code and the relevant documentation.

Paste the two one after another with no separation, and they blur together. Where does the buggy code end and the reference material begin? Which text is the thing to fix, and which is the authority to fix it against?

A human reader might sort it out from formatting cues. CLD, reading a flat token stream, has a harder job — and mistakes here are not cosmetic. It might "correct" your documentation, or quote your bug back to you as the recommended pattern.

Tag each part, and the confusion disappears:

```text
Debug the code below using the documentation provided.

<my_code>
{code}
</my_code>

<docs>
{documentation}
</docs>
```

Each region is labelled with its role. Your instruction can now refer to those roles — "the code" versus "the documentation" — and CLD can map the references onto the tagged regions without ambiguity.

Whenever your prompt contains two or more kinds of material, or material plus instructions about that material, this separation is doing real work.

## Custom Tag Names

You do not need official XML tags, and there is no fixed vocabulary or schema to conform to. Invent descriptive names that make sense for your content, using ordinary XML syntax: an opening tag, the content, a matching closing tag.

The name is part of the communication, so make it descriptive:

- `<sales_records>` says far more than a generic `<data>`.
- `<athlete_information>` tells CLD the enclosed values describe one person and belong together.
- `<my_code>` and `<docs>` distinguish two materials by their roles, not just their formats.

A good tag name answers "what is this, and what is it for?" before CLD reads a word of the content. The more specific and descriptive your names, the better CLD understands each section's purpose.

Keep names consistent across prompts in the same application, so conventions accumulate. And use the same names when your instructions refer to the sections: if the tag says `<sales_records>`, your instruction should say "the sales records", reinforcing the mapping.

Nesting is available when your content has internal structure: an outer tag for a whole document, inner tags for its sections. Use it when the hierarchy is real and helps CLD refer to parts precisely. Avoid elaborate nesting that merely mirrors your data model for its own sake.

Your goal is legibility for the model, not formal correctness. But do match every opening tag with its closing tag. An unclosed tag reintroduces exactly the boundary ambiguity you were removing.

Tags are most useful when you are:

- **Including a lot of context or data.** Long interpolated material is where boundary inference fails first.
- **Mixing different types of content** — code with documentation, data with instructions, examples with the real input.
- **Wanting content boundaries to be unmistakable**, for instance when the data itself contains imperative-sounding text that must not be obeyed as instructions.
- **Working with complex prompts that interpolate multiple variables**, where CLD needs to keep each one's role straight.

Even for shorter content, tags help. A brief tagged block still acts as a clear delimiter and makes your prompt's structure obvious at a glance, to CLD and to you. The main cost is a handful of tokens, which is negligible against the reliability gained.

The cases where tags add little are single-sentence prompts with no interpolated material at all. There, you have nothing to delimit.

## Real-World Application

Apply this to the running meal-plan prompt. The athlete's details are exactly the kind of grouped input that benefits. Instead of listing height, weight, goal, and restrictions as loose lines, wrap them as one labelled unit:

```text
<athlete_information>
Height: 188 cm
Weight: 82 kg
Goal: add lean muscle
Dietary restrictions: vegetarian
</athlete_information>

Generate a one-day meal plan for this athlete, following the guidelines.
```

The tag declares that these four values describe a single person and should be considered together. The calorie target depends on height, weight, and goal jointly, and the restriction constrains every meal. Grouping them under a descriptive name reinforces that joint reading.

It also gives your instruction a clean referent: "this athlete" points at the tagged block.

In the templated version, the values inside the tags are your interpolated variables, so the structure stays fixed while the data changes from case to case. That is precisely the production shape this technique is designed for.

Be honest about magnitude, though. On a simple prompt, adding tags may not move your evaluation score dramatically, because CLD was already inferring the boundaries correctly. The payoff grows with prompt complexity.

Think of tags as insurance that scales. The more content and variety your prompt accumulates, the more they prevent the subtle misreadings that are hardest to debug after the fact.

## Key takeaways

- Interpolated prompts blend instructions and data into one text stream; without explicit boundaries, CLD must guess where each kind of content begins and ends.
- XML-style tags act as delimiters that mark those boundaries, separating task, data, method, code, documentation, and other regions.
- Tag names are invented by you — choose descriptive names like `<sales_records>` or `<athlete_information>` over generic ones, and refer to sections by those names in your instructions.
- Tagging matters most with large context, mixed content types, multiple interpolated variables, or data that could be mistaken for instructions; it is cheap enough to use for short content too.
- Always close your tags, and nest only when the hierarchy is genuinely useful.
- Expect modest score movement on simple prompts and growing value as complexity rises; tags are structural insurance, not a wording trick.

---

[← Previous: Being specific](../17-being-specific/README.md) · [Back to module index](../../README.md) · [Next: Providing examples](../19-providing-examples/README.md)
