# Structure with XML Tags

> **Source:** [Structure with XML tags on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/structure-with-xml-tags) — Building with the CLD API, Section 3.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Understand the ambiguity that appears when instructions and interpolated data are blended into one undifferentiated block of text.
- Use XML-style tags as delimiters that mark where each kind of content begins and ends.
- Choose descriptive, custom tag names that tell CLD what a section is for.
- Recognise the situations where tagging matters most, and apply it to the running meal-plan prompt.

## The boundary problem

The previous two techniques improved *what the prompt says*: a clear, direct opening, plus specific guidelines. This lesson is about *how the prompt is laid out* — and it matters most precisely when prompts stop being short, self-contained requests and start being templates with data poured into them.

In real applications, a prompt is rarely just an instruction. It is an instruction plus material: documents to summarise, records to analyse, code to debug, a user's details to plan around. Typically that material arrives by interpolation — your code substitutes a variable into a template string. The result, from CLD's point of view, is one long stream of text in which your instructions, the substituted data, and any further instructions are simply adjacent. Nothing marks where one kind of content stops and another starts.

When the interpolated material is short, the model can usually infer the boundaries from context. When it is long or heterogeneous, inference gets unreliable. CLD may treat part of the data as if it were an instruction, lose track of which values belong together, or struggle to tell whether a paragraph is something to analyse or something to obey. The fix is to make the boundaries explicit rather than leaving them to be guessed.

## A large-data example

Consider asking for a decision report on why a sales team's performance fell by thirty percent, where the prompt embeds many pages of sales records between the request and a list of analysis steps. Without delimiters, the prompt reads as: an opening request, then a wall of records, then numbered steps. The model must work out for itself that the wall of numbers is evidence to be examined, not instructions to follow, and that the steps after it are the method to apply.

Wrap the records in a tag pair and the structure becomes unambiguous:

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

Now the prompt has three visibly distinct regions — task, data, method — and the tag name itself announces what the middle region is. CLD no longer spends effort reconstructing the layout, and, just as importantly, neither does the next engineer who reads your template.

## A mixed-content example

The problem sharpens when a prompt mixes *different kinds* of content. Suppose you want CLD to debug a piece of code, and you supply both the code and the relevant documentation. Pasted one after another with no separation, the two blur together: where does the buggy code end and the reference material begin? Which text is the thing to fix, and which is the authority to fix it against? A human reader might sort it out from formatting cues; the model, reading a flat token stream, has a harder job, and mistakes here are not cosmetic — it might "correct" the documentation or quote your bug back as the recommended pattern.

Tagging each part resolves it completely:

```text
Debug the code below using the documentation provided.

<my_code>
{code}
</my_code>

<docs>
{documentation}
</docs>
```

Each region is labelled with its role. The instruction can now refer to those roles — "the code" versus "the documentation" — and the model can map the references onto the tagged regions without ambiguity. Whenever your prompt contains two or more kinds of material, or material plus instructions about that material, this separation is doing real work.

## Tag names are yours to invent

These are not official XML tags from a fixed vocabulary, and there is no schema to conform to. You invent names that describe your content, using ordinary XML syntax — an opening tag, the content, a matching closing tag. The name is part of the communication, so make it descriptive:

- `<sales_records>` says far more than a generic `<data>`.
- `<athlete_information>` tells CLD the enclosed values describe one person and belong together.
- `<my_code>` and `<docs>` distinguish two materials by their roles, not just their formats.

A good tag name answers the question "what is this, and what is it for?" before CLD reads a word of the content. Prefer specific nouns over generic ones, keep names consistent across prompts in the same application so conventions accumulate, and use the same names when your instructions refer to the sections — if the tag says `<sales_records>`, the instruction should say "the sales records", reinforcing the mapping.

Nesting is available when content has internal structure: an outer tag for a whole document, inner tags for its sections, for instance. Use it when the hierarchy is real and helps the model refer to parts precisely; avoid elaborate nesting that merely mirrors your data model for its own sake. The goal is legibility for the model, not formal correctness — although matching every opening tag with its closing tag is essential, since an unclosed tag reintroduces exactly the boundary ambiguity you were removing.

## When tagging earns its keep

Tags are most valuable when:

- **The prompt carries a lot of context or data.** Long interpolated material is where boundary inference fails first.
- **Different kinds of content are mixed** — code with documentation, data with instructions, examples with the real input.
- **You want content boundaries to be unmistakable**, for instance when the data itself contains imperative-sounding text that must not be obeyed as instructions.
- **Several variables are interpolated** into one template, and the model needs to keep each one's role straight.

That said, tags are cheap enough to use even for short content. A brief tagged block still acts as a clear delimiter and makes the prompt's structure obvious at a glance, to the model and to you. The main cost is a handful of tokens, which is negligible against the reliability gained. The cases where tags add little are single-sentence prompts with no interpolated material at all — there, there is nothing to delimit.

It is also worth being honest about magnitude: on a simple prompt, adding tags may not move an evaluation score dramatically, because the model was already inferring the boundaries correctly. The payoff grows with prompt complexity. Tags are best understood as insurance that scales — the more content and variety a prompt accumulates, the more they prevent the subtle misreadings that are hardest to debug after the fact.

## Applied to the meal plan

In the running example, the athlete's details are exactly the kind of grouped input that benefits. Instead of listing height, weight, goal, and restrictions as loose lines, wrap them as one labelled unit:

```text
<athlete_information>
Height: 188 cm
Weight: 82 kg
Goal: add lean muscle
Dietary restrictions: vegetarian
</athlete_information>

Generate a one-day meal plan for this athlete, following the guidelines.
```

The tag declares that these four values describe a single person and should be considered together — the calorie target depends on height, weight, and goal jointly, and the restriction constrains every meal. Grouping them under a descriptive name reinforces that joint reading, and it gives the instruction a clean referent: "this athlete" points at the tagged block. In the templated version, the values inside the tags are the interpolated variables, so the structure stays fixed while the data changes from case to case — which is precisely the production shape this technique is designed for.

## Key takeaways

- Interpolated prompts blend instructions and data into one text stream; without explicit boundaries, CLD must guess where each kind of content begins and ends.
- XML-style tags act as delimiters that mark those boundaries, separating task, data, method, code, documentation, and other regions.
- Tag names are invented by you — choose descriptive names like `<sales_records>` or `<athlete_information>` over generic ones, and refer to sections by those names in your instructions.
- Tagging matters most with large context, mixed content types, multiple interpolated variables, or data that could be mistaken for instructions; it is cheap enough to use for short content too.
- Always close your tags, and nest only when the hierarchy is genuinely useful.
- Expect modest score movement on simple prompts and growing value as complexity rises; tags are structural insurance, not a wording trick.

---

[← Previous: Being specific](../17-being-specific/README.md) · [Back to module index](../../README.md) · [Next: Providing examples](../19-providing-examples/README.md)
