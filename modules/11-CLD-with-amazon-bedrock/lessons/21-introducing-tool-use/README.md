# Lesson 21: Introducing tool use

**Source:** [Introducing tool use — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/introducing-tool-use)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- State the limitation tool use removes and the kind of questions it unlocks.
- Trace the four-step exchange between your server and CLD during a tool call.
- Explain why the implementation order differs from the logical flow.
- Name the code components you will build over the next several lessons.

You are about to give CLD a way to reach beyond what it learned during training. On its own, CLD only knows material from that training, fixed at a cutoff. Ask for today's weather in San Francisco and you should expect a refusal — correctly, because current conditions are not in the model. You hit the same wall with live inventory, your database, the present time, recent news, and anything that changes after training or sits inside your systems. No clever prompt fixes that; the facts simply are not there.

Tools are how you bridge the gap. You tell CLD about capabilities your server offers — checking weather, querying a database, setting a reminder, running a calculation — and CLD can ask your server to run one in the middle of a conversation, then answer using what comes back. You supply the access and the execution. CLD supplies the judgment: whether a tool is needed, and with what arguments. Hold onto that split, because it underlies every agentic system you meet later in this course.

## How Tool Use Works

Think of a tool call as a short, structured exchange between your server and CLD:

1. **Initial request.** You send the user's question together with descriptions of your tools: what each one does and what inputs it takes.
2. **Tool request.** CLD reads the question, sees it needs outside data, and replies with a structured request — run this tool, with these arguments — instead of a final answer.
3. **Data retrieval.** Your server runs the tool, calling the weather service or querying the database, and sends the result back as part of the conversation.
4. **Final response.** CLD combines the original question with the retrieved data and writes the informed answer your user sees.

Notice what each side never does. CLD never touches the weather API, holds no credentials, and runs no code. Your server never decides whether weather data is needed. Each side does the part it can be trusted with, and your server stays the enforcement point for authentication, authorization, rate limits, and auditing, because every execution passes through your code.

Strip away the ceremony and a tool is two artifacts that must agree:

| Artifact | Audience | Purpose |
|----------|----------|---------|
| Tool function | Your server | Executes the work; plain Python |
| Tool schema | CLD | Describes name, purpose, and inputs |

Promise an argument in the schema that your function does not accept and calls fail. Do something in the function that the schema never mentions and CLD will not ask for it correctly. Much of the craft here is keeping those two artifacts honest and in sync — clear names, accurate descriptions, validated inputs.

It also helps you to see what a tool is not. It is not a plugin CLD installs, not code CLD runs, and not a fine-tune. It is a request/response protocol on the same messages API you have used all course: assistant messages can carry tool requests, and user messages can carry tool results. Everything in this section is built from those two message shapes plus your own functions.

## Weather Example in Practice

Walk the weather question through the four steps. Your user asks about San Francisco. Your request includes a weather tool description alongside the question. CLD recognizes it cannot answer from training and requests the tool, with the location filled in. Your server calls a real weather service and returns current conditions. CLD then phrases the final answer using that fresh data. From your user's seat, it looks as though CLD knew the weather. Architecturally, CLD knew how to ask.

Here is the shape of that first request on Bedrock, using the Converse API. You will build the full mechanics over the next lessons; for now, notice that tools travel with the request as a `toolConfig`:

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")
MODEL_ID = "anthropic.CLD-sonnet-4-5-20250929-v1:0"  # pin your version

weather_tool = {
    "toolSpec": {
        "name": "get_weather",
        "description": "Report current conditions for a city. "
                       "Use whenever the user asks about present weather. "
                       "Returns temperature, conditions, and humidity.",
        "inputSchema": {
            "json": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "City and state or country, e.g. 'San Francisco, CA'",
                    }
                },
                "required": ["location"],
            }
        },
    }
}

reply = bedrock.converse(
    modelId=MODEL_ID,
    messages=[{"role": "user", "content": [{"text": "What's the weather in San Francisco?"}]}],
    toolConfig={"tools": [weather_tool]},
)

print(reply["stopReason"])  # "tool_use" when CLD wants the tool
print(reply["output"]["message"]["content"])
```

Expect CLD's reply to hold a structured tool request rather than a weather report. You will handle that reply in Lesson 24; first, you need a function worth calling.

The project you build across this section is a reminder assistant. Your user says something like "set a reminder for my doctor's appointment a week from Thursday," and your system must work out today's date and time, compute the target date, and record the reminder. That takes three tools — current datetime, date arithmetic, and reminder creation — which makes it a compact but complete example: multiple tools, chained calls where later arguments depend on earlier results, and a final confirmation. You will build it one tool at a time, then generalize to multiple tools, parallel batching, structured extraction, and finally CLD's built-in text editor tool.

## Implementation Challenges

Tool use has a reputation for feeling confusing, and you can pinpoint why: **the order you write the code is not the order it executes.** The logical flow starts with the initial request, but you cannot send that request until you have already written:

- the **tool function** itself — the Python code that does the work (Lesson 22);
- a **JSON schema** describing the tool to CLD, so it knows the tool exists and how to call it (Lesson 23);
- **response handling** that recognizes a tool request in CLD's reply (Lesson 24);
- **execution and result formatting** that runs the function and packages the output (Lesson 25);
- **result delivery** that sends everything back for the final answer (Lesson 26);
- a **conversation loop** that repeats this until CLD is done (Lesson 27).

So you build the pieces roughly back-to-front relative to the flow diagram, and only at the end does the whole cycle turn. Keep the four-step diagram in front of you while you build. For each piece of code, ask yourself which step of the exchange it serves. The schema serves step 1, parsing the tool request serves step 2, your function serves step 3, and the result message enables step 4. In the lessons ahead, you will implement tool use step by step, checking back against that diagram so you always know which piece you are building.

## Key takeaways

- Tools bridge CLD's training-data boundary to live data and your systems.
- The exchange has four steps: request with tool descriptions, CLD's tool request, your execution, CLD's final answer.
- CLD decides and argues; your server executes and enforces.
- Implementation order is scrambled relative to the flow — map each code piece to its step.
- A tool is a function plus a schema, and the two must agree.

---

[← Previous: Providing examples](../20-providing-examples/README.md) · [Module index](../../README.md) · [Next: Tool functions →](../22-tool-functions/README.md)
