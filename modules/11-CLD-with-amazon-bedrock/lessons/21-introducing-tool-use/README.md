# Lesson 21: Introducing tool use

**Source:** [Introducing tool use — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/introducing-tool-use)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- State the limitation tool use removes and the kind of questions it unlocks.
- Trace the four-step exchange between your server and CLD during a tool call.
- Explain why the implementation order differs from the logical flow.
- Name the code components you will build over the next several lessons.

## The knowledge boundary

CLD's knowledge comes from its training data, frozen at a cutoff. Ask it for today's weather in San Francisco and it will — correctly — decline: it has no access to current conditions. The same boundary blocks live inventory, your database, the current time, recent news, and anything else that changes after training or lives in your systems. No prompt engineering technique fixes this, because the information simply is not in the model.

Tool use is the bridge across that boundary. You describe capabilities your server offers — fetch weather, query a database, set a reminder, run a calculation — and CLD can request that your server execute them mid-conversation, then use the results to answer. The model supplies judgment about *when* a tool is needed and *what* arguments to pass; your code supplies the actual access and execution. That division of labor is the whole idea, and it is why tools are the foundation of every agentic system later in the course.

## The four-step exchange

Conceptually, a tool call is a short conversation between your server and CLD:

1. **Initial request.** Your server sends the user's question *plus* descriptions of the available tools: what each does and what inputs it takes.
2. **Tool request.** CLD reads the question, decides it needs external data, and responds not with a final answer but with a structured request: run this tool with these arguments.
3. **Data retrieval.** Your server executes the tool — calls the weather API, queries the database — and sends the result back to CLD as part of the conversation.
4. **Final response.** CLD combines the original question with the retrieved data and produces the informed answer the user sees.

Walk the weather example through it. The user asks about San Francisco weather. Your request includes a weather tool description. CLD recognizes it cannot answer from training and requests the tool with the location filled in. Your server calls a real weather service and returns current conditions. CLD phrases the final answer using that fresh data. From the user's seat it looks like CLD "knew" the weather; architecturally, CLD knew how to ask.

Notice who does what. CLD never touches the weather API, holds no credentials, and executes no code. Your server never decides whether weather data is needed. Each side does the part it is trustworthy at — and your server remains the enforcement point for authentication, authorization, rate limits, and auditing, because every tool execution passes through your code.

## Why implementation feels scrambled

Tool use has a reputation for being confusing to implement, and the confusion has a specific cause: **the order you write the code is not the order it executes.** The logical flow starts with the initial request, but you cannot send that request until you have already written:

- the **tool function** itself — the Python code that does the work (Lesson 22);
- a **JSON schema** describing the tool to CLD, so it knows the tool exists and how to call it (Lesson 23);
- **response handling** that recognizes a tool request in CLD's reply (Lesson 24);
- **execution and result formatting** that runs the function and packages the output (Lesson 25);
- **result delivery** that sends everything back for the final answer (Lesson 26);
- a **conversation loop** that repeats this until CLD is done (Lesson 27).

So you build the pieces roughly back-to-front relative to the flow diagram, and only at the end does the whole cycle turn. Keeping the four-step diagram in mind while building is the antidote: for each piece of code, ask "which step of the exchange does this serve?" The schema serves step 1, the tool request parsing serves step 2, your function serves step 3, and the result message enables step 4.

## What a tool actually is

Strip away the ceremony and a tool is two artifacts that must agree with each other:

| Artifact | Audience | Purpose |
|----------|----------|---------|
| Tool function | Your server | Executes the work; plain Python |
| Tool schema | CLD | Describes name, purpose, and inputs |

If the schema promises an argument the function does not accept, calls fail. If the function does something the schema does not describe, CLD will never ask for it correctly. Much of tool-use craftsmanship is keeping these two artifacts honest and in sync — clear names, accurate descriptions, validated inputs.

It also helps to see what tools are *not*. A tool is not a plugin CLD installs, not code CLD runs, and not a fine-tune. It is a request/response protocol layered on the same messages API you have used all course: assistant messages can contain tool requests, and user messages can contain tool results. Everything in this section is built from those two message shapes plus your own functions.

## The running project

The section builds a reminder assistant. A user says something like "set a reminder for my doctor's appointment a week from Thursday," and the system must figure out today's date and time, compute the target date, and record the reminder. That requires three tools — current datetime, date arithmetic, and reminder creation — which makes it a compact but complete example: multiple tools, chained calls where later arguments depend on earlier results, and a final confirmation. You will build it one tool at a time, then generalize to multiple tools, parallel batching, structured extraction, and finally CLD's built-in text editor tool.

## A minimal preview

Here is the shape of the initial request on Bedrock, using the Converse API. The full mechanics come in later lessons; for now, notice that tools travel with the request as a `toolConfig`:

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-east-1")
MODEL_ID = "anthropic.CLD-sonnet-4-5-20250929-v1:0"  # pin your version

weather_tool = {
    "toolSpec": {
        "name": "get_weather",
        "description": "Get current weather conditions for a city. "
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

response = client.converse(
    modelId=MODEL_ID,
    messages=[{"role": "user", "content": [{"text": "What's the weather in San Francisco?"}]}],
    toolConfig={"tools": [weather_tool]},
)

print(response["stopReason"])  # "tool_use" when CLD wants the tool
print(response["output"]["message"]["content"])
```

CLD's reply will contain a structured tool request instead of a weather report. Handling that reply is Lesson 24; first, you need a function worth calling.

## Key takeaways

- Tools bridge CLD's training-data boundary to live data and your systems.
- The exchange has four steps: request with tool descriptions, CLD's tool request, your execution, CLD's final answer.
- CLD decides and argues; your server executes and enforces.
- Implementation order is scrambled relative to the flow — map each code piece to its step.
- A tool is a function plus a schema, and the two must agree.

---

[← Previous: Providing examples](../20-providing-examples/README.md) · [Module index](../../README.md) · [Next: Tool functions →](../22-tool-functions/README.md)
