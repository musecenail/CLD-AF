# Lesson 27: Multi-turn conversations with tools

**Source:** [Multi-turn conversations with tools — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/multi-turn-conversations-with-tools)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why unconditional tool-result handling breaks simple conversations.
- Use `stopReason` to branch between tool execution and final answers.
- Refactor `chat` to return text, parts, and stop reason together.
- Build the conversation loop that runs until CLD stops requesting tools.

## The problem with always running tools

The previous lesson's flow assumed CLD requests a tool. Real conversations are mixed: "What time is it?" needs the datetime tool; "What is 1 + 1?" needs nothing. If your code blindly runs the executor after every reply and appends the results, the no-tool case appends an empty user message to history — malformed input that at best confuses CLD and at worst errors. You need a branch: execute tools only when CLD actually asked for them.

The API already tells you which case you are in. Every Converse response carries `stopReason`, CLD's own account of why it stopped generating. Branch on that, not on heuristics like scanning for parts or guessing from the text.

## The stop reasons

Four values cover the situations this course encounters:

| `stopReason` | Meaning | Your move |
|--------------|---------|-----------|
| `"tool_use"` | CLD wants tool(s) executed | Run them, append results, call again |
| `"end_turn"` | CLD finished its reply | Present the answer; turn over |
| `"max_tokens"` | Output hit your token limit | Handle truncation: raise the limit or continue |
| `"stop_sequence"` | CLD emitted a stop sequence you set | Parse accordingly; turn over |

Treating `max_tokens` as a normal finish is a subtle production bug: the answer looks complete but was cut off mid-thought. The stop reason is how you tell a conclusion from an interruption, so log it on every call.

## Refactoring chat to return everything

The tuple return from earlier lessons has outgrown itself. Return a dictionary carrying all three things callers need:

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

Note the text extraction: join *all* text parts rather than assuming the first part is text. In tool-using replies the preamble may be absent, and in long replies text may be split. Filtering by type is the robust pattern everywhere in this section.

## The conversation loop

With stop reason available, the full turn becomes a loop:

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

Read it as the four-step exchange from Lesson 21, generalized. Each iteration sends history, records CLD's reply verbatim, and then branches: tool request means execute, append results, and loop; anything else means the turn is complete. The loop naturally supports chains — CLD requests the datetime, sees the result, requests a calculation based on it, sees that, then answers — with no change to the code. That chainability is what turns tool use into agency: the model decides the sequence, your loop just keeps the conversation turning.

Two production hardening notes the basic loop omits. First, bound the iterations: a model that keeps requesting tools forever will happily burn your budget, so cap the loop (ten rounds is a common starting point) and decide what happens at the cap — a graceful message to the user beats an infinite bill. Second, print statements are for learning; real systems log each iteration's stop reason, tool names, and latencies, because "the agent did something weird" is only debuggable with a trace.

## Testing both branches

Verify the loop against one question of each kind:

```python
messages = []
add_user_message(messages, "What time is it?")
run_conversation(messages)   # tool branch: request, execute, answer

messages = []
add_user_message(messages, "What is 1 + 1?")
run_conversation(messages)   # direct branch: answer immediately
```

The first should show the preamble, execute the datetime tool, and finish with the time. The second should answer directly with no tool activity and — critically — no empty messages appended to history. Testing the negative case is what proves the branch works; most tool-use bugs live in the path where nothing should happen.

## Why this pattern scales

Everything after this lesson is variation on the loop. Adding tools changes the schema list and the dispatcher, not the loop. Parallel calls change how many requests one iteration executes, not the loop. Extraction forces a tool and reads its arguments instead of looping. When you later meet agents, recognize this loop wearing a bigger coat: observe, decide, act, repeat until done. Mastering it here, with one harmless datetime tool, is the cheapest place to build that intuition.

## Key takeaways

- Branch on `stopReason`; never append tool results unconditionally.
- Know the four stop reasons and treat `max_tokens` as truncation, not completion.
- Return text, parts, and stop reason together from `chat`.
- The loop — call, record, branch, execute, repeat — supports arbitrary tool chains.
- Bound iterations and log each round in production; test the no-tool branch explicitly.

---

[← Previous: Sending tool results](../26-sending-tool-results/README.md) · [Module index](../../README.md) · [Next: Adding multiple tools →](../28-adding-multiple-tools/README.md)
