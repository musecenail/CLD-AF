# Tool Functions

> **Source:** [Tool functions on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/tool-functions) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Define a tool function: an ordinary Python function that your code runs when CLD asks for extra information or an action.
- Set up the lesson notebook, including the SDK version it requires.
- Apply the core best practices: descriptive names for functions and parameters, input validation, and error messages that CLD can learn from and retry against.
- Build and test the first tool of the reminder project, a function that returns the current date and time in a caller-chosen format.
- Understand what remains after the function exists: describing it to CLD with a schema and wiring it into the chat flow.

## Setup for the notebook

The hands-on work for this part of the course lives in a downloadable notebook. The lesson provides a `notebooks.zip` archive in its Downloads section; unzip it and place `001_tools.ipynb` in the same folder as your `.env` file, so the notebook can pick up your API key the same way earlier lessons did.

One version detail matters: the notebook expects an older release line of the Anthropic Python SDK. Install it, together with `python-dotenv`, from a notebook cell and then restart the kernel so the new packages are actually loaded:

```python
%pip install "anthropic<1" python-dotenv
```

## What a tool function is

Recall the loop from the introduction to tool use: CLD requests information, your server retrieves it, and the result goes back. The tool function is the piece of your code that does the retrieving. It is a plain Python function — nothing exotic, no special base class, no registration ceremony. When CLD decides it needs something to help the user, your application calls the corresponding function with the arguments CLD supplied, and whatever the function returns becomes the material sent back to CLD.

A concrete picture: the user asks what time it is. CLD cannot know, so it requests the date-and-time tool, your code runs that function, and the returned time string travels back to CLD, which phrases the answer. From the function's point of view, it was simply called with some arguments and returned a value, exactly like any other function in your program. All the Al-specific machinery lives around it — in how CLD is told the function exists, how its request is parsed, and how the result is packaged — not inside the function itself. That separation is what keeps tool code organised and testable: you can call the function directly in a notebook cell, check its output, and only then involve the model.

The reminder project needs three such functions — current date and time, adding a duration, and setting a reminder — and this lesson builds the first. A weather function serves as the running illustration of good practice along the way: it checks that a location was actually supplied, raises an error if not, and otherwise calls a weather API and returns the result as JSON. Even in that sketch, the shape is the same as the clock function: validate, do the real work, return something CLD can use.

## Best practices that matter because CLD is the caller

Writing a function for a human programmer and writing one for a model to call are mostly the same discipline, with a few emphases that become critical when the caller is CLD.

**Use descriptive names.** The function name and every parameter name should say plainly what they mean. This is not just readability for the next developer. The names are part of what CLD sees when deciding whether and how to call the tool, so a clear name is effectively documentation the model reads at decision time. A parameter called `date_format` tells CLD what to put there; a parameter called `fmt` or `x` invites guessing.

**Validate inputs.** Check that required parameters are present and sane before doing any work, and raise an error when they are not. CLD will usually supply reasonable arguments, but "usually" is doing a lot of work in that sentence. Validation is your guarantee that a malformed request fails loudly and immediately instead of producing a quietly wrong result — a reminder set for the wrong day because an empty or nonsensical value slipped through. Treat tool arguments the way you would treat any untrusted input at a system boundary, because that is what they are.

**Make error messages meaningful.** This is the practice that surprises people. When your function raises an error, the error message can be shown to CLD, and CLD can respond by trying again with corrected parameters. So the message is not only a debugging aid for you; it is feedback to the model. A message that names the problem precisely — for example, that a location value cannot be empty — gives CLD what it needs to fix the call. A vague failure gives it nothing to work with, and it may repeat the same mistake or give up. Write error messages as if a capable colleague will read them and retry, because that is roughly what happens.

Together these practices turn the tool function into a small, well-defended unit: clearly named so CLD calls it correctly, guarded so bad input cannot cause harm, and communicative when something is wrong so the conversation can recover instead of breaking.

## Building the current date and time tool

The first tool returns the current date and time, formatted according to a format string the caller provides. Letting the caller choose the format makes the tool flexible: sometimes CLD needs a full timestamp to compute from, and sometimes it only needs the hour and minute to answer a question. Rather than building several narrow tools, one tool with a format parameter covers both.

An equivalent implementation in your own code looks like this:

```python
from datetime import datetime


def get_current_datetime(date_format="%Y-%m-%d %H:%M:%S"):
    if not date_format:
        raise ValueError("date_format cannot be empty")
    return datetime.now().strftime(date_format)
```

Walk through it piece by piece. The function imports `datetime` from Python's standard library. Its single parameter, `date_format`, has a default value that produces a full timestamp: four-digit year, month, and day, followed by hour, minute, and second. Because there is a default, the tool can be called with no argument at all and still return something useful — a sensible design for a parameter CLD might reasonably omit. The first thing the body does is validate: if the format is empty, raise a `ValueError` whose message names the parameter and the problem. Only after that check does it read the current moment with `datetime.now()` and render it with `strftime`, which interprets the percent codes in the format string.

Test the function directly before involving CLD at all. With no argument, it returns a full timestamp in the default layout, something like a date followed by a 24-hour time. With a shorter format such as `"%H:%M"`, it returns just the hour and minute. Trying a couple of formats confirms both that the default works and that the parameter genuinely controls the output — the two behaviours CLD will rely on.

The validation check deserves a second look, because in this particular function an empty format is unlikely: CLD has little reason to pass an empty string. The check is there to establish the pattern while the stakes are low. In later tools, where arguments come from parsing a user's words and mistakes are more plausible, the same pattern — validate early, raise with a clear message — is what lets CLD notice the problem and correct itself. Habits formed on the simple tool carry over to the consequential ones.

## Where this leaves us

A function alone does nothing for CLD, because CLD does not know it exists. It cannot see your Python code, your function signatures, or your docstrings unless you describe them in a form the API accepts. So creating the function is step one of three: next comes a JSON schema that describes the function to CLD — its name, its purpose, and its arguments — and after that, integrating both into the chat system so requests and results flow correctly.

## Key takeaways

- A tool function is an ordinary Python function your application executes when CLD requests extra information or an action; the Al machinery surrounds it rather than living inside it.
- The lesson notebook is `001_tools.ipynb` from `notebooks.zip`, placed beside your `.env` file, and it needs an older SDK line installed with `%pip install "anthropic<1" python-dotenv`, followed by a kernel restart.
- Name functions and parameters descriptively, because those names are part of what CLD reads when deciding how to call the tool.
- Validate inputs and raise errors for empty or invalid values, treating tool arguments as untrusted input at a system boundary.
- Write meaningful error messages: CLD can see them and may retry the call with corrected parameters, so the message is feedback, not just a log line.
- The first tool, `get_current_datetime`, takes an optional `strftime` format with a full-timestamp default, validates it, and returns the formatted current time; test it directly with a few formats before wiring it to CLD.
- The function is only the capability — a JSON schema must still describe it to CLD, and the chat flow must carry requests and results.

---

[← Previous: Project overview](../21-project-overview/README.md) · [Back to module index](../../README.md) · [Next: Tool schemas](../23-tool-schemas/README.md)
