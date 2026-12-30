# Lesson 26: Sending tool results

**Source:** [Sending tool results — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/sending-tool-results)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Assemble the complete message history a tool-using turn requires.
- Package tool result parts into a user message.
- Resend history plus tool schemas for the final call.
- Verify the full cycle end to end with the datetime tool.

## The last step of the cycle

You have a function, a schema, response parsing, and an executor. One step remains: give CLD the results and let it answer. It is mechanically simple, but it is where the statelessness of Bedrock bites hardest, because *you* are responsible for reconstructing the entire conversation on every call. Miss a piece and CLD is reasoning about a conversation with a hole in it.

The complete history for one tool-using turn is three messages:

1. **User:** the original question.
2. **Assistant:** CLD's reply, including its text part and `toolUse` parts, exactly as received.
3. **User:** a message whose content is the list of `toolResult` parts from your executor.

Then you call CLD again with that history — and with the tool schemas, for reasons explained below — and its next reply is the final answer (or another tool request, which Lesson 27's loop handles).

## Step 1: record the assistant's tool request

Immediately after receiving CLD's tool-using reply, append it to history before doing anything else:

```python
add_assistant_message(messages, parts)
```

Order of operations in code should mirror the conversation: receive, record, execute, record results, call again. Recording first guarantees that even if execution throws unexpectedly, your history reflects what CLD actually said — invaluable when debugging from logs. The parts go in verbatim; do not strip the text preamble or reformat the tool requests. CLD's next turn is conditioned on this exact record.

## Step 2: run the tools, package the results

The executor from the previous lesson returns result parts; they become the content of a user message:

```python
add_user_message(messages, run_tools(parts))
```

Why a *user* message? In the messages protocol, tool results are input provided to the model from outside, so they ride in the user role — the same role that carries questions, documents, and images. It feels odd the first time, since no human typed them, but role here means direction of flow, not authorship. The upgraded `add_user_message` accepts the parts list directly, which is why Lesson 24 taught it to handle both strings and part lists.

Each result inside carries its `toolUseId`, output, and status, so CLD can pair every result with its request — including the error cases, where it may decide to retry with corrected arguments instead of answering.

## Step 3: call again, schemas included

The final call sends the full history and — critically — the same tool schemas as the first call:

```python
text, parts = chat(messages, tools=[get_current_datetime_schema])
print(text)
```

Omitting the schemas on the follow-up call is a classic bug. The history now references `get_current_datetime` in tool requests and results; without the schema, CLD has no definition of that tool in context and cannot interpret the exchange properly. Schemas are part of the conversation's frame, not a one-time announcement. The rule is simple: if tools were available on the first call of a turn, they travel with every subsequent call in that conversation.

There is a second, subtler reason: CLD might need another tool call after seeing the results. Keeping the schemas attached keeps that option open, which is exactly what multi-step workflows like the reminder project depend on.

## The whole cycle, assembled

```python
import boto3, json
from datetime import datetime

client = boto3.client("bedrock-runtime", region_name="us-east-1")
MODEL_ID = "anthropic.CLD-sonnet-4-5-20250929-v1:0"  # pin your version

# --- tool function and schema (Lessons 22-23) ---
def get_current_datetime(date_format="%Y-%m-%d %H:%M:%S"):
    return datetime.now().strftime(date_format)

get_current_datetime_schema = {
    "toolSpec": {
        "name": "get_current_datetime",
        "description": "Gets the current date and time. Use it whenever you need "
                       "to know today's date or the current time. "
                       "Returns a formatted string.",
        "inputSchema": {"json": {
            "type": "object",
            "properties": {
                "date_format": {
                    "type": "string",
                    "description": "Python strftime format. Defaults to %Y-%m-%d %H:%M:%S.",
                }
            },
        }},
    }
}

# --- helpers (Lessons 24-25): add_user_message, add_assistant_message,
#     chat, run_tool, run_tools ---

messages = []
add_user_message(messages, "What is the current date and time?")

text, parts = chat(messages, tools=[get_current_datetime_schema])
add_assistant_message(messages, parts)          # record the tool request
add_user_message(messages, run_tools(parts))    # execute, record results

text, parts = chat(messages, tools=[get_current_datetime_schema])
print(text)  # e.g. "The current date and time is 2025-04-03, 12:54:00."
```

In the lesson's run, CLD answered with the retrieved timestamp phrased naturally. That small moment is the proof of the whole architecture: CLD knew the date approximately from context but not the exact time; the tool supplied the fact; CLD supplied the sentence. Neither half alone produces that answer.

## Debugging checklist

When the cycle misbehaves, inspect the history you are sending — print the messages list before the final call. The usual culprits, in order:

- **Assistant tool request missing** from history (you saved only text).
- **Results in the wrong role** or wrapped as a plain string instead of parts.
- **Mismatched `toolUseId`** between request and result.
- **Schemas omitted** on the follow-up call.
- **Result content not serialized** — raw dicts where text parts belong.

Nine times out of ten, the printed history reveals the hole immediately. Tool use bugs are usually bookkeeping bugs, not model bugs.

## Key takeaways

- A tool turn's history is user question → assistant tool request → user tool results.
- Record the assistant's parts verbatim before executing.
- Tool results travel as a user message containing `toolResult` parts.
- Always resend the tool schemas with the follow-up call.
- When stuck, print the history; the bug is usually visible bookkeeping.

---

[← Previous: Running tool functions](../25-running-tool-functions/README.md) · [Module index](../../README.md) · [Next: Multi-turn conversations with tools →](../27-multi-turn-conversations-with-tools/README.md)
