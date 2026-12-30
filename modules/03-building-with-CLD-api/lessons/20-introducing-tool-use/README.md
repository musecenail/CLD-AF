# Introducing Tool Use

> **Source:** [Introducing tool use on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/introducing-tool-use) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain why a model that only knows its training data cannot answer questions about the present moment or act on outside systems.
- Describe tool use as a structured request-and-reply loop between your application and CLD.
- Trace the four steps of that loop, first in general terms and then through a weather question.
- Name the main benefits tools bring: fresh data, integration with external systems, dynamic answers, and a precise way for CLD to state what it needs.
- Recognise the division of responsibility: CLD decides what information is needed and interprets the result; your code does the actual fetching or acting.

## The wall a trained model hits

Everything CLD knows by default was fixed when it was trained. That knowledge is broad, but it is a snapshot. It does not include today's weather, the current price of a share, the contents of your database, the state of a customer's order, or anything else that changes after training or lives behind your own systems. No amount of clever prompting changes this: the information simply is not in the model.

Consider a chat application where someone asks about the weather in San Francisco, California, right now. Without any extra machinery, the only honest reply is a refusal along the lines of saying there is no access to up-to-date weather information. The model may know a great deal about San Francisco's climate in general — its fog, its mild summers — but none of that answers what the temperature is this afternoon. For the user, this is a dead end, and it is a particularly frustrating one because the question is simple and the answer plainly exists somewhere. A weather service knows it. The application just has no bridge between CLD and that service.

Tool use is that bridge. It gives CLD a structured way to say, in effect: to answer this properly I need a specific piece of information from outside, here is exactly what I need, please go and get it. Your application retrieves it and hands it back, and CLD then composes the final answer using both the original question and the fresh material. The model stops being a sealed knowledge base and becomes the reasoning layer in a larger system that can reach live data.

## The four-step loop

The exchange between your server and CLD follows a fixed rhythm. It is worth learning as a pattern, because every tool-using application you build in this section is an elaboration of these four moves.

**Step 1 — the initial request.** Your application sends CLD the user's question, and alongside it, descriptions of the tools available for fetching extra data. Those descriptions tell CLD what each tool does and what inputs it expects. At this point CLD has not seen any external data; it only knows what it *could* ask for. Think of it as handing someone a phone directory before they answer a question: they now know who they can call, even though they have not called anyone yet.

**Step 2 — the tool request.** CLD reads the question and judges whether its own knowledge is sufficient. If it is not — because the question needs current, specific, or private information — it does not guess and it does not refuse. Instead it replies with a request for a tool call, naming the tool it wants and supplying the arguments it thinks are appropriate. Crucially, CLD does not run anything itself. It has no ability to execute your code, call your APIs, or touch your databases. It only *asks*, in a structured format your code can parse reliably.

**Step 3 — data retrieval on your server.** Your application receives the request, runs the corresponding function, and that function does whatever real work is required: calling a weather API, querying a database, reading a file, performing a calculation, or even causing a side effect such as creating a record. This step happens entirely on infrastructure you control, with your credentials, your permissions, and your validation logic. That control is a feature, not a limitation — it means you decide exactly what CLD can reach and under what conditions.

**Step 4 — the final response.** Your application sends the retrieved data back to CLD as part of the conversation, together with the history so far. CLD now has everything it needs: the original question and the fresh facts. It produces the answer the user actually sees, phrased naturally and grounded in the data you supplied rather than in stale training knowledge.

## The weather question, walked through

Return to the San Francisco example and run it through the loop concretely.

The user types a question about current conditions there. Your application forwards that question to CLD and includes, in the same request, a description of a weather-fetching capability: what it is for and what it needs, such as a location. CLD recognises that current conditions are not something it can know from training, and that the offered tool matches the gap. It responds not with an answer but with a request specifying the location it wants weather for.

Your server receives that request, extracts the location, and calls a real weather API with it. The API returns live conditions — temperature, sky conditions, wind, whatever the service provides. Your code packages that result and sends it back to CLD in a follow-up message that preserves the earlier exchange.

CLD, now holding both the question and the live data, writes the final reply: a direct, current answer about San Francisco's weather, in ordinary language. From the user's point of view, they asked a question and got a correct, up-to-date answer. The intermediate machinery — the tool description, the request, the API call, the result message — is invisible to them, but it is what made the answer possible.

The same shape works far beyond weather. A question about a stock price routes to a market-data tool. A question about an order routes to your order database. A question that needs a calculation routes to code that computes reliably instead of asking the model to do arithmetic in its head. In each case CLD contributes judgement about *what* is needed and *how to present* the result, while your code contributes access and execution.

## Why this design is valuable

Four benefits stand out, and they compound.

**Real-time information.** Answers can reflect the world as it is now, not as it was during training. Anything time-sensitive — weather, prices, schedules, availability, status — becomes answerable.

**External system integration.** Tools connect CLD to databases, third-party APIs, internal services, and other software. The model can work with *your* data, which by definition was never in its training set, without you having to paste that data into every prompt in advance. CLD asks for the slice it needs, when it needs it.

**Dynamic responses.** Because the data is fetched per question, answers adapt to the moment and to the individual user. Two people asking the same question at different times, or with different accounts, can correctly receive different answers.

**Structured interaction.** The request CLD makes is not free-form prose that your code must interpret and hope it understood. It is a structured specification of which tool to run and with what arguments. That precision is what makes the loop programmable: your code can dispatch on the tool name, validate the arguments, and return a result in a known format. CLD knows exactly what it needs and has an exact channel for asking.

## What to keep in mind going forward

Tool use is a collaboration with clear boundaries. CLD never executes code and never reaches the outside world directly; it proposes tool calls and your application disposes. That means the quality of the system depends on both sides: CLD must choose tools sensibly and supply sensible arguments, and your code must implement those tools correctly, validate what it receives, and return results in a form CLD can use. The next lessons build exactly those pieces — first a small project that shows why several tools are sometimes needed for one seemingly simple request, then the functions themselves, the schemas that describe them to CLD, and the message handling that carries requests and results back and forth.

## Key takeaways

- By default CLD only knows its training data, so questions about current events, live data, or external systems cannot be answered from the model alone.
- Tool use creates a structured loop: send the question plus tool descriptions, receive CLD's request for specific data, fetch that data with your own code, then send the result back for CLD to compose the final answer.
- CLD requests; your server executes. The model never runs code or calls APIs directly, which keeps credentials, permissions, and validation under your control.
- The weather example shows the pattern end to end: recognise the missing fact, request it for a specific location, retrieve live conditions, and answer with fresh data.
- The benefits are real-time information, integration with databases and APIs, dynamic per-question answers, and a precise structured channel for CLD to state what it needs.
- This transforms CLD from a static knowledge base into a dynamic assistant that can work with live data such as weather, stock prices, and database records.

---

[← Previous: Providing examples](../19-providing-examples/README.md) · [Back to module index](../../README.md) · [Next: Project overview](../21-project-overview/README.md)
