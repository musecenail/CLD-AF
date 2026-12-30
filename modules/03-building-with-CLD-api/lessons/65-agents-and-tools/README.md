# Lesson 65: Agents and Tools

**Source:** [Agents and tools on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/agents-and-tools)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text; take the lesson itself for the authoritative version.

## Objectives

By the end of this lesson you should be able to:

- Explain the shift from workflows to agents: goal plus tools instead of a rigid sequence.
- Show how simple tools combine into complex behavior, including asking the user for missing information.
- Argue for reasonably abstract, combinable tools over hyper-specialized ones, using CLD Code as the reference.
- Design a small agent toolset and anticipate the reliability and cost trade-offs.

Agents mark a shift away from the structured workflows you have been building. Workflows serve you well when you know the exact steps a task needs; agents shine when you don't. Instead of defining a rigid sequence, you give CLD a **goal** and a **set of tools**, then let it work out how to combine those tools to reach the objective.

That flexibility is attractive when your application faces varied, unpredictable tasks. You build the agent once, check that it works reasonably well, and deploy it against a wide range of problems you never enumerated. The trade-off, which you'll explore in the final lesson, is that flexibility costs you reliability and money: an agent chooses its own path, so paths vary, and every decision is a model call. Your design skill lies in taking the flexibility where it pays and containing it where it doesn't.

## How Tools Make the Agent

An agent's real power comes from combining simple tools in ways you never explicitly programmed. Consider three modest datetime tools:

- `get_current_datetime` — returns the current date and time
- `add_duration_to_datetime` — adds a duration to a given date
- `set_reminder` — creates a reminder for a specific time

Individually, each one is trivial. Combined by CLD, they cover a surprising range of requests:

- "What's the time?" → one call to `get_current_datetime`
- "What day of the week is it in 11 days?" → `get_current_datetime`, then `add_duration_to_datetime` on the result
- "Remind me about the gym next Wednesday" → all three in sequence: get now, compute the date, set the reminder
- "When does my 90-day warranty expire?" → CLD recognizes it is missing a required input and **asks when you bought the item** before calculating

That last behavior deserves your attention. A workflow would need a branch you wrote for missing information; an agent with a goal and tools naturally treats "ask the user" as one of its available moves. Emergent behaviors like that — clarification, recovery, reordering — are what you are buying with agent flexibility.

Here is a minimal version of that toolset in code, using the tool-definition patterns from earlier in this course:

```python
tools = [
    {
        "name": "get_current_datetime",
        "description": "Return the current local date and time in ISO 8601 format.",
        "input_schema": {"type": "object", "properties": {}},
    },
    {
        "name": "add_duration_to_datetime",
        "description": "Add a duration to a datetime and return the result. "
                       "Use for any relative-date calculation instead of "
                       "computing dates yourself.",
        "input_schema": {
            "type": "object",
            "properties": {
                "datetime": {"type": "string", "description": "ISO 8601 datetime"},
                "days": {"type": "integer"},
                "hours": {"type": "integer"},
            },
            "required": ["datetime"],
        },
    },
    {
        "name": "set_reminder",
        "description": "Create a reminder with a message at a specific datetime.",
        "input_schema": {
            "type": "object",
            "properties": {
                "message": {"type": "string"},
                "datetime": {"type": "string", "description": "ISO 8601 datetime"},
            },
            "required": ["message", "datetime"],
        },
    },
]
```

Notice how the descriptions tell CLD *when* to reach for each tool, not just what it does. In an agent, your tool descriptions are effectively the operating manual, and their quality bounds the agent's judgment.

## Tools Should Be Abstract

The key insight for building effective agents is to provide **reasonably abstract** tools rather than hyper-specialized ones. CLD Code demonstrates this principle perfectly. Its toolset is made of generic primitives:

- `bash` — run any command
- `read` — read any file
- `write` — create any file
- `edit` — modify files
- `glob` — find files by pattern
- `grep` — search file contents

It notably has no "refactor code" tool, no "install dependencies" tool, and no "run tests" tool. CLD composes those outcomes from the primitives instead: refactoring is read plus edit plus bash to verify, installing dependencies is bash, running tests is bash. Because the tools are abstract, the agent handles countless scenarios its developers never explicitly planned for.

Hyper-specialized tools invert all of that. Each one covers exactly the case you imagined, your tool list bloats, CLD has to choose among near-duplicates, and any task outside your enumeration fails. Specialization still has its place — a tool that enforces a business rule or wraps a dangerous operation safely is worth having — but you should default to a small set of composable primitives and add specialized tools only where they buy you safety or reliability, not mere convenience.

## Best Practice: Combinable Tools

When you design an agent, give it tools that CLD can combine in creative ways. A social media video agent, extending the running example, might get:

- `bash` — access to FFmpeg for video processing
- `generate_image` — create images from prompts
- `text_to_speech` — convert text to audio
- `post_media` — upload content to social platforms

From those four, CLD can run the straightforward pipeline — generate visuals, synthesize narration, assemble with FFmpeg, post — but it can also improvise interactions no workflow would contain: generate a sample image first, show it to you, wait for your approval, then proceed. It adapts its approach to your feedback mid-task. That responsiveness is what makes agents powerful for dynamic, user-facing applications, and it falls out of combinable tools plus a goal, with no additional code from you.

When you design your own set, test combinability explicitly. List ten tasks, including a few you don't intend to support, and check whether your tools compose to cover them. Gaps reveal missing primitives; overlaps reveal tools you should merge.

## Key takeaways

- Agents trade a predetermined sequence for a goal plus tools; CLD plans the path, including asking for missing information.
- Simple tools combine into complex behavior — the combinations are where the power is.
- Prefer reasonably abstract, composable primitives (CLD Code's bash/read/write/edit/glob/grep) over hyper-specialized tools.
- Tool descriptions are the agent's operating manual; write them for decision-making.
- Flexibility costs reliability and money — the next lessons cover environment inspection and when to choose workflows instead.

---

**Previous:** [Lesson 64: Routing Workflows](../64-routing-workflows/README.md) · **Next:** [Lesson 66: Environment Inspection](../66-environment-inspection/README.md) · [Back to Module 3 index](../../README.md)
