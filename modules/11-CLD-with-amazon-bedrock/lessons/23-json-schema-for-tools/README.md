# Lesson 23: JSON schema for tools

**Source:** [JSON schema for tools — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/json-schema-for-tools)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain the two parts of a Bedrock tool specification and what each is for.
- Draft a schema from sample argument data, then refine it by hand.
- Write tool and parameter descriptions that help CLD choose and call correctly.
- Assemble the complete `toolSpec` for the datetime tool.

Your tool function exists, but CLD does not know about it. Now you write the JSON schema that introduces them. The configuration can look intimidating at first; once you understand the process, you will find it straightforward.

## Understanding JSON Schema

JSON Schema was not invented for Al tools. It has been around for years as a standard way to describe and validate JSON data, which means your skills transfer: schemas you write for tools resemble schemas you would write for APIs, configs, and message formats.

On Bedrock's Converse API, each tool is a `toolSpec` with two regions, and your schema is a contract with two audiences at once:

- **Name and description** at the top. This is the decision layer: CLD reads it to judge whether this tool fits your user's request and when to use it.
- **`inputSchema`** below. This is the argument layer: a JSON Schema describing each parameter's type, meaning, and whether it is required. The Bedrock API also validates the shape of CLD's call against it.

Weakness in either region causes a characteristic failure. Write a vague description and CLD overlooks the tool, or picks it at the wrong time. Write a sloppy input schema and CLD calls it with malformed arguments. Both are fixable in text, without touching your function.

## Creating a JSON Schema: Step-by-Step

Do not write schemas from a blank page — that is where errors creep in. Instead, start from data and work through four steps.

### Step 1: Write a Dictionary with Sample Data

Take your function signature and write a dictionary of plausible argument values. For a function like this:

```python
def process_data(ids, profile, primary_id, value):
    pass
```

your sample might look like:

```python
sample = {
    "ids": [1, 2, 3],
    "profile": {"active": True},
    "primary_id": "abc",
    "value": 20,
}
```

Sample data forces you to confront the real shapes: which arguments are lists, which are nested objects, which are numbers rather than numeric strings. Many schema bugs are really unexamined assumptions about shape, and the sample makes them visible.

### Step 2: Convert to JSON

Translate your dictionary into JSON. The visible change is small — Python `True` becomes JSON `true`, and quotes become double — but the step matters because JSON is the medium your schema describes. Thinking in JSON keeps Python-isms from leaking into the schema.

### Step 3: Use an Online Converter

Search for a JSON-to-JSON-Schema converter and use one of the many free tools. Paste in your JSON and let it generate a first-draft schema. Treat the output as scaffolding, not truth: converters infer from one sample, so they guess that a list of one integer is a list of integers (probably right) and that a field present in the sample is required (maybe wrong). Remove any `$schema` declaration from the output; Bedrock does not need it.

### Step 4: Add Descriptions

This is the most important step, and the one no converter can do for you. Generated schemas know types; they do not know meaning. Add a `description` to the tool and to every property, explaining exactly what each argument does and how to use it. Reliability is won here, so spend your time here.

## Writing Good Descriptions

For your tool description, cover three things in about three to four sentences:

1. **What it does.** The capability, plainly stated.
2. **When to use it.** The trigger conditions, including near-miss cases where a different tool fits better.
3. **What it returns.** The shape and meaning of the output, so CLD can plan what to do with it.

For each parameter, be more detailed than feels necessary: what it represents, its format, its units, an example of a valid value, and what happens if it is omitted. Picture a weather tool's `location` description saying it expects a city with state or country — "London, UK". That one example prevents a whole class of ambiguous calls, and the description as a whole tells CLD what the tool does, when to reach for it, and what data comes back.

If you get stuck, take the pragmatic shortcut: paste your function into CLD and ask it to draft the descriptions, then edit the draft. CLD is good at articulating what a function does. Your job is to check the draft against reality and sharpen the when-to-use guidance, which only you know.

## Putting It All Together

Your final schema is a `toolSpec` holding the name, the description, and an `inputSchema` with the detailed argument specifications. Here is the complete specification for the previous lesson's function, in Bedrock Converse format:

```python
get_current_datetime_schema = {
    "toolSpec": {
        "name": "get_current_datetime",
        "description": (
            "Report the current date and time. Reach for it whenever you need "
            "today's date or the present time, including as the anchor "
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

Read it the way CLD will. The name matches your function. The description says what the tool does, when to use it — including the relative-date case, which is exactly your reminder scenario — and what comes back. The single property is typed, described, and, importantly, not in a `required` list, because your function has a default. Required-ness in the schema must mirror required-ness in the function; a mismatch in either direction causes failed or nonsensical calls.

Notice the nesting: `toolSpec` wraps `inputSchema`, which wraps a `json` key holding the actual JSON Schema. That extra layer is Bedrock Converse's envelope, and forgetting it is a common first error. When you later meet the native Anthropic Messages format (through InvokeModel), you will see the same information arranged differently — `name`, `description`, and `input_schema` at the top level — but the content discipline is identical.

Keep a few hygiene rules as you write schemas of your own:

- **Mirror the function.** Names, parameters, defaults, and required fields must match your Python signature exactly.
- **Constrain what you can.** Enums for fixed choices, numeric ranges, string patterns. Every constraint prevents a malformed call — but only add constraints that are truly always valid.
- **Describe return values in the tool description.** CLD plans multi-step work around what tools return; undocumented returns force it to improvise.
- **Version schema and function together.** Change one, review the other, in the same commit.

Your schema acts as a contract between your code and CLD: when CLD decides to use your tool, it knows exactly what information to provide and in what format. That clear communication is what makes tool use reliable.

## Key takeaways

- The schema is a contract: description for CLD's decision, `inputSchema` for its arguments.
- Draft from sample data, generate scaffolding, then hand-write descriptions.
- Tool descriptions: what it does, when to use it, what it returns — three to four sentences.
- Parameter descriptions carry format, units, and examples; required-ness mirrors the function.
- Bedrock wraps the schema as `toolSpec` → `inputSchema` → `json`.

---

[← Previous: Tool functions](../22-tool-functions/README.md) · [Module index](../../README.md) · [Next: Handling tool use responses →](../24-handling-tool-use-responses/README.md)
