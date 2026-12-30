# Lesson 23: Tool Functions

> **Source:** [Tool functions — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/tool-functions)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Define what a tool function is and where it runs.
- Write the project's first tool: getting the current date and time in a caller-chosen format.
- Apply the three best practices: descriptive names, input validation, meaningful error messages.
- Explain why error messages are part of the interface CLD programs against.

When you build with CLD, you will often need to give it live information, or let it trigger an action in your system. Tool functions are how you do that.

A tool function is a Python function you write. CLD asks for it when it needs data it does not have, your code runs it, and the result goes back into the conversation.

For this project you will build three tools: one that reports the current date and time, one that adds a duration to a date, and one that sets a reminder. You start here with the first of the three.

## What Are Tool Functions?

Look at what the function itself is: ordinary Python. It takes arguments, does some work, and returns a value. Nothing inside it is Al-specific.

What changes is who calls it. Instead of your code invoking it directly, CLD requests it by name and supplies the arguments. Your application executes it and returns the output.

Say a user asks what time it is. CLD recognizes it needs the current time, requests your datetime function, your server runs it, and CLD phrases the final answer around the returned string.

The function never knows an Al was involved. That is the point. Anything you can write as a function, you can offer as a tool: an API call, a database query, a calculation, a file operation, a notification.

Consider a weather tool as a second example. It would check that you gave it a location, raise a `ValueError` if that value is empty, call a weather API, and return the result. Notice the validation and the clear error. You will follow that pattern in every tool you write.

## Best Practices for Tool Functions

Keep three guidelines in mind as you write these functions. Each one exists because of who your caller is.

- **Use descriptive names.** Your function name and your parameter names should say exactly what they do and what they expect. CLD reads those names, through the schema you write next, to decide when to call the tool and what to pass. `get_current_datetime(date_format)` communicates. `run(x)` does not.
- **Validate inputs.** Check that required parameters are present and sane before you do any work. CLD usually passes sensible arguments, but usually is not a contract. Those arguments come from a model, and defensive validation is cheap.
- **Provide meaningful error messages.** This is the guideline that surprises people. When your function raises an error, CLD sees the message and can react to it, often by calling again with corrected parameters.

That third point deserves emphasis. CLD can learn from a failure you describe well.

If you return a clear message saying a location cannot be empty, CLD can retry with a proper location value. If you return an opaque exception, the turn simply ends.

Think of the error message as documentation delivered at the exact moment it is needed. It should name the offending parameter and say what shape you expected.

Write those messages the way you would write them for a junior developer integrating against your API. Functionally, that is who is reading them.

## Building Your First Tool Function

Now build the datetime tool. You accept a format string, so CLD can ask for the date in whatever shape the task needs:

```python
from datetime import datetime


def get_current_datetime(date_format: str = "%Y-%m-%d %H:%M:%S") -> str:
    """Return the current local date and time, formatted with strftime codes."""
    if not date_format:
        raise ValueError("date_format cannot be empty")
    return datetime.now().strftime(date_format)
```

Look at the default format first. `"%Y-%m-%d %H:%M:%S"` gives you output like `2026-03-15 14:30:45`: unambiguous, sortable, and easy for CLD to parse and reason about.

Defaults matter. CLD will often call the tool with no arguments at all and take what it gets, so make the no-argument result the most useful one.

Next, notice that the format is a parameter rather than something you hard-code. Different tasks want different shapes:

```python
get_current_datetime("%H:%M")       # "14:30" — just the time
get_current_datetime("%B %d, %Y")   # "March 15, 2026" — human-friendly
```

By letting CLD choose the format, you serve all of those cases with one function instead of several variants.

Notice, too, that you return a string. Tool results go back into the conversation as text CLD reads, so a clean formatted string is exactly right. Returning a raw `datetime` object would force serialization decisions on the calling code for no benefit.

One thing to think harder about in a real deployment: timezones. `datetime.now()` gives you the server's local time, and your users may be elsewhere.

For this project, server-local time is the working assumption. Carry into production the habit of deciding explicitly which clock your tool reports, ideally by accepting a timezone or returning an offset-aware timestamp.

## Input Validation

The check `if not date_format:` is one line, and it earns its place. Without it, an empty format string would produce an empty result: a silent, confusing failure.

CLD rarely makes that particular mistake. But when it does, your clear error message tells it what went wrong and how to fix it.

Trace the loop. CLD calls `get_current_datetime` with an empty `date_format`. Your function raises `ValueError("date_format cannot be empty")`. Your application catches it and returns it to CLD as an error result; you will see those mechanics in Lesson 26.

CLD reads the message, understands the problem, and retries with a real format string. The user sees a correct answer and never knows anything went wrong.

That pattern, fail clearly and let the model repair, is foundational in tool design. It only works if you write errors for the model: specific, in plain language, naming the parameter and the expected shape.

Apply the same thinking to richer tools. Your weather function rejects an empty location and says so. A reminder function should reject a time in the past and explain that reminders must be in the future, so CLD can ask the user to clarify or pick the next occurrence.

Every validation error you write well is a chance for the conversation to recover instead of collapse.

## Next Steps

This function is only the first step, and it is worth being clear about what it is not.

It contains no prompting and makes no model calls. It is deterministic application code.

Writing it also does not make it available to CLD. CLD cannot see your Python source. It learns about the tool only from the JSON schema you send with the request: the name, the description, and the argument definitions.

That schema is your next lesson, and it is where much of tool-use quality is decided. A perfect function behind a vague description gets called at the wrong times with the wrong arguments. A well-described tool gets used exactly as you intended.

After the schema, you integrate the tool into your chat system. The function itself is straightforward Python; the interesting part is connecting it properly to CLD's tool-calling system.

## Key takeaways

- A tool function is plain Python; CLD requests it, your server runs it, the result returns to the conversation.
- Name functions and parameters descriptively — CLD reads those names to decide how to call.
- Validate inputs and raise errors with clear, specific messages; CLD sees them and can retry with corrected arguments.
- `get_current_datetime(date_format)` with a sensible default and an empty-string guard is the project's first tool.
- The function is only half the tool; the schema that describes it to CLD comes next.

---

**Previous:** [Lesson 22: Project Overview](../22-project-overview/README.md) · **Next:** [Lesson 24: Tool Schemas](../24-tool-schemas/README.md) · [Back to Module 12 index](../../README.md)
