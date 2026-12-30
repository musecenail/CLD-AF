# Lesson 28: Adding multiple tools

**Source:** [Adding multiple tools — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/adding-multiple-tools)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Add the remaining reminder tools: date arithmetic and reminder creation.
- Wire new tools into the schema list and the dispatcher — the only two touch points.
- Watch CLD chain dependent tool calls to complete a multi-step request.
- Recognize why the loop from Lesson 27 needs no changes.

## Completing the reminder project

Lesson 22 decomposed "set a reminder for my doctor's appointment a week from Thursday" into three tools. One is built and working end to end. This lesson adds the other two:

- **`add_duration_to_datetime`** — date arithmetic: given a starting datetime, a duration, and a unit, return the resulting datetime. This exists because calendar math is mechanical computation CLD should not improvise.
- **`set_reminder`** — the side effect: record a reminder with its content and target datetime. In the course it prints; in your system it would write to a database, enqueue a job, or call a scheduling service.

In the course notebook, both functions and their schemas are provided pre-built to save time. Here they are written out so the pattern is visible. First the functions:

```python
from datetime import datetime, timedelta

def add_duration_to_datetime(start_datetime: str, duration: int, unit: str) -> str:
    """Add a duration to an ISO datetime string and return the result."""
    start = datetime.fromisoformat(start_datetime)
    if unit == "seconds":
        delta = timedelta(seconds=duration)
    elif unit == "minutes":
        delta = timedelta(minutes=duration)
    elif unit == "hours":
        delta = timedelta(hours=duration)
    elif unit == "days":
        delta = timedelta(days=duration)
    elif unit == "weeks":
        delta = timedelta(weeks=duration)
    else:
        raise ValueError(
            f"Unsupported unit '{unit}'. Use seconds, minutes, hours, days, or weeks."
        )
    return (start + delta).isoformat()

def set_reminder(content: str, reminder_datetime: str) -> str:
    """Record a reminder. Replace the print with real persistence."""
    if not content.strip():
        raise ValueError("content must describe what to remind the user about")
    # Validate the datetime parses before accepting the reminder.
    datetime.fromisoformat(reminder_datetime)
    print(f"Reminder set: {content!r} at {reminder_datetime}")
    return f"Reminder '{content}' set for {reminder_datetime}"
```

Both follow Lesson 22's rules: descriptive names, validation with retry-friendly errors, honest return values. Note the unit handling: months and years are deliberately absent from this simple version because they are calendar-relative, not fixed durations — adding "one month" to January 31 is a policy decision, not arithmetic. If your application needs them, implement that policy explicitly (for example with `dateutil.relativedelta`) and say so in the schema.

Their schemas follow Lesson 23's discipline — what, when, returns, detailed parameters, required-ness mirroring the signatures:

```python
add_duration_to_datetime_schema = {
    "toolSpec": {
        "name": "add_duration_to_datetime",
        "description": (
            "Adds a duration to a starting datetime and returns the resulting "
            "datetime as an ISO string. Use it for any date arithmetic, such as "
            "computing a date some days or weeks from a known starting point, "
            "instead of calculating dates yourself."
        ),
        "inputSchema": {"json": {
            "type": "object",
            "properties": {
                "start_datetime": {
                    "type": "string",
                    "description": "Starting datetime in ISO format, e.g. 2025-04-03T12:54:00.",
                },
                "duration": {
                    "type": "integer",
                    "description": "How many units to add. May be negative to subtract.",
                },
                "unit": {
                    "type": "string",
                    "enum": ["seconds", "minutes", "hours", "days", "weeks"],
                    "description": "The unit of the duration.",
                },
            },
            "required": ["start_datetime", "duration", "unit"],
        }},
    }
}

set_reminder_schema = {
    "toolSpec": {
        "name": "set_reminder",
        "description": (
            "Creates a reminder for the user at a specific datetime. Use it once "
            "you know both what to remind them about and the exact datetime. "
            "Returns a confirmation string."
        ),
        "inputSchema": {"json": {
            "type": "object",
            "properties": {
                "content": {
                    "type": "string",
                    "description": "What the reminder should say, e.g. 'Go to the doctor appointment'.",
                },
                "reminder_datetime": {
                    "type": "string",
                    "description": "When to remind, in ISO format, e.g. 2025-07-12T00:00:00.",
                },
            },
            "required": ["content", "reminder_datetime"],
        }},
    }
}
```

## The two touch points

Adding a tool to a working system requires exactly two edits.

**First, advertise it:** include the new schemas in the tools list the conversation loop passes:

```python
def run_conversation(messages):
    while True:
        result = chat(messages, tools=[
            get_current_datetime_schema,
            add_duration_to_datetime_schema,
            set_reminder_schema,
        ])
        add_assistant_message(messages, result["parts"])
        print(result["text"])
        if result["stop_reason"] != "tool_use":
            break
        add_user_message(messages, run_tools(result["parts"]))
    return messages
```

**Second, route it:** add a branch per tool in the dispatcher:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    elif tool_name == "add_duration_to_datetime":
        return add_duration_to_datetime(**tool_input)
    elif tool_name == "set_reminder":
        return set_reminder(**tool_input)
    raise Exception(f"Unknown tool name: {tool_name}")
```

That is all. The loop, the executor, the result formatting, the history handling — untouched. This is the payoff of building the infrastructure generically in Lessons 24–27: capability grows by adding rows to two lists, not by rewriting machinery. When you evaluate a tool-use framework, this is the test to apply: how many places must change to add one tool? Two is good; one (a registry that pairs schema with function) is better; scattered changes are a smell.

Forgetting one of the two edits produces characteristic failures worth recognizing. Schema without dispatcher branch: CLD calls the tool, your code raises "unknown tool," and CLD retries or apologizes — visible, debuggable. Dispatcher without schema: the tool simply never gets called, because CLD does not know it exists — silent, and easy to misdiagnose as CLD being unhelpful. When a tool "isn't being used," check the advertisement first.

## Watching the chain

Now test a request that needs all three tools in sequence: "Set a reminder to go to the doctor. The appointment is in 100 days." The dependency chain forces the order:

1. `get_current_datetime` — establish today.
2. `add_duration_to_datetime` — today plus 100 days, computed exactly.
3. `set_reminder` — record it at the computed datetime.

CLD narrates its plan in text parts as it goes, requests each tool, consumes each result, and finishes with a confirmation naming the calculated date. Nobody programmed that sequence. It emerges from the tool descriptions plus the loop: CLD reads what each tool does, recognizes the dependencies, and orders the calls. This is the moment tool use stops feeling like an API trick and starts feeling like delegation.

It is also where description quality becomes visible. If `add_duration_to_datetime` did not say "instead of calculating dates yourself," CLD might skip it and do the arithmetic in its head — sometimes correctly. The when-to-use guidance in descriptions is steering, and multi-tool systems are steered almost entirely by it.

## Key takeaways

- Adding a tool = advertise its schema + route its name. Nothing else changes.
- Schema without routing fails loudly; routing without schema fails silently.
- Dependent calls chain automatically through the loop; CLD orders them.
- Tool descriptions steer tool selection — write when-to-use guidance deliberately.
- Keep side-effect tools honest: validate, persist, and return a real confirmation.

---

[← Previous: Multi-turn conversations with tools](../27-multi-turn-conversations-with-tools/README.md) · [Module index](../../README.md) · [Next: Batch tool use →](../29-batch-tool-use/README.md)
