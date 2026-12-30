# Lesson 22: Tool functions

**Source:** [Tool functions — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/tool-functions)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Decompose a user request into the tools it actually requires.
- Write tool functions as plain, well-named, validating Python functions.
- Return errors CLD can act on instead of failing silently.
- Build the first tool of the reminder project: current date and time.

## Start from the request, find the gaps

Tool design starts with a concrete request and an honest inventory of what CLD cannot do alone. Take the section's project: "Set a reminder for my doctor's appointment. It's a week from Thursday." Sounds simple; unpack it and three gaps appear:

1. **CLD may know today's date but not the exact current time.** "A week from Thursday" is anchored to now, and now is precisely what a trained model cannot know.
2. **Date arithmetic is unreliable in-model.** Adding durations — especially across month boundaries, or far into the future — is exactly the kind of mechanical computation language models fumble.
3. **CLD has no way to set a reminder.** There is no reminder system inside the model; recording one is an action in your world.

Each gap becomes a tool:

| Tool | Gap it fills |
|------|--------------|
| `get_current_datetime` | CLD needs the actual current date and time |
| `add_duration_to_datetime` | Date addition should be computed, not guessed |
| `set_reminder` | Recording a reminder is a side effect only your server can perform |

This decomposition habit generalizes. For any feature, ask: what does the model not know (live data), what does it compute unreliably (arithmetic, sorting, exact string work), and what can it not affect (writes, sends, bookings)? Those three questions sketch your tool list. Prefer several small, single-purpose tools over one mega-tool: CLD chooses among them more reliably, each is easier to validate, and failures localize to one capability.

## Tool functions are just functions

A tool function is ordinary Python that your server runs when CLD requests it. No framework, no registration ceremony — the connection to CLD is made later, through the schema. That ordinariness is a feature: you can unit-test tool functions without any model in the loop, and you should.

Three practices separate tool functions that work well with a model caller from functions written only for human callers:

### Name arguments descriptively

Parameter names become part of the contract CLD sees. `date_format` communicates; `fmt` or `x` forces CLD to guess, and guesses become malformed calls. The same applies to the function name itself: `get_current_datetime` says what it returns; `get_dt` does not. Write names as if the only documentation CLD gets is the name plus your schema description — because that is close to true.

### Validate inputs and raise on failure

CLD generates arguments probabilistically. Most will be well-formed; some will not. Your function is the last line of defense, so validate: check for empty strings, out-of-range numbers, unknown enum values, malformed dates. When validation fails, raise an error with a message that says what was wrong and what would be acceptable.

```python
def get_weather(location: str) -> dict:
    if not location or not location.strip():
        raise ValueError("location must be a non-empty city name, e.g. 'London, UK'")
    # ... call the weather service and return its JSON
```

### Return meaningful errors

Here is the part that surprises people: an error returned to CLD is not a dead end. When your server reports a tool error with a clear message, CLD typically reads it, adjusts its arguments, and tries again. A vague error ("failed") gives it nothing to adjust with; a specific one ("location must include a country code") makes the retry likely to succeed. Design error messages as instructions for the retry.

The flip side: never return a fake success. If the weather service is down, say so in the error. CLD will relay uncertainty to the user, which is correct behavior. A fabricated fallback value teaches the system to lie fluently.

## The first tool: current datetime

The simplest tool in the project takes an optional format string and returns the current timestamp:

```python
from datetime import datetime, timedelta

def get_current_datetime(date_format: str = "%Y-%m-%d %H:%M:%S") -> str:
    """Return the current local date and time, formatted with strftime."""
    return datetime.now().strftime(date_format)
```

Small as it is, it models the principles: a descriptive name, a well-named parameter, a sensible default so CLD can call it with no arguments, and a return value that is exactly what the name promises. Defaults matter in tool design — every required argument is a chance for CLD to invent a value it did not need to invent. Require only what the function truly cannot proceed without.

One caution the lesson surfaces: a format string is a tiny language, and garbage in produces garbage out — pass a nonsense format and `strftime` happily returns the nonsense. That is acceptable here because the output is still visible and harmless, but it illustrates why validation belongs in the function: CLD cannot be trusted to only send sane formats, so if sanity matters, check for it.

Timezone awareness is the production-grade version of this tool. `datetime.now()` returns server-local time, which may not be the user's timezone. A real reminder system would accept a timezone argument or work in UTC and convert at the edges. The course keeps it simple; your applications should not.

## Where the schema fits

A function alone is invisible to CLD. The next lesson writes the JSON schema that describes this function — its name, when to use it, what it returns, and what `date_format` means. Keep the two artifacts side by side in your code and update them together; a schema that drifts from its function is a bug generator.

Schema descriptions follow their own best practices, previewed here and detailed next lesson: explain what the tool does, when to use it, and what it returns, in roughly three to four sentences, with detailed per-parameter descriptions. Think of the description as the tool's advertisement to a busy decision-maker. CLD chooses tools by reading descriptions, so a vague one loses to a clear one even if the underlying function is better.

## Setting up the Bedrock helpers

The project code builds on the course's standard helpers: a boto3 client for `bedrock-runtime`, message-appending functions, and a `chat` wrapper around the Converse API. If you are following along in your own codebase, establish those first and keep them stable — the tool machinery in the next lessons plugs into `chat` by adding a `tools` parameter, and churn in the helpers makes every later step harder to debug.

## Key takeaways

- Decompose requests by gaps: what CLD does not know, computes unreliably, or cannot affect.
- Prefer small single-purpose tools; three tools beat one mega-tool.
- Tool functions are plain Python — test them without the model.
- Descriptive names, sensible defaults, strict validation.
- Errors are instructions for CLD's retry; make them specific, and never fake success.

---

[← Previous: Introducing tool use](../21-introducing-tool-use/README.md) · [Module index](../../README.md) · [Next: JSON schema for tools →](../23-json-schema-for-tools/README.md)
