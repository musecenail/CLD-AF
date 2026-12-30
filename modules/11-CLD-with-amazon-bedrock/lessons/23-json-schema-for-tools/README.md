# Lesson 23: JSON schema for tools

**Source:** [JSON schema for tools — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/json-schema-for-tools)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain the two parts of a Bedrock tool specification and what each is for.
- Draft a schema from sample argument data, then refine it by hand.
- Write tool and parameter descriptions that help CLD choose and call correctly.
- Assemble the complete `toolSpec` for the datetime tool.

## The contract between your code and CLD

Your tool function exists; CLD does not know about it. The JSON schema is how you introduce them. It is a contract with two audiences at once: CLD reads it to decide whether to call the tool and how to fill in arguments, and the Bedrock API validates the call's shape against it. JSON Schema itself is not an Al invention — it is a long-standing standard for describing and validating JSON data — which means the skills transfer: schemas you write for tools resemble schemas you would write for APIs, configs, and message formats.

On Bedrock's Converse API, each tool is a `toolSpec` with two regions:

- **Name and description** at the top. This is the decision layer: CLD reads it to judge whether this tool fits the user's request.
- **`inputSchema`** below. This is the argument layer: a JSON Schema describing each parameter's type, meaning, and whether it is required.

Weakness in either region causes a characteristic failure. A vague description means CLD overlooks the tool or picks it at the wrong time. A sloppy input schema means CLD calls it with malformed arguments. Both are fixable in text, without touching your function.

## A practical drafting workflow

Writing schemas from a blank page is error-prone. The course teaches a four-step drafting process that starts from data instead of syntax.

### Step 1: Sample arguments as a dictionary

Take your function signature and write a dictionary of plausible argument values:

```python
sample = {
    "ids": [1, 2, 3],
    "profile": {"active": True},
    "primary_id": "abc",
    "value": 20,
}
```

Sample data forces you to confront the real shapes: which arguments are lists, which are nested objects, which are numbers versus numeric strings. Many schema bugs are really unexamined assumptions about shape, and the sample makes them visible.

### Step 2: Convert to JSON

Translate the dictionary to JSON. The visible change is small — Python `True` becomes JSON `true`, quotes become double — but the step matters because JSON is the medium the schema describes. Thinking in JSON prevents Python-isms from leaking into your schema.

### Step 3: Generate a first-draft schema

Feed the JSON to a JSON-to-JSON-Schema converter (many free ones exist) and let it infer types and structure. Treat the output as scaffolding, not truth: converters infer from one sample, so they guess that a list of one integer is a list of integers (probably right) and that a field present in the sample is required (maybe wrong). Remove any `$schema` declaration from the output; Bedrock does not need it.

### Step 4: Add descriptions — the step that actually matters

Generated schemas know types; they do not know meaning. Adding a `description` to the tool and to every property is where reliability is won. This is the step to spend time on, and the one no converter can do for you.

## Writing descriptions CLD can act on

For the tool description, cover three things in about three to four sentences:

1. **What it does.** The capability, plainly stated.
2. **When to use it.** The trigger conditions, including near-miss cases where a different tool fits better.
3. **What it returns.** Shape and meaning of the output, so CLD can plan what to do with it.

For each parameter, be more detailed than feels necessary: what it represents, its format, its units, an example of a valid value, and what happens if it is omitted. A weather tool's `location` description, for instance, should say it expects a city with state or country — "London, UK" — because that one example prevents a whole class of ambiguous calls.

If you get stuck, the course suggests a pragmatic shortcut: paste your function into CLD and ask it to draft the descriptions, then edit the draft. The model is good at articulating what a function does; your job is to check the draft against reality and sharpen the when-to-use guidance, which only you know.

## The datetime tool, fully specified

Here is the complete specification for the previous lesson's function, in Bedrock Converse format:

```python
get_current_datetime_schema = {
    "toolSpec": {
        "name": "get_current_datetime",
        "description": (
            "Gets the current date and time. Use it whenever you need to know "
            "today's date or what time it is right now, including as the anchor "
            "for relative dates like 'next Thursday'. Returns a formatted string."
        ),
        "inputSchema": {
            "json": {
                "type": "object",
                "properties": {
                    "date_format": {
                        "type": "string",
                        "description": (
                            "A Python strftime format string controlling how the "
                            "timestamp is rendered. Defaults to %Y-%m-%d %H:%M:%S "
                            "when omitted."
                        ),
                    }
                },
            }
        },
    }
}
```

Read it as CLD would. The name matches the function. The description says what, when (including the relative-date case, which is exactly the reminder scenario), and what comes back. The single property is typed, described, and — importantly — not in a `required` list, because the function has a default. Required-ness in the schema must mirror required-ness in the function; a mismatch in either direction causes failed or nonsensical calls.

Note the nesting: `toolSpec` wraps `inputSchema`, which wraps a `json` key holding the actual JSON Schema. That extra layer is Bedrock Converse's envelope, and forgetting it is a common first error. When you later meet the native Anthropic Messages format (through InvokeModel), the same information is arranged differently — `name`, `description`, and `input_schema` at the top level — but the content discipline is identical.

## Schema hygiene

- **Mirror the function.** Names, parameters, defaults, and required fields must match the Python signature exactly.
- **Constrain what you can.** Enums for fixed choices, numeric ranges, string patterns. Every constraint is a malformed call prevented — but only add constraints that are truly always valid.
- **Describe return values in the tool description.** CLD plans multi-step work around what tools return; undocumented returns force it to improvise.
- **Version schema and function together.** Change one, review the other, in the same commit.

## Key takeaways

- The schema is a contract: description for CLD's decision, `inputSchema` for its arguments.
- Draft from sample data, generate scaffolding, then hand-write descriptions.
- Tool descriptions: what it does, when to use it, what it returns — three to four sentences.
- Parameter descriptions carry format, units, and examples; required-ness mirrors the function.
- Bedrock wraps the schema as `toolSpec` → `inputSchema` → `json`.

---

[← Previous: Tool functions](../22-tool-functions/README.md) · [Module index](../../README.md) · [Next: Handling tool use responses →](../24-handling-tool-use-responses/README.md)
