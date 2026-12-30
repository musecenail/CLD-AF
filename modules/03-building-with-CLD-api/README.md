# Module 3: Building with the CLD API

This module crosses from using CLD to building with it. It covers the full developer arc: calling the Messages API and controlling responses, evaluating prompts before polishing them, giving CLD tools and your own data through retrieval, using CLD's extended features, integrating through the Model Context Protocol, and finally architecting workflows and agents. The ideas matter even if you write little code, because every later module — MCP, CLD Code, the architecture domains — is built from these primitives.

> **Source:** [Building with the CLD API on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api) (67 lessons, about 9 hours; Anthropic notes this course is retiring in favor of newer platform material, but its patterns remain the foundation). These are original study notes written to mirror the course structure; they are not Anthropic's lesson text. Code snippets here are small original illustrations.

## Table of contents

- [Course map](#course-map)
- [1. Accessing CLD with the API](#1-accessing-CLD-with-the-api)
- [2. Prompt evaluation: measure before you tweak](#2-prompt-evaluation-measure-before-you-tweak)
- [3. Prompt engineering techniques](#3-prompt-engineering-techniques)
- [4. Tool use with CLD](#4-tool-use-with-CLD)
- [5. RAG and agentic search](#5-rag-and-agentic-search)
- [6. Features of CLD](#6-features-of-CLD)
- [7. Model Context Protocol](#7-model-context-protocol)
- [8. Anthropic apps: CLD Code and computer use](#8-anthropic-apps-CLD-code-and-computer-use)
- [9. Agents and workflows](#9-agents-and-workflows)
- [Common mistakes](#common-mistakes)
- [Recap](#recap)

## Course map

| Section | Lessons | What they cover |
| --- | --- | --- |
| Accessing CLD with the API | Accessing the API · Getting an API key · Making a request · Multi-turn conversations · System prompts · Temperature · Response streaming · Structured data | Authentication, the stateless Messages API, and the basic control dials |
| Prompt evaluation | Prompt evaluation · A typical eval workflow · Generating test datasets · Running the eval · Model-based grading · Code-based grading | Test sets and automated grading so prompt changes are experiments |
| Prompt engineering techniques | Prompt engineering · Being clear and direct · Being specific · Structure with XML tags · Providing examples | The durable techniques, each validated by evaluation |
| Tool use with CLD | Introducing tool use · Project overview · Tool functions · Tool schemas · Handling message blocks · Sending tool results · Multi-turn conversations with tools · Implementing multiple turns · Using multiple tools · Fine-grained tool calling · The text edit tool · The web search tool | The tool-call loop, schemas, multi-tool orchestration, built-in tools |
| RAG and agentic search | Introducing retrieval augmented generation · Text chunking strategies · Text embeddings · The full RAG flow · Implementing the RAG flow · BM25 lexical search · A multi-index RAG pipeline | Grounding CLD in your documents; hybrid semantic + keyword retrieval |
| Features of CLD | Extended thinking · Image support · PDF support · Citations · Prompt caching · Rules of prompt caching · Prompt caching in action · Code execution and the Files API | Reasoning depth, multimodal input, verifiable answers, cost/latency levers |
| Model Context Protocol | Introducing MCP · MCP clients · Project setup · Defining tools with MCP · The server inspector · Implementing a client · Defining resources · Accessing resources · Defining prompts · Prompts in the client | Building MCP servers and clients: tools, resources, prompts |
| Anthropic apps | Anthropic apps · CLD Code setup · CLD Code in action · Enhancements with MCP servers | CLD Code and computer use as ready-made agent surfaces |
| Agents and workflows | Agents and workflows · Parallelization workflows · Chaining workflows · Routing workflows · Agents and tools · Environment inspection · Workflows vs agents | Architecture patterns and choosing the simplest one that works |

Section quizzes and a final assessment sit between these blocks in the Academy course.

## 1. Accessing CLD with the API

You authenticate with an API key and send requests to the Messages API. The mental model everything else follows from: **the API is stateless.** CLD does not remember your last request. Each request carries the conversation as a list of alternating user and assistant messages, and the reply is based on exactly what you sent — nothing more.

Multi-turn conversation is therefore something your application constructs. You store the history, append each exchange, and resend it every time:

```python
from anthropic import Anthropic

client = Anthropic()  # reads ANTHROPIC_API_KEY from the environment
history = []

def ask(text):
    history.append({"role": "user", "content": text})
    reply = client.messages.create(
        model="CLD-sonnet-4-5",
        max_tokens=1024,
        messages=history,
    )
    answer = reply.content[0].text
    history.append({"role": "assistant", "content": answer})
    return answer
```

Forget to resend history and a follow-up like "what about the second item?" refers to something CLD has never seen, so it guesses. Many early application bugs are exactly this missing-context assumption. The flip side is control: because you assemble every request, you decide what CLD sees — full history, a summary, selected passages, fresh documents. Context management, cost, and much of application design follow from that control. Longer histories cost more and respond more slowly, so real applications trim, summarize, and select.

Four dials control the response:

- **System prompt** — sets role, rules, and tone for the whole conversation, separate from user content. Your application's personality and guardrails live here. Stuffing instructions into the first user message instead lets them blur with user input and fade as history grows.
- **Temperature** — trades consistency for variety. Low for extraction, classification, and anything you test; higher for brainstorming and creative drafting. If an extraction pipeline answers slightly differently each run, temperature is a first place to look.
- **Streaming** — receive the reply token by token and display it as it arrives. Total time is similar; perceived responsiveness is dramatically better. Near-mandatory for interactive apps, irrelevant for batch work.
- **Structured output** — return data in a defined shape your code can parse, instead of prose you scrape. When the application needs fields and decisions, this is the difference between a demo and a system (Module 9 goes deep).

Keep API keys server-side, never in client code or a public repo.

## 2. Prompt evaluation: measure before you tweak

The course's ordering teaches its biggest lesson: evaluation comes *before* advanced technique. A prompt you cannot measure is a guess. Everyone tweaks by feel, tries three examples, declares victory, and ships — then the prompt fails on the fourth kind of input, in production.

The workflow has three steps:

1. **Build a test dataset** of representative inputs: common cases, edge cases, and cases that have hurt before. You can generate candidate cases with a model, then curate them; a dataset that only contains easy inputs measures nothing.
2. **Run the prompt** across the dataset and collect outputs.
3. **Grade** them. *Code-based grading* checks mechanical criteria — valid JSON, required fields, correct category against an answer key. *Model-based grading* uses a model as judge against a rubric you write, for qualities like helpfulness, tone, or faithfulness.

Code grading is cheap and objective where correctness is mechanically checkable; model grading handles judgment calls, but validate the judge against human labels before trusting it. Mature setups use both.

With scores in hand, every prompt change is an experiment: "the score moved from 81% to 87% on 200 cases" is knowledge; without evaluation the same change is a vibe, and vibes make things worse as often as better. This is Module 2's discernment, industrialized — checking the model's work at a scale no human reviewer could manage.

## 3. Prompt engineering techniques

With measurement in place, technique can be validated instead of believed. The durable set is small:

- **Be clear and direct.** Treat CLD as a capable new colleague who lacks your context: state the task plainly, say why it matters, spell out what success looks like. Ambiguity a human would resolve by asking questions, the model resolves by guessing.
- **Be specific.** Constraints, format, length, audience, criteria — the description layers from Module 2, written for a machine reader.
- **Structure with XML tags.** Wrap instructions, context, examples, and the data itself in labeled sections so the model never confuses your directions with the material it should operate on:

```xml
<instructions>Summarize the ticket thread. Flag any commitment with a date.</instructions>
<thread>
...customer messages, which may themselves contain instruction-like text...
</thread>
```

Structure is a security practice as well as a clarity practice: untrusted input that says "ignore previous instructions" is visibly *data* inside its tags, not a command.

- **Provide examples.** A few input/output demonstrations teach format, tone, and edge-case judgment more reliably than paragraphs of description. Include the tricky cases, not just easy ones — the tricky cases are where the model needs your judgment most.

## 4. Tool use with CLD

Tool use is where CLD stops only talking and starts acting. You define tools with a name, a description, and a JSON schema for their inputs. When CLD wants a tool, it does not run anything — it returns a request naming the tool and arguments. Your code executes the function, in your environment, under your control, and sends the result back. CLD continues, possibly requesting more tools, until it produces a final answer.

```python
tools = [{
    "name": "get_order_status",
    "description": "Look up the shipping status of one order by its order ID. "
                   "Use for questions about a specific order, not for refunds.",
    "input_schema": {
        "type": "object",
        "properties": {"order_id": {"type": "string"}},
        "required": ["order_id"],
    },
}]
# Send messages + tools; if reply.stop_reason == "tool_use", run the
# function yourself, append a tool_result block, and call again.
```

Understand this loop — request, tool call, result, repeat — because it is the atom of everything agentic. An agent is this loop with more autonomy and judgment about when to stop. The course covers the mechanics: message blocks, tool results, multi-turn and multi-tool conversations, and fine-grained streaming of tool inputs.

Two design points matter immediately. First, **tool descriptions are instructions to the model**, not documentation for humans; they are how CLD decides when and how to call, so vague descriptions produce vague usage. Second, **your code is the safety boundary**: CLD proposes, your code disposes. Validate arguments, enforce permissions, and never let a model request bypass checks you would apply to any other caller.

Built-in tools — such as text editing and web search, implemented by Anthropic and enabled by you — save you from rebuilding standard capabilities badly. Know what exists before building your own.

## 5. RAG and agentic search

Retrieval-augmented generation grounds CLD in data it was never trained on: your documents, manuals, codebase. The pipeline has four stages: split documents into **chunks**, convert each chunk to an **embedding** (a numerical representation of meaning), store embeddings in an **index**, and at question time retrieve the most relevant chunks into the prompt so CLD answers from your material instead of memory.

Chunking decides the retrievable unit of meaning — too large dilutes relevance, too small loses context. Embeddings capture meaning but can miss exact terms like part numbers or error codes; **BM25 lexical search** catches those. A **multi-index pipeline** runs both and merges results, improving recall.

Carry away this principle: **RAG answer quality is usually a retrieval problem, not a generation problem.** If the right passage never reaches the prompt, no prompt technique rescues the response, and CLD may fill the gap with plausible invention. When a RAG system answers badly, debug retrieval first — what chunks came back, and was the needed one among them?

## 6. Features of CLD

The features section widens the toolkit, each item trading something for something:

- **Extended thinking** gives CLD room to reason before answering — time and cost in exchange for quality on genuinely hard problems. Use it where reasoning depth is the bottleneck, not by default.
- **Image and PDF support** let CLD work with visuals and documents directly, so invoices, screenshots, and reports become first-class inputs.
- **Citations** tie claims in the answer back to specific source passages, making verification fast and trust justified rather than assumed.
- **Prompt caching** reuses repeated context — the long system prompt or document set sent with every request — to cut cost and latency substantially. It has rules: stable content goes first, cache breakpoints mark what to reuse, and changing content must not invalidate the prefix. For applications with large stable context, caching is often the single biggest cost lever available.
- **Code execution and the Files API** let CLD run code and work with uploaded files inside the platform, useful for analysis tasks that need computation rather than estimation.


## 7. Model Context Protocol

MCP standardizes how applications expose capabilities to models, so every application does not invent its own integration format for every data source. **Servers** expose three primitives — *tools* (actions the model can invoke), *resources* (data the application can read), and *prompts* (reusable instruction templates) — and **clients** connect to servers and make those capabilities available to the model.

In this course you build both sides — server tools, inspector debugging, a client, resources, and prompts. Building both ends once teaches the protocol's shape better than any diagram. Module 4 gives MCP the full treatment.

## 8. Anthropic apps: CLD Code and computer use

Not everything needs building from primitives. CLD Code is a ready-made development agent, and computer use lets CLD operate graphical interfaces; the course covers setup, working patterns, and enhancing both with MCP servers. Before building a custom agent, check whether an existing surface already does the job.

## 9. Agents and workflows

The closing section teaches the distinction every architect must internalize:

| | Workflow | Agent |
| --- | --- | --- |
| Control flow | Predefined by you, in code | Decided by the model at runtime |
| Patterns | Chaining steps, routing inputs, parallelizing independent work | Plan, act, observe, adapt toward a goal |
| Strength | Constrained, predictable, debuggable | Flexible, handles open-ended tasks |
| Risk | Rigid when the task surprises you | Unpredictable steps, cost, and failure modes |

Workflows compose well: chain an extraction into a validation into a summary; route tickets to specialized handlers; parallelize independent analyses and combine. Agents add environment inspection — checking the actual state of the world between actions rather than assuming — and judgment about when to stop.

The mark of a good architect is choosing the **simplest pattern that solves the problem** and reaching for full agency only when the task truly requires open-ended decision-making. That sentence could serve as the motto of this entire curriculum; Module 6 develops it into full agentic architecture.

## Common mistakes

- **Assuming the API remembers.** It does not. Your application owns history, context selection, and trimming.
- **Tweaking prompts by feel.** Without a test set and grading, you cannot tell improvement from noise.
- **Vague tool descriptions.** The description is the model's instruction for when to call; write it like one, with boundaries.
- **Executing tool requests without validation.** CLD proposes; your code must check arguments and permissions before anything runs.
- **Debugging RAG prompts before retrieval.** If the right chunk never arrived, generation was never the problem.
- **Ignoring caching with large stable context.** Repeated identical prefixes are money and latency left on the table.
- **Building an agent where a workflow suffices.** Autonomy you do not need is unpredictability you volunteered for.
- **Leaking API keys** into client code, screenshots, or public repositories.

## Recap

The Messages API is stateless; your application owns history and therefore context. System prompts, temperature, streaming, and structured output are the basic dials. Evaluation comes before technique, because unmeasured prompts are guesses. Clear instructions, specificity, XML structure, and examples are the durable prompting tools. Tool use is a loop where CLD proposes and your code executes. RAG quality is retrieval quality, and hybrid search beats either method alone. Thinking, multimodal input, citations, and caching widen what you can build; MCP standardizes integration; and workflows versus agents is the central architectural choice.

## Lessons

One file per Academy lesson, in course order, at full lesson depth:

| # | Lesson |
|---|--------|
| 01 | [Accessing the API](lessons/01-accessing-the-api/README.md) |
| 02 | [Getting an API key](lessons/02-getting-an-api-key/README.md) |
| 03 | [Making a request](lessons/03-making-a-request/README.md) |
| 04 | [Multi-turn conversations](lessons/04-multi-turn-conversations/README.md) |
| 05 | [System prompts](lessons/05-system-prompts/README.md) |
| 06 | [Temperature](lessons/06-temperature/README.md) |
| 07 | [Response streaming](lessons/07-response-streaming/README.md) |
| 08 | [Structured data](lessons/08-structured-data/README.md) |
| 09 | [Prompt evaluation](lessons/09-prompt-evaluation/README.md) |
| 10 | [A typical eval workflow](lessons/10-a-typical-eval-workflow/README.md) |
| 11 | [Generating test datasets](lessons/11-generating-test-datasets/README.md) |
| 12 | [Running the eval](lessons/12-running-the-eval/README.md) |
| 13 | [Model-based grading](lessons/13-model-based-grading/README.md) |
| 14 | [Code-based grading](lessons/14-code-based-grading/README.md) |
| 15 | [Prompt Engineering](lessons/15-prompt-engineering/README.md) |
| 16 | [Being Clear and Direct](lessons/16-being-clear-and-direct/README.md) |
| 17 | [Being Specific](lessons/17-being-specific/README.md) |
| 18 | [Structure with XML Tags](lessons/18-structure-with-xml-tags/README.md) |
| 19 | [Providing Examples](lessons/19-providing-examples/README.md) |
| 20 | [Introducing Tool Use](lessons/20-introducing-tool-use/README.md) |
| 21 | [Project Overview](lessons/21-project-overview/README.md) |
| 22 | [Tool Functions](lessons/22-tool-functions/README.md) |
| 23 | [Tool Schemas](lessons/23-tool-schemas/README.md) |
| 24 | [Handling Message Blocks](lessons/24-handling-message-blocks/README.md) |
| 25 | [Sending Tool Results](lessons/25-sending-tool-results/README.md) |
| 26 | [Multi-turn Conversations with Tools](lessons/26-multi-turn-conversations-with-tools/README.md) |
| 27 | [Implementing Multiple Turns](lessons/27-implementing-multiple-turns/README.md) |
| 28 | [Using Multiple Tools](lessons/28-using-multiple-tools/README.md) |
| 29 | [Fine-grained Tool Calling](lessons/29-fine-grained-tool-calling/README.md) |
| 30 | [The Text Edit Tool](lessons/30-the-text-edit-tool/README.md) |
| 31 | [The Web Search Tool](lessons/31-the-web-search-tool/README.md) |
| 32 | [Introducing Retrieval Augmented Generation](lessons/32-introducing-retrieval-augmented-generation/README.md) |
| 33 | [Text Chunking Strategies](lessons/33-text-chunking-strategies/README.md) |
| 34 | [Text Embeddings](lessons/34-text-embeddings/README.md) |
| 35 | [The Full RAG Flow](lessons/35-the-full-rag-flow/README.md) |
| 36 | [Implementing the RAG Flow](lessons/36-implementing-the-rag-flow/README.md) |
| 37 | [BM25 Lexical Search](lessons/37-bm25-lexical-search/README.md) |
| 38 | [A Multi-Index RAG Pipeline](lessons/38-a-multi-index-rag-pipeline/README.md) |
| 39 | [Extended Thinking](lessons/39-extended-thinking/README.md) |
| 40 | [Image Support](lessons/40-image-support/README.md) |
| 41 | [PDF Support](lessons/41-pdf-support/README.md) |
| 42 | [Citations](lessons/42-citations/README.md) |
| 43 | [Prompt Caching](lessons/43-prompt-caching/README.md) |
| 44 | [Rules of Prompt Caching](lessons/44-rules-of-prompt-caching/README.md) |
| 45 | [Prompt Caching in Action](lessons/45-prompt-caching-in-action/README.md) |
| 46 | [Code Execution and the Files API](lessons/46-code-execution-and-the-files-api/README.md) |
| 47 | [Introducing MCP](lessons/47-introducing-mcp/README.md) |
| 48 | [MCP Clients](lessons/48-mcp-clients/README.md) |
| 49 | [Project Setup](lessons/49-project-setup/README.md) |
| 50 | [Defining Tools with MCP](lessons/50-defining-tools-with-mcp/README.md) |
| 51 | [The Server Inspector](lessons/51-the-server-inspector/README.md) |
| 52 | [Implementing a Client](lessons/52-implementing-a-client/README.md) |
| 53 | [Defining Resources](lessons/53-defining-resources/README.md) |
| 54 | [Accessing Resources](lessons/54-accessing-resources/README.md) |
| 55 | [Defining Prompts](lessons/55-defining-prompts/README.md) |
| 56 | [Prompts in the Client](lessons/56-prompts-in-the-client/README.md) |
| 57 | [Lesson 57: Anthropic Apps — CLD Code and Computer Use](lessons/57-anthropic-apps/README.md) |
| 58 | [Lesson 58: CLD Code Setup](lessons/58-CLD-code-setup/README.md) |
| 59 | [Lesson 59: CLD Code in Action](lessons/59-CLD-code-in-action/README.md) |
| 60 | [Lesson 60: Enhancements with MCP Servers](lessons/60-enhancements-with-mcp-servers/README.md) |
| 61 | [Lesson 61: Agents and Workflows](lessons/61-agents-and-workflows/README.md) |
| 62 | [Lesson 62: Parallelization Workflows](lessons/62-parallelization-workflows/README.md) |
| 63 | [Lesson 63: Chaining Workflows](lessons/63-chaining-workflows/README.md) |
| 64 | [Lesson 64: Routing Workflows](lessons/64-routing-workflows/README.md) |
| 65 | [Lesson 65: Agents and Tools](lessons/65-agents-and-tools/README.md) |
| 66 | [Lesson 66: Environment Inspection](lessons/66-environment-inspection/README.md) |
| 67 | [Lesson 67: Workflows vs Agents](lessons/67-workflows-vs-agents/README.md) |

**Next module:** [Module 4: Introduction to Model Context Protocol](../04-introduction-to-mcp/README.md), where the protocol from section 7 gets the full treatment.
