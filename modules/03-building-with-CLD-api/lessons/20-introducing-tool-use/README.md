# Introducing Tool Use

> **Source:** [Introducing tool use on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/introducing-tool-use) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain why a model that only knows its training data cannot answer questions about the present moment or act on outside systems.
- Describe tool use as a structured request-and-reply loop between your application and CLD.
- Trace the four steps of that loop, first in general terms and then through a weather question.
- Name the main benefits tools bring: fresh data, integration with external systems, dynamic answers, and a precise way for CLD to state what it needs.
- Recognise the division of responsibility: CLD decides what information is needed and interprets the result; your code does the actual fetching or acting.

Tools let CLD reach information from the outside world, extending what it can do beyond what it learned during training.

By default, CLD only knows its training data. That knowledge is broad, but it is a snapshot, fixed when the model was trained. It does not include today's weather, the current price of a share, the contents of your database, the state of a customer's order, or anything else that changes after training or lives behind your own systems.

No amount of clever prompting changes this. The information simply is not in the model. Tool use solves the limitation by giving CLD a structured way to request fresh information and receive it back.

## The Problem Without Tools

Ask CLD for current information, and it hits a wall. Suppose someone using your chat application asks about the weather in San Francisco, California, right now.

Without extra machinery, the only honest reply is a refusal: something along the lines of saying there is no access to up-to-date weather information.

CLD may know a great deal about San Francisco's climate in general — its fog, its mild summers. None of that answers what the temperature is this afternoon.

For your user, this is a dead end, and a frustrating one. The question is simple, and the answer plainly exists somewhere: a weather service knows it. Your application just has no bridge between CLD and that service.

Tool use is that bridge. It gives CLD a structured way to say, in effect: to answer this properly I need a specific piece of information from outside, here is exactly what I need, please go and get it.

Your application retrieves it and hands it back. CLD then composes the final answer using both the original question and the fresh material. The model stops being a sealed knowledge base and becomes the reasoning layer in a larger system that can reach live data.

## How Tool Use Works

Tool use follows a specific back-and-forth pattern between your application and CLD. Learn it as a pattern, because every tool-using application you build in this section is an elaboration of these four moves.

1. **Initial Request.** You send CLD the user's question, and alongside it, descriptions of the tools available for fetching extra data. Those descriptions tell CLD what each tool does and what inputs it expects. At this point CLD has seen no external data; it only knows what it *could* ask for. Think of it as handing someone a phone directory before they answer a question: they now know who they can call, even though they have not called anyone yet.

2. **Tool Request.** CLD reads the question and judges whether its own knowledge is sufficient. If it is not — because the question needs current, specific, or private information — it does not guess and it does not refuse. Instead it replies with a request for a tool call, naming the tool it wants and supplying the arguments it thinks are appropriate.

   Crucially, CLD does not run anything itself. It has no ability to execute your code, call your APIs, or touch your databases. It only *asks*, in a structured format your code can parse reliably.

3. **Data Retrieval.** Your server receives the request and runs code to fetch the requested information. That code does whatever real work is required: calling a weather API, querying a database, reading a file, performing a calculation, or even causing a side effect such as creating a record.

   This step happens entirely on infrastructure you control, with your credentials, your permissions, and your validation logic. That control is a feature, not a limitation: you decide exactly what CLD can reach, and under what conditions.

4. **Final Response.** You send the retrieved data back to CLD as part of the conversation, together with the history so far. CLD now has everything it needs — the original question and the fresh facts — and generates the complete answer your user actually sees, phrased naturally and grounded in the data you supplied rather than in stale training knowledge.

## Weather Example in Practice

Now run the San Francisco question through that loop, concretely.

Your user types a question about current conditions there. Your application forwards the question to CLD and includes, in the same request, instructions describing a weather-fetching capability: what it is for, and what it needs, such as a location.

CLD recognises that current conditions are not something it can know from training, and that the tool you offered matches the gap. It responds not with an answer but with a request, specifying the location it wants weather for.

Your server receives that request, extracts the location, and calls a real weather API with it. The API returns live conditions: temperature, sky conditions, wind, whatever the service provides.

Your code packages that result and sends it back to CLD in a follow-up message that preserves the earlier exchange. CLD, now holding both the question and the live data, writes the final reply: a direct, current answer about San Francisco's weather, in ordinary language.

Your user just sees a correct, up-to-date answer. The machinery behind it — tool description, request, API call, result message — stays invisible, but it made the answer possible.

The same shape works far beyond weather. A question about a stock price routes to a market-data tool. A question about an order routes to your order database. A question that needs a calculation routes to code that computes reliably, instead of asking the model to do arithmetic in its head.

In each case, CLD contributes judgement about *what* is needed and *how to present* the result. Your code contributes access and execution.

## Key Benefits

Four benefits stand out, and they compound.

- **Real-time Information.** Your answers can reflect the world as it is now, not as it was during training. Anything time-sensitive — weather, prices, schedules, availability, status — becomes answerable.
- **External System Integration.** You connect CLD to databases, third-party APIs, internal services, and other software. CLD can work with *your* data, which by definition was never in its training set, without you pasting that data into every prompt in advance. It asks for the slice it needs, when it needs it.
- **Dynamic Responses.** Because you fetch data per question, answers adapt to the moment and to the individual user. Two people asking the same question at different times, or with different accounts, can correctly receive different answers.
- **Structured Interaction.** CLD knows exactly what information it needs and has an exact channel for asking. Its request is not free-form prose your code must interpret and hope it understood; it is a structured specification of which tool to run and with what arguments. That precision makes the loop programmable: your code can dispatch on the tool name, validate the arguments, and return a result in a known format.

Tool use transforms CLD from a static knowledge base into a dynamic assistant that can work with live data. That opens up applications that need current information, whether that is weather data, stock prices, database queries, or any other real-time information your users might need.

Keep the boundaries in mind: CLD never executes code or reaches the outside world directly. It proposes tool calls; your application disposes.

So the quality of your system depends on both sides. CLD must choose tools sensibly and supply sensible arguments. Your code must implement those tools correctly, validate what it receives, and return results in a form CLD can use.

The next lessons build those pieces: a small project showing why several tools are sometimes needed for one simple request, then the functions, their schemas, and the message handling.

## Key takeaways

- By default CLD only knows its training data, so questions about current events, live data, or external systems cannot be answered from the model alone.
- Tool use creates a structured loop: send the question plus tool descriptions, receive CLD's request for specific data, fetch that data with your own code, then send the result back for CLD to compose the final answer.
- CLD requests; your server executes. The model never runs code or calls APIs directly, which keeps credentials, permissions, and validation under your control.
- The weather example shows the pattern end to end: recognise the missing fact, request it for a specific location, retrieve live conditions, and answer with fresh data.
- The benefits are real-time information, integration with databases and APIs, dynamic per-question answers, and a precise structured channel for CLD to state what it needs.
- This transforms CLD from a static knowledge base into a dynamic assistant that can work with live data such as weather, stock prices, and database records.

---

[← Previous: Providing examples](../19-providing-examples/README.md) · [Back to module index](../../README.md) · [Next: Project overview](../21-project-overview/README.md)
