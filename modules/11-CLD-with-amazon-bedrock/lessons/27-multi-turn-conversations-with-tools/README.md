# Lesson 27: Multi-turn conversations with tools

**Source:** [Multi-turn conversations with tools — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/multi-turn-conversations-with-tools)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why unconditional tool-result handling breaks simple conversations.
- Use `stopReason` to branch between tool execution and final answers.
- Refactor `chat` to return text, parts, and stop reason together.
- Build the conversation loop that runs until CLD stops requesting tools.

Once you move to multi-turn conversations, you have to handle more than one kind of reply. CLD may ask you to run a tool, or it may simply answer you. Your code has to cope with both, cleanly, in the same conversation.

## The Problem with Simple Tool Integration

Up to now, your flow has assumed CLD requests a tool every time. Real conversations do not work that way. Ask "What time is it?" and CLD needs your datetime tool. Ask "What is 1+1?" and it needs nothing at all.

If you always try to process tool results after every reply, you will append an empty user message to your history in the second case. That malformed history can confuse CLD, and it can error outright. You need a branch: run tools only when CLD actually asked for them.

You do not have to guess which case you are in. Every Converse response tells you, through `stopReason` — CLD's own account of why it stopped generating. Branch on that value rather than scanning parts or inferring intent from the text.

## Stop Reasons

You will meet four values in this course:

| `stopReason` | What it means | What you do |
|--------------|---------------|-------------|
| `"tool_use"` | CLD wants one or more tools run | Run them, append the results, and call again |
| `"end_turn"` | CLD finished its reply | Show the answer; the turn is over |
| `"max_tokens"` | The reply hit your output limit | Treat it as truncated: raise the limit or continue |
| `"stop_sequence"` | CLD emitted a stop sequence you set | Parse accordingly; the turn is over |

Pay special attention to `"max_tokens"`. If you treat it as a normal finish, a reply that was cut off mid-thought can look complete to your users. That is a subtle production bug, and the stop reason is how you tell a conclusion from an interruption. Log it on every call.

## Improving the Chat Function

First, update `chat` so it hands back everything your loop needs in one dictionary, instead of returning text and parts separately:

```python
def chat(messages, system=None, temperature=1.0, stop_sequences=None, tools=None):
    params = {
        "modelId": MODEL_ID,
        "messages": messages,
        "inferenceConfig": {"temperature": temperature, "maxTokens": 2048},
    }
    if system:
        params["system"] = [{"text": system}]
    if stop_sequences:
        params["inferenceConfig"]["stopSequences"] = stop_sequences
    if tools:
        params["toolConfig"] = {"tools": tools}

    response = client.converse(**params)
    parts = response["output"]["message"]["content"]
    return {
        "parts": parts,
        "stop_reason": response["stopReason"],
        "text": "\n".join(p["text"] for p in parts if "text" in p),
    }
```

Notice how you build `text`: you join every text part you find, filtering by type, instead of assuming the first part holds the text. A tool-using reply may have no preamble at all, and a long reply may split its text across parts. Filtering is the robust pattern, and you will use it throughout this section.

## Building a Conversation Loop

Now write the function that drives a full turn:

```python
def run_conversation(messages):
    while True:
        result = chat(messages, tools=[get_current_datetime_schema])
        add_assistant_message(messages, result["parts"])
        print(result["text"])

        if result["stop_reason"] != "tool_use":
            break

        tool_result_parts = run_tools(result["parts"])
        add_user_message(messages, tool_result_parts)

    return messages
```

Read each pass through the loop as five steps. You send the current history to CLD. You record CLD's reply in the history exactly as it arrived. You check whether CLD stopped to request a tool. If it did, you run the tools, append their results as a user message, and go around again. If it did not, you exit — the turn is complete.

Because the loop repeats, chains come for free. CLD can request the datetime, see the result, request a calculation based on it, see that result, and only then answer, with no change to your code. That chainability is what turns tool use into agency: CLD decides the sequence, and your loop simply keeps the conversation turning.

Two hardening notes before you take this to production. First, bound the iterations. A model that keeps requesting tools will happily keep spending your budget, so cap the loop — ten rounds is a common starting point — and decide what happens at the cap. A graceful message to the user beats an infinite bill. Second, `print` is for learning. In a real system, log each round's stop reason, tool names, and latencies, because "the agent did something weird" is only debuggable when you have a trace.

## Testing the Implementation

Test one question of each kind, so you exercise both branches:

```python
# Tool-requiring question
messages = []
add_user_message(messages, "What time is it?")
run_conversation(messages)

# Simple question
messages = []
add_user_message(messages, "What is 1+1?")
run_conversation(messages)
```

For the time question, expect CLD to use the datetime tool, then finish with the time. For the math question, expect a direct answer with no tool activity — and, critically, no empty messages appended to your history. Testing that negative case is what proves your branch works; most tool-use bugs live in the path where nothing should happen.

This pattern scales as you add tools. More tools change your schema list and your dispatcher, not the loop. Parallel calls change how many requests one pass executes, not the loop. Extraction, which you will meet shortly, forces a tool and reads its arguments instead of looping. When you later meet agents, you will recognize this same loop in a bigger coat: observe, decide, act, and repeat until done. Master it here, with one harmless datetime tool, and you build that intuition at the cheapest possible price.

## Key takeaways

- Branch on `stopReason`; never append tool results unconditionally.
- Know the four stop reasons and treat `max_tokens` as truncation, not completion.
- Return text, parts, and stop reason together from `chat`.
- The loop — call, record, branch, execute, repeat — supports arbitrary tool chains.
- Bound iterations and log each round in production; test the no-tool branch explicitly.

---

[← Previous: Sending tool results](../26-sending-tool-results/README.md) · [Module index](../../README.md) · [Next: Adding multiple tools →](../28-adding-multiple-tools/README.md)
