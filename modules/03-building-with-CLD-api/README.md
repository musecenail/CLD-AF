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

**Next module:** [Module 4: Introduction to Model Context Protocol](../04-introduction-to-mcp/README.md), where the protocol from section 7 gets the full treatment.
