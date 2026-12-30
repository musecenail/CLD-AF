# Lesson 21: Introducing Tool Use

> **Source:** [Introducing tool use — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/introducing-tool-use)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the core limitation tool use removes: knowledge frozen at training time, with no access to live data or external systems.
- Describe the four-step exchange between your application and CLD when a tool is called.
- Trace the weather example through that exchange.
- State what CLD does and does not do in tool use — it requests; your code executes.

Tools let CLD reach information from the outside world. They extend what it can do beyond what it learned during training.

By default, CLD knows only its training data. It cannot see current events, real-time measurements, or your external systems.

Tool use removes that limitation. You give CLD a structured way to request fresh information, and you supply that information when it asks.

## The Problem Without Tools

Everything CLD knows comes from training. That knowledge is broad, but it is frozen: no current events, no live readings, no view into your databases, APIs, or internal systems.

Ask about today's weather in San Francisco and the honest answer is a refusal. CLD has no way to know, and a well-behaved model says so instead of inventing a forecast.

For a chat product, that refusal is a dead end for your user. For an application you are building, it is worse.

Most applications exist to combine reasoning with your data: inventory, orders, documents, sensor readings, account state. A model that can only reason over what it memorized cannot do that job.

So you describe the capabilities your application offers — functions it can run, data it can fetch — and CLD can ask for them, in a structured format, mid-conversation.

Your code executes the request and hands back the result. CLD then continues with fresh information in hand.

## How Tool Use Works

Tool use is a back-and-forth between your server and CLD. One complete cycle has four moves:

1. **Initial request.** You send the user's question to CLD, along with descriptions of the tools available: what each tool does and what inputs it takes. You will learn exactly how to write those descriptions in the next lessons.
2. **Tool request.** CLD reads the question, decides it needs information it does not have, and replies not with an answer but with a structured request: call this tool, with these arguments.
3. **Data retrieval.** Your server receives the request and runs real code. You call a weather API, query a database, or read a file. This step is entirely yours: your credentials, your network, your business logic.
4. **Final response.** You send the retrieved data back to CLD as part of the conversation. CLD now holds the original question plus the fresh data, and it produces the actual answer in natural language, grounded in what your code fetched.

After that, your conversation can continue normally. Or CLD can request another tool, and the cycle repeats. Later lessons in this section build the loop that handles repeated and multiple tool calls.

Pay attention to the division of labor, because it is the most important idea in this lesson and the most commonly misunderstood:

- **CLD decides and requests.** It reads your tool descriptions, judges whether a tool is needed, chooses which one, and fills in the arguments. It never runs your code and never touches your systems directly.
- **Your application executes and returns.** It validates the request, runs the function, and sends back the result — or an error, if something went wrong.

That separation is a feature. CLD cannot call an API you did not offer, cannot use credentials it does not have, and cannot act outside the menu of tools you described.

Every action passes through your code, where you can log it, authorize it, rate-limit it, or refuse it. When people say an Al application "does things," this request/execute split is the machinery underneath.

It also explains your failure modes. If CLD requests the wrong tool or bad arguments, you have a description problem: your tool documentation was unclear.

If the tool returns garbage, that is your code's problem. If CLD ignores a tool it should have used, your description probably did not make the tool's purpose obvious.

Debugging tool use is mostly debugging the contract between the two sides.

## Weather Example in Practice

Walk the cycle concretely. Your user asks: "What's the weather in San Francisco, California?"

Your application sends that question to CLD on Vertex, together with a tool description for something like `get_weather`, which takes a location.

CLD recognizes two things: the question needs current data, and a tool exists that provides it. It responds with a tool request naming `get_weather` and the location "San Francisco, California."

Your server executes. It calls your chosen weather API with that location and gets back structured conditions: temperature, sky, wind, whatever the API returns.

You package that result and send it back to CLD in a follow-up request containing the conversation so far.

CLD now answers the original question using the fetched data. Your user sees a normal, current, accurate reply. They never see the machinery, but the machinery is the only reason the answer is possible.

Notice what did not happen. CLD did not browse anything, did not hold an API key, and did not guess. It asked, your code fetched, it answered.

## Key Benefits

Weather is the toy example. The pattern is general, and you should apply it anywhere an answer depends on information outside the model:

- **Real-time information** — prices, availability, status, measurements: current data that was not available during training.
- **External system integration** — your company's documents, tickets, and customer records, reached through your own APIs with your own access control.
- **Dynamic responses** — answers based on the most up-to-date information available, including exact computation such as arithmetic, date math, and conversions, which code does perfectly and models do approximately.
- **Structured interaction** — CLD states precisely what it needs instead of hinting in prose that your code must then parse. That covers actions, too: creating a ticket, scheduling a reminder, updating a record, all performed by your code after CLD requests them.

The benefits compound. You get answers grounded in current facts, integration with the systems you already run, and a structured exchange you can control.

On Vertex specifically, none of this changes your transport. Your tool descriptions ride along in the same Messages API request, authenticated the same way, billed to the same Google Cloud project.

Tool use is a conversation pattern, not a separate service.

In the next lesson you set up a concrete project — setting reminders from natural language — that needs three tools working together.

From there you build the machinery piece by piece: writing tool functions, describing them with JSON schemas, handling the multi-block responses CLD returns, sending results back, looping for multi-turn tool use, combining several tools, and finally using Anthropic's built-in tools for batching, structured data, text editing, and web search.

You are turning CLD from a static knowledge base into a dynamic assistant that works with live data and external systems. That opens up applications that need both Al reasoning and access to current information.

## Key takeaways

- Without tools, CLD is limited to training knowledge: no live data, no external systems, honest refusals instead of answers.
- Tool use is a four-step cycle: request with tool descriptions → CLD's structured tool request → your code executes → result returned, CLD answers.
- CLD requests; your application executes. That split is where control, security, and debugging live.
- The same pattern covers real-time data, private data, exact computation, and actions — weather is just the illustration.

---

**Previous:** [Lesson 20: Providing Examples](../20-providing-examples/README.md) · **Next:** [Lesson 22: Project Overview](../22-project-overview/README.md) · [Back to Module 12 index](../../README.md)
