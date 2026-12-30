# Lesson 22: Tool functions

**Source:** [Tool functions — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/tool-functions)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Decompose a user request into the tools it actually requires.
- Write tool functions as plain, well-named, validating Python functions.
- Return errors CLD can act on instead of failing silently.
- Build the first tool of the reminder project: current date and time.

Start with a request that sounds easy and watch it come apart. Your user wants CLD to set reminders for future dates — say, a doctor's appointment a week from Thursday. Try to satisfy that with the model alone and you quickly find three things CLD cannot reliably do for you. In this lesson you turn each of those gaps into a tool, and you write the first one.

## Why This Is Challenging

Unpack the reminder request and the gaps show up one by one:

- **CLD may know today's date, but not the exact current time.** "A week from Thursday" is anchored to now, and now is precisely what a trained model cannot know.
- **Date arithmetic is unreliable in-model.** Adding durations — especially across month boundaries, or far into the future — is exactly the kind of mechanical computation language models fumble.
- **CLD has no way to set a reminder.** There is no reminder system inside the model; recording one is an action in your world.

That inventory is the habit you want. For any feature you build, ask what the model does not know (live data), what it computes unreliably (arithmetic, sorting, exact string work), and what it cannot affect (writes, sends, bookings). Those three questions sketch your tool list.

## The Tools You Need

Each gap you just found becomes one dedicated tool:

| Tool | Gap it fills |
|------|--------------|
| `get_current_datetime` | CLD needs the actual current date and time |
| `add_duration_to_datetime` | Date addition should be computed, not guessed |
| `set_reminder` | Recording a reminder is a side effect only your server can perform |

Prefer several small, single-purpose tools like these over one mega-tool. CLD chooses among them more reliably, you can validate each one on its own, and when something fails, the failure localizes to a single capability.

## How Tool Functions Work

Remember the flow from the last lesson. You write functions CLD can ask for when it needs more information; when CLD asks, your server runs the function and hands the result back so CLD can shape its response. Building that means writing the tool function, creating a JSON schema specification, calling CLD with that schema, running the tool when CLD requests it, and providing the results back.

Before you write your first one, set up the helpers this project builds on: a boto3 client for `bedrock-runtime`, message-appending functions, and a `chat` wrapper around the Converse API. If you are following along in your own codebase, establish those first and keep them stable. The tool machinery in the next lessons plugs into `chat` by adding a `tools` parameter, and churn in the helpers makes every later step harder to debug.

## Writing Tool Functions

A tool function is ordinary Python that your server runs when CLD requests it. No framework, no registration ceremony — you connect it to CLD later, through the schema. That ordinariness works in your favor: you can unit-test tool functions with no model in the loop, and you should.

### Best Practices

Three practices separate functions that work well with a model caller from functions written only for human callers.

**Use well-named, descriptive arguments.** Parameter names become part of the contract CLD sees. `date_format` communicates; `fmt` or `x` forces CLD to guess, and guesses become malformed calls. The same goes for the function name: `get_current_datetime` says what it returns, `get_dt` does not. Write names as if the only documentation CLD gets is the name plus your schema description — because that is close to true.

**Validate the inputs, and raise an error when they fail.** CLD generates arguments probabilistically. Most will be well-formed; some will not. Your function is the last line of defense, so check for empty strings, out-of-range numbers, unknown enum values, and malformed dates. When validation fails, raise an error whose message says what was wrong and what would be acceptable:

```python
def get_weather(location: str) -> dict:
    if not location or not location.strip():
        raise ValueError("location must be a non-empty city name, e.g. 'London, UK'")
    # ... call the weather service and return its JSON
```

**Return meaningful errors.** Here is the part that surprises people: an error you send back to CLD is not a dead end. Give CLD a clear message and it will typically read it, adjust its arguments, and try calling your function a second time. A vague error ("failed") gives it nothing to adjust with; a specific one ("location must include a country code") makes the retry likely to succeed. Design your error messages as instructions for that retry.

And never return a fake success. If the weather service is down, say so in the error. CLD will relay the uncertainty to your user, which is the correct behavior. A fabricated fallback value teaches your system to lie fluently.

## Creating Your First Tool

Start with the simplest tool in the project. It takes an optional format string and returns the current timestamp:

```python
from datetime import datetime, timedelta

def get_current_datetime(date_format: str = "%Y-%m-%d %H:%M:%S") -> str:
    """Return the current local date and time, formatted with strftime."""
    return datetime.now().strftime(date_format)
```

Small as it is, it models the principles: a descriptive name, a well-named parameter, a sensible default so CLD can call it with no arguments, and a return value that is exactly what the name promises. Defaults matter in tool design — every required argument is a chance for CLD to invent a value it did not need to invent. Require only what your function truly cannot proceed without.

Watch one caution as you try it: a format string is a tiny language, and garbage in produces garbage out. Pass a nonsense format and `strftime` happily returns the nonsense. That is acceptable here because the output stays visible and harmless, but it shows you why validation belongs in the function. You cannot trust CLD to send only sane formats, so if sanity matters, check for it.

Timezone awareness is the production-grade version of this tool. `datetime.now()` returns server-local time, which may not be your user's timezone. A real reminder system would accept a timezone argument, or work in UTC and convert at the edges. The course keeps it simple; your applications should not.

## JSON Schema Specification

A function on its own is invisible to CLD. In the next lesson you write the JSON schema that describes this function — its name, when to use it, what it returns, and what `date_format` means. That schema tells CLD what arguments your function requires and helps it understand when and how to use the tool. Keep the two artifacts side by side in your code and update them together; a schema that drifts from its function is a bug generator.

JSON Schema is not just an Al concept, either. It is a long-standing standard for data validation across many programming contexts, so the skills transfer, and plenty of online tools will help you generate schemas.

### Schema Best Practices

- Explain what the tool does, when to use it, and what it returns.
- Aim for three to four sentences in your descriptions.
- Provide detailed descriptions for parameters.

Think of the description as your tool's advertisement to a busy decision-maker. CLD chooses tools by reading descriptions, so a vague one loses to a clear one even when the underlying function is better. With your function written and its schema defined, you are ready to integrate it with CLD and start building interactions that handle real tasks like setting reminders.

## Key takeaways

- Decompose requests by gaps: what CLD does not know, computes unreliably, or cannot affect.
- Prefer small single-purpose tools; three tools beat one mega-tool.
- Tool functions are plain Python — test them without the model.
- Descriptive names, sensible defaults, strict validation.
- Errors are instructions for CLD's retry; make them specific, and never fake success.

---

[← Previous: Introducing tool use](../21-introducing-tool-use/README.md) · [Module index](../../README.md) · [Next: JSON schema for tools →](../23-json-schema-for-tools/README.md)
