# Lesson 26: Sending tool results

**Source:** [Sending tool results — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/sending-tool-results)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Assemble the complete message history a tool-using turn requires.
- Package tool result parts into a user message.
- Resend history plus tool schemas for the final call.
- Verify the full cycle end to end with the datetime tool.

You are at the final step. You have a function, a schema, response parsing, and an executor; now you package the tool result parts into a user message and send the entire history back with the original tool schemas. This is where Bedrock's statelessness bites hardest: *you* reconstruct the conversation on every call, and a missing piece leaves CLD reasoning about a conversation with a hole in it.

The complete history for one tool-using turn is three messages:

1. **User:** the original question.
2. **Assistant:** CLD's reply, including its text part and `toolUse` parts, exactly as received.
3. **User:** a message whose content is the list of `toolResult` parts from your executor.

Then you call CLD again with that history — and with the tool schemas, for reasons explained below — and its next reply is the final answer, or another tool request, which Lesson 27's loop handles.

## Adding the Assistant Message

First, make sure your conversation history is complete. Immediately after CLD's initial response with the tool use request, add that response to your history:

```python
add_assistant_message(messages, parts)
```

Order your code to mirror the conversation: receive, record, execute, record results, call again. Recording first means your history reflects what CLD said even if execution throws — invaluable when debugging from logs. Keep the parts verbatim; CLD's next turn is conditioned on this exact record.

## Running Tools and Creating Tool Results

Your `run_tools()` function from the previous lesson processes all the tool use requests in CLD's response and creates properly formatted tool result parts. Each result includes:

- the tool use ID, matching the original request;
- the actual output from running the tool;
- a status indicating success or error.

The function handles both successful executions and errors gracefully, wrapping everything in the structure CLD expects. That includes the error cases, where CLD may decide to retry with corrected arguments instead of answering — but only if you actually send the error result back.

## Adding Tool Results to the Conversation

Once you have your tool results, add them to the conversation as a user message:

```python
add_user_message(messages, run_tools(parts))
```

Why a *user* message? In the messages protocol, tool results are input provided to the model from outside, so they ride in the user role — the same role that carries questions, documents, and images. It feels odd the first time, since no human typed them, but role here means direction of flow, not authorship. Your upgraded `add_user_message` accepts the parts list directly, which is why Lesson 24 taught it to handle both strings and part lists.

Each result carries its `toolUseId`, output, and status, so CLD can pair it with its request.

## Final Call to CLD

Send everything back to CLD. You need two elements:

- the complete message history (user → assistant → user), and
- the original tool schemas.

```python
text, parts = chat(messages, tools=[get_current_datetime_schema])
print(text)
```

Including the schemas is crucial, and omitting them on the follow-up call is a classic bug. Your history now references `get_current_datetime` in tool requests and results; without the schema, CLD has no definition of that tool in context, cannot interpret the exchange properly, and would not understand what the tool actually does. Schemas are part of the conversation's frame, not a one-time announcement. Follow the simple rule: if tools were available on the first call of a turn, they travel with every subsequent call in that conversation.

Resending them also keeps another tool call possible after CLD sees the results, which multi-step workflows like your reminder project depend on.

Here is the whole cycle assembled, so you can verify it end to end:

```python
import boto3, json
from datetime import datetime

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")
MODEL_ID = "anthropic.CLD-sonnet-4-5-20250929-v1:0"  # pin your version

# --- tool function and schema (Lessons 22-23) ---
def get_current_datetime(date_format="%Y-%m-%d %H:%M:%S"):
    return datetime.now().strftime(date_format)

get_current_datetime_schema = {
    "toolSpec": {
        "name": "get_current_datetime",
        "description": "Report the current date and time. Reach for it whenever you need "
                       "today's date or the present time. "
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
print(text)  # a natural sentence giving the retrieved date and time
```

## Success

When everything works, CLD receives your tool results and provides a complete, informed response. In the lesson's run, CLD retrieved the current time and phrased it naturally, giving the date and time it had just been handed. That small moment proves the whole architecture: CLD knew the date approximately from context but had no access to real-time information like the exact current time; your tool supplied the fact, and CLD supplied the sentence. Neither half alone produces that answer. Your complete tool use cycle is now working: CLD requests a tool, you execute it, you return the results, and CLD incorporates that information into its final response to your user.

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
