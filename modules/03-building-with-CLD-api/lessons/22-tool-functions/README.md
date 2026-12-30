# Tool Functions

> **Source:** [Tool functions on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/tool-functions) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Define a tool function: an ordinary Python function that your code runs when CLD asks for extra information or an action.
- Set up the lesson notebook, including the SDK version it requires.
- Apply the core best practices: descriptive names for functions and parameters, input validation, and error messages that CLD can learn from and retry against.
- Build and test the first tool of the reminder project, a function that returns the current date and time in a caller-chosen format.
- Understand what remains after the function exists: describing it to CLD with a schema and wiring it into the chat flow.

Before you write any code, get the notebook ready. Download `notebooks.zip` from the Downloads section at the end of this lesson and unzip it.

Put `001_tools.ipynb` in the same folder as your `.env` file. That way the notebook picks up your API key the same way your earlier lessons did.

One version detail matters. The notebook expects an older release line of the Anthropic Python SDK, so install that version together with `python-dotenv`:

```python
%pip install "anthropic<1" python-dotenv
```

Run that in a new cell, then restart the notebook's kernel. Restarting is what makes the newly installed packages actually load.

Now think about why you're here. When you build Al applications with CLD, you often need to give it things it doesn't have on its own.

Sometimes that's live information, like the current time. Sometimes it's the ability to perform an action in your system, like setting a reminder.

Tool functions are how you provide both. They're Python functions that CLD can ask you to run when it needs extra data to help a user.

You already know the three tools this project needs: getting the current date and time, adding a duration to a date, and setting a reminder.

You'll start with the first one. It's the simplest, so you can focus on the pattern itself.

## What Are Tool Functions?

A tool function is a plain Python function. There's no special base class and no registration ceremony.

Your code executes it when CLD decides it needs extra information to help a user. CLD supplies the arguments, your function runs, and whatever it returns becomes the material you send back.

Take a simple example. A user asks what time it is right now.

CLD can't know that from its own knowledge, so it requests your date and time tool. Your code runs the function, the time string travels back, and CLD phrases the answer.

From the function's point of view, nothing unusual happened. It was called with some arguments and it returned a value, exactly like any other function in your program.

All the Al-specific machinery lives around the function, not inside it. Telling CLD the function exists, reading its request, and packaging the result are separate concerns you'll handle in the next lessons.

Look at a weather tool to see the shape. It takes a location, checks that the location was actually supplied, and raises an error if it wasn't.

If the input is fine, it calls a weather API and returns the result as JSON. Validate, do the real work, return something CLD can use.

## Best Practices for Tool Functions

Writing a function for CLD to call is mostly the same discipline as writing one for a human programmer. A few emphases become critical when the caller is a model, so follow these guidelines.

- **Use descriptive names.** Your function name and every parameter name should say plainly what they mean.

This isn't just readability for the next developer. Those names are part of what CLD sees when it decides whether and how to call your tool.

A parameter called `date_format` tells CLD what to put there. A parameter called `fmt` or `x` invites guessing, and guessing is what you're trying to design out.

- **Validate inputs.** Check that required parameters are present and sane before you do any work, and raise an error when they aren't.

CLD will usually supply reasonable arguments. But "usually" is doing a lot of work in that sentence.

Validation is your guarantee that a malformed request fails loudly and immediately. Without it, a bad value can slip through and produce a quietly wrong result, like a reminder set for the wrong day.

Treat tool arguments the way you'd treat any untrusted input at a system boundary. That's what they are.

- **Provide meaningful error messages.** This is the practice that surprises people, so slow down on it.

When your function raises an error, that message can be shown to CLD. CLD can then try again with corrected parameters.

So your error message isn't only a debugging aid for you. It's feedback to the model, written for a reader who will act on it.

Say the weather function raises an error because the location is empty. A message that names that problem precisely gives CLD what it needs to fix the call and supply a proper location.

A vague failure gives it nothing to work with. It may repeat the same mistake, or give up entirely.

## Building Your First Tool Function

Now build the first tool. It returns the current date and time, formatted according to a format string the caller provides.

Letting the caller choose the format keeps one tool flexible. Sometimes CLD needs a full timestamp to compute from. Sometimes it only needs the hour and minute to answer a question.

Rather than building several narrow tools, you build one tool with a format parameter and let it cover both cases. Here's an equivalent implementation:

```python
from datetime import datetime


def get_current_datetime(date_format="%Y-%m-%d %H:%M:%S"):
    if not date_format:
        raise ValueError("date_format cannot be empty")
    return datetime.now().strftime(date_format)
```

Walk through it piece by piece. You import `datetime` from Python's standard library.

Your single parameter, `date_format`, has a default value. That default produces a full timestamp: four-digit year, month, and day, then hour, minute, and second.

Because there's a default, the tool works even when it's called with no argument at all. That's a sensible design for a parameter CLD might reasonably leave out.

The first thing your function body does is validate. If the format is empty, you raise a `ValueError` whose message names the parameter and the problem.

Only after that check do you read the current moment with `datetime.now()`. Then `strftime` renders it, interpreting the percent codes in the format string.

Test the function directly before you involve CLD at all. With no argument, you get the default layout, a date followed by a 24-hour time:

```python
get_current_datetime()
# e.g. "2026-12-30 14:30:25"

get_current_datetime("%H:%M")
# e.g. "14:30"
```

Give the validation check a second look, because in this function an empty format is unlikely. CLD has little reason to pass an empty string.

The check is there to establish the pattern while the stakes are low. In later tools, arguments come from parsing a user's words, and mistakes are more plausible.

There, the same pattern — validate early, raise with a clear message — is what lets CLD notice the problem and correct itself. Habits you form on the simple tool carry over to the consequential ones.

## Next Steps

Creating the function is only the first step. On its own, it does nothing for CLD, because CLD doesn't know it exists.

CLD can't see your Python code, your function signatures, or your docstrings. You have to describe the function in a form the API accepts.

So next you'll write a JSON schema that describes the function to CLD: its name, its purpose, and its arguments. After that, you'll integrate both pieces into your chat system so requests and results flow correctly.

## Downloads

- **Notebooks (`notebooks.zip`)** — includes `001_tools.ipynb`, the notebook for this lesson.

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
