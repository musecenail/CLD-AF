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

## The wall: knowledge with a cutoff

Everything CLD knows comes from training. That knowledge is broad, but it is frozen: no current events, no real-time measurements, no view into your databases, APIs, or internal systems. Ask about today's weather in San Francisco and the honest answer is a refusal — the model has no way to know, and a well-behaved model says so rather than inventing a forecast.

For a chat product, that refusal is a dead end for the user. For an application you are building, it is worse: the whole point of most applications is to combine reasoning with *your* data — inventory, orders, documents, sensor readings, account state. A model that can only reason over what it memorized cannot do that job.

Tool use is the mechanism that breaks the wall. You describe capabilities your application offers — functions it can run, data it can fetch — and CLD can ask for them, in a structured format, mid-conversation. Your code executes the request and hands back the result, and CLD continues with fresh information in hand.

## The four-step exchange

Tool use is a back-and-forth between your server and CLD. One complete cycle has four moves:

1. **Initial request.** You send the user's question to CLD, along with descriptions of the tools available — what each tool does and what inputs it takes. (The next lessons cover exactly how those descriptions are written.)
2. **Tool request.** CLD reads the question, decides it needs information it does not have, and responds not with an answer but with a structured request: call this tool, with these arguments. For the weather question, that means requesting weather data for San Francisco specifically.
3. **Data retrieval.** Your server receives the request and runs real code — calling a weather API, querying a database, reading a file. This step is entirely yours: your credentials, your network, your business logic.
4. **Final response.** You send the retrieved data back to CLD as part of the conversation. CLD now has the original question plus the fresh data, and produces the actual answer: current conditions in San Francisco, in natural language, grounded in what your code fetched.

Then the conversation can continue normally — or CLD can request another tool, and the cycle repeats. Later lessons in this section build the loop that handles repeated and multiple tool calls.

## Who does what

The division of labor is the most important idea in this lesson, and the most commonly misunderstood:

- **CLD decides and requests.** It reads the tool descriptions, judges whether a tool is needed, chooses which one, and fills in the arguments. It never runs your code and never touches your systems directly.
- **Your application executes and returns.** It validates the request, runs the function, and sends back the result — or an error, if something went wrong.

This separation is a feature. CLD cannot call an API you did not offer, cannot use credentials it does not have, and cannot act outside the menu of tools you described. Every action passes through your code, where you can log it, authorize it, rate-limit it, or refuse it. When people say an Al application "does things," this request/execute split is the machinery underneath.

It also explains the failure modes. If CLD requests the wrong tool or bad arguments, that is a description problem — your tool documentation was unclear. If the tool returns garbage, that is your code's problem. If CLD ignores a tool it should have used, the description probably did not make the tool's purpose obvious. Debugging tool use is mostly debugging the contract between the two sides.

## The weather example, end to end

Walk the cycle concretely. The user asks: "What's the weather in San Francisco, California?"

Your application sends that question to CLD on Vertex, together with a tool description for something like `get_weather`, which takes a location. CLD recognizes two things: the question needs current data, and a tool exists that provides it. It responds with a tool request naming `get_weather` and the location "San Francisco, California."

Your server executes: it calls your chosen weather API with that location and gets back structured conditions — temperature, sky, wind, whatever the API returns. You package that result and send it back to CLD in a follow-up request containing the conversation so far.

CLD now answers the original question using the fetched data. The user sees a normal, current, accurate reply. They never see the machinery — but the machinery is the only reason the answer is possible.

Note what did *not* happen: CLD did not browse anything, did not hold an API key, and did not guess. It asked, your code fetched, it answered.

## Why this matters beyond weather

Weather is the toy example; the pattern is general. Anywhere an answer depends on information outside the model, tools apply:

- **Real-time data** — prices, availability, status, measurements.
- **Private data** — your company's documents, tickets, customer records, reached through your own APIs with your own access control.
- **Computation** — exact arithmetic, date math, conversions: things code does perfectly and models do approximately.
- **Actions** — creating a ticket, scheduling a reminder, updating a record: side effects your code performs after CLD requests them.

The benefits compound: answers grounded in current facts, integration with the systems you already run, and a structured interaction in which CLD states precisely what it needs instead of hinting in prose that your code must then parse.

On Vertex specifically, none of this changes the transport: tool descriptions ride along in the same Messages API request, authenticated the same way, billed to the same Google Cloud project. Tool use is a conversation pattern, not a separate service.

## What the rest of the section builds

The next lesson sets up a concrete project — setting reminders from natural language — that needs three tools working together. From there the section builds the machinery piece by piece: writing tool functions, describing them with JSON schemas, handling the multi-block responses CLD returns, sending results back, looping for multi-turn tool use, combining several tools, and finally using Anthropic's built-in tools for batching, structured data, text editing, and web search.

## Key takeaways

- Without tools, CLD is limited to training knowledge: no live data, no external systems, honest refusals instead of answers.
- Tool use is a four-step cycle: request with tool descriptions → CLD's structured tool request → your code executes → result returned, CLD answers.
- CLD requests; your application executes. That split is where control, security, and debugging live.
- The same pattern covers real-time data, private data, exact computation, and actions — weather is just the illustration.

---

**Previous:** [Lesson 20: Providing Examples](../20-providing-examples/README.md) · **Next:** [Lesson 22: Project Overview](../22-project-overview/README.md) · [Back to Module 12 index](../../README.md)
