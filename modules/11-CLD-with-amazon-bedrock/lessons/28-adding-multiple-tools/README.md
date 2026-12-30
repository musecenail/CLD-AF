# Lesson 28: Adding multiple tools

**Source:** [Adding multiple tools — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/adding-multiple-tools)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Add the remaining reminder tools: date arithmetic and reminder creation.
- Wire new tools into the schema list and the dispatcher — the only two touch points.
- Watch CLD chain dependent tool calls to complete a multi-step request.
- Recognize why the loop from Lesson 27 needs no changes.

You have one tool working end to end. Now you add the remaining two and complete the reminder project: `add_duration_to_datetime` and `set_reminder`. The good news is that, with your foundation in place, adding tools is straightforward.

Recall how you decomposed the project earlier: to set a reminder for a doctor's appointment a week from Thursday, you need to get the current datetime, add a duration to it — calendar math CLD is not perfect at and should not improvise — and then set the reminder.

## Pre-built Functions and Schemas

To save you time, the course notebook provides both new functions and their JSON schema specifications in earlier code cells:

- **`add_duration_to_datetime`** — handles date arithmetic for various time units.
- **`set_reminder`** — creates reminders; for now it just prints, but you could extend it to integrate with an actual reminder system, a database, a job queue, or a scheduling service.

Here they are written out, so you can see the pattern you are wiring in. First the functions:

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

Both follow the rules you learned for tool functions: descriptive names, validation with errors CLD can retry from, and honest return values. Note the units you support: months and years are deliberately absent from this simple version, because they are calendar-relative rather than fixed durations. Adding "one month" to January 31 is a policy decision, not arithmetic. If your application needs them, implement that policy explicitly — for example with `dateutil.relativedelta` — and say so in the schema.

Each function comes with a corresponding schema that defines its parameters and their types. Write yours with the same discipline as before: what the tool does, when to use it, what it returns, a detailed description per parameter, and required-ness that mirrors the signature:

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

## Adding Tools to the Conversation

Your first step is to advertise the new tools. In `run_conversation`, add both schemas to the tools array you pass to `chat`:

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

## Wiring Up the Tool Functions

Next, teach `run_tool` to route the new names. Add one conditional branch per tool:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    elif tool_name == "set_reminder":
        return set_reminder(**tool_input)
    elif tool_name == "add_duration_to_datetime":
        return add_duration_to_datetime(**tool_input)
    else:
        raise Exception(f"Unknown tool name: {tool_name}")
```

That is all you change. Your loop, your executor, your result formatting, and your history handling stay untouched. This is the payoff of building the infrastructure generically: capability grows by adding rows to two lists, not by rewriting machinery. When you evaluate a tool-use framework, apply this test — how many places must change to add one tool? Two is good; one, via a registry that pairs each schema with its function, is better; scattered changes are a smell.

Learn to recognize what happens when you forget one of the two edits. If you add the schema but no dispatcher branch, CLD calls the tool, your code raises "unknown tool," and CLD retries or apologizes — loud and debuggable. If you add the branch but no schema, the tool simply never gets called, because CLD does not know it exists — silent, and easy to misdiagnose as CLD being unhelpful. When a tool "isn't being used," check your advertisement first.

## Testing the Complete System

With all three tools connected, test a workflow that needs several calls in sequence. Ask CLD to "Set a reminder to go to the doctor. The appointment is in 100 days," and watch the dependency chain force the order:

1. `get_current_datetime` — establish today.
2. `add_duration_to_datetime` — add 100 days to that date, computed exactly.
3. `set_reminder` — create the reminder at the computed datetime.

CLD breaks the request into logical steps, explains its plan in text parts before executing, consumes each result, and finishes with a confirmation naming the calculated date. Nobody programmed that sequence. It emerges from your tool descriptions plus the loop: CLD reads what each tool does, recognizes the dependencies, and orders the calls. This is the moment tool use stops feeling like an API trick and starts feeling like delegation.

It is also where description quality becomes visible. If `add_duration_to_datetime` did not say "instead of calculating dates yourself," CLD might skip it and do the arithmetic in its head — sometimes correctly. The when-to-use guidance in your descriptions is steering, and multi-tool systems are steered almost entirely by it.

## Key Takeaway

Once your foundational tool-use infrastructure is in place, adding a tool takes just two simple steps: include its schema in your tools array, and add a case for its name in your routing function. The initial setup may feel complex, but scaling to many tools becomes very manageable.

## Key takeaways

- Adding a tool = advertise its schema + route its name. Nothing else changes.
- Schema without routing fails loudly; routing without schema fails silently.
- Dependent calls chain automatically through the loop; CLD orders them.
- Tool descriptions steer tool selection — write when-to-use guidance deliberately.
- Keep side-effect tools honest: validate, persist, and return a real confirmation.

---

[← Previous: Multi-turn conversations with tools](../27-multi-turn-conversations-with-tools/README.md) · [Module index](../../README.md) · [Next: Batch tool use →](../29-batch-tool-use/README.md)
