# Module 11: CLD with Amazon Bedrock

> **Source course:** [CLD with Amazon Bedrock — CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock) (65 lessons)
>
> These are original study notes written for this repository. They follow the course's structure and teach the same material in new words, with new examples and code; they are not a copy of Anthropic's content. Follow the source link for the full lessons.

## Overview

This module is about running CLD inside Amazon Web Services, through Amazon Bedrock. The single most important idea is also the simplest: **it is the same CLD.** The model, its reasoning, its tool use, and its way of handling long documents all carry over. What changes is everything around the model.

Authentication becomes AWS IAM, billing lands on your AWS invoice, and data stays inside your AWS boundary, in regions you choose. For many enterprises that surrounding layer is the entire reason to choose this route: the model earns the project, but platform approval lets it ship. This module follows the course arc: access, API patterns, evaluation, prompt engineering, tool use, RAG, advanced features, MCP, and agents.

## Table of contents

- [Course map](#course-map)
- [1. Access, IAM, and the two ways to call the model](#1-access-iam-and-the-two-ways-to-call-the-model)
- [2. Working with the API](#2-working-with-the-api)
- [3. Prompt evaluation before prompt engineering](#3-prompt-evaluation-before-prompt-engineering)
- [4. Prompt engineering techniques](#4-prompt-engineering-techniques)
- [5. Tool use](#5-tool-use)
- [6. Retrieval-augmented generation](#6-retrieval-augmented-generation)
- [7. Advanced features: thinking, vision, citations, caching](#7-advanced-features-thinking-vision-citations-caching)
- [8. MCP, CLD Code, computer use, and agents](#8-mcp-CLD-code-computer-use-and-agents)
- [Common mistakes](#common-mistakes)
- [Key takeaways](#key-takeaways)
- [Next module](#next-module)

## Course map

| Section | Lessons (in course order) | What it teaches |
|---------|---------------------------|-----------------|
| Working with the API | Overview of CLD models · Accessing the API · Making a request · Multi-turn conversations · System prompts · Temperature · Streaming · Controlling model output · Structured data | The request round trip, stateless conversations you manage, and the main control dials. |
| Prompt evaluations | Prompt evaluation · A typical eval workflow · Generating test datasets · Running the eval · Model-based grading · Code-based grading | Measuring prompt quality with datasets and graders before tuning anything. |
| Prompt engineering | Prompt engineering · Being clear and direct · Being specific · Structure with XML tags · Providing examples | The proven technique set, applied after measurement exists. |
| Tool use | Introducing tool use · Tool functions · JSON schema for tools · Handling tool use responses · Running tool functions · Sending tool results · Multi-turn conversations with tools · Adding multiple tools · Batch tool use · Structured data with tools · Flexible tool extraction · The text editor tool | The tool loop built from scratch, then parallel calls and schema-constrained extraction. |
| Retrieval-augmented generation | Introducing RAG · Text chunking strategies · Text embeddings · The full RAG flow · Implementing the RAG flow · BM25 lexical search · A multi-search RAG pipeline · Reranking results · Contextual retrieval | Grounding CLD in your documents, with hybrid search and chunk context. |
| Features of CLD | Extended thinking · Image support · PDF support · Citations · Prompt caching · Rules of prompt caching | Capability and economics: deeper reasoning, multimodal input, verifiable answers, cheaper repeated prefixes. |
| Model Context Protocol | Introducing MCP · MCP clients · Project setup · Defining tools with MCP · The server inspector · Implementing a client · Defining resources · Accessing resources · Defining prompts · Prompts in the client · MCP review | Building an MCP server and client so integrations become reusable components. |
| CLD Code, computer use, agents | CLD Code in action · Enhancements with MCP servers · Parallelizing CLD Code · Automated debugging · Computer use · How computer use works · Qualities of agents | Agentic coding and GUI control, and the patterns that make agents reliable. |


## 1. Access, IAM, and the two ways to call the model

### Enablement is per account, per region

Before code can call a CLD model on Bedrock, that model must be enabled for your account, and enablement is per region. You request access to the specific models you want, in the specific regions you will run in, and only then do calls succeed. Newcomers often miss this and debug perfectly good code against an access error.

Authentication is pure AWS: no Anthropic API key to distribute or leak. Your application assumes an IAM role with least-privilege permissions — this service may invoke these models, in these regions, nothing else — with native logging and private network paths. Lean into that governance; it is much of the value you came for.

### Converse vs. InvokeModel

There are two ways to call the model, and choosing is a real architectural decision:

- **Converse** is a consistent interface across model families on Bedrock: uniform shapes for messages, tool definitions, and responses. Choose it when cross-model portability matters more than immediate access to the newest CLD capability.
- **InvokeModel** sends the native Anthropic request format and returns the native response. It tends to expose CLD-specific features sooner, because there is no translation layer waiting to catch up.

Either way, pin model identifiers deliberately. They are versioned and region-specific, and an unpinned identifier is a silent behavior change waiting for a production incident. When capacity or resilience demands it, cross-region inference profiles let requests draw on capacity across regions — worth understanding before a traffic spike, not during one.

```python
import boto3, json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

# Converse: uniform shape across model families
resp = bedrock.converse(
    modelId="anthropic.CLD-sonnet-4-5-20250929-v1:0",  # pin your version
    system=[{"text": "You are a concise technical assistant."}],
    messages=[{"role": "user", "content": [{"text": "Explain IAM roles in two sentences."}]}],
    inferenceConfig={"temperature": 0.2, "maxTokens": 512},
)
print(resp["output"]["message"]["content"][0]["text"])

# InvokeModel: native Anthropic Messages format
body = {
    "anthropic_version": "bedrock-2023-05-31",
    "max_tokens": 512,
    "temperature": 0.2,
    "system": "You are a concise technical assistant.",
    "messages": [{"role": "user", "content": "Explain IAM roles in two sentences."}],
}
resp = bedrock.invoke_model(modelId="anthropic.CLD-sonnet-4-5-20250929-v1:0",
                            body=json.dumps(body))
print(json.loads(resp["body"].read())["content"][0]["text"])
```

## 2. Working with the API

**CLD is stateless.** The service does not remember your conversation between calls; your application stores the message history and resends it with every turn. Context management (Module 10) is therefore your responsibility on Bedrock exactly as everywhere else.

The main control dials:

- **System prompt** — role, rules, tone, separate from user turns.
- **Temperature** — low for extraction/classification, high for brainstorming.
- **Streaming** — tokens as generated; perceived latency drops even though total time does not.
- **Structured data** — responses code can consume directly; prefills and stop sequences are simple levers, tool extraction (section 5) is the strong one.


## 3. Prompt evaluation before prompt engineering

The most distinctive choice in this course is its ordering: **evaluation before engineering.** Most teams do it backwards — write a prompt, try it on three examples, tweak a sentence, declare victory based on vibes. Every tweak is a trade: fixing one failure mode quietly creates another, and without measurement you cannot tell improvement from churn.

A typical eval workflow:

1. **Draft** the prompt as a template with named inputs.
2. **Build a dataset** of sample inputs — hand-written, generated, or mined from real traffic — including the awkward, malformed edge cases production will eventually supply.
3. **Run** every dataset row through the prompt and collect responses.
4. **Grade** each response. *Model-based grading* uses a model judging quality against explicit criteria, which suits open-ended output like summaries. *Code-based grading* uses deterministic checks — exact formats, required fields, numeric ranges — which suits anything structured.
5. **Change the prompt and repeat**, comparing average scores so revisions become experiments with evidence attached.

That discipline separates prompt engineering as a craft from tinkering as a hobby.

## 4. Prompt engineering techniques

Only after measurement comes the engineering itself, and the techniques are the proven set:

- **Be clear and direct.** State the task, the audience, and the desired output as if briefing a talented new colleague who knows nothing about your context.
- **Be specific, in two ways.** *Quality guidelines* control what the output looks like (length, structure, required content). *Process steps* control how CLD arrives there (brainstorm, pick, outline, then write). Guidelines suit most prompts; add steps for hard problems, decisions, and critical thinking, where forcing a wider view pays off.
- **Structure with XML tags.** Wrap instructions, documents, and examples in clearly marked regions — `<sales_records>`, `<my_code>`, `<docs>` — so the model never has to guess where your data ends and your directions begin. Tag names themselves carry meaning.
- **Provide examples.** Especially examples demonstrating the exact output format and the edge cases prose handles badly. An example is worth a paragraph of specification, because it shows rather than tells.

## 5. Tool use

Tool use is where CLD stops merely generating text and starts acting on your systems. By default CLD only knows what it was trained on — it cannot tell you today's weather or your order status. Tools bridge that gap. The logical flow has four steps:

1. **Initial request** — you send the question plus descriptions of how to get extra data.
2. **Tool request** — CLD asks for specific external data, with arguments.
3. **Data retrieval** — your server runs code against your database, internal API, or business logic.
4. **Final response** — CLD answers using the returned data.

Implementation order differs from logical order — write the function, define its JSON schema, handle tool-use/tool-result blocks, include the schema in the request — which is why tool use feels confusing at first. Build the loop from scratch; it is the mental model everything else hangs on.

Refinements worth internalizing:

- **Multiple tools** so the model can choose the right one — which makes tool descriptions user-interface design for a model reader (Module 7).
- **Batch / parallel tool use** — independent calls requested together in one turn instead of one round trip at a time. Latency adds up quickly in agent systems; parallelism where independence allows it is one of the cheapest wins available.
- **Structured extraction via tools** — forcing a tool call constrains the answer's shape through its schema. Instead of asking for JSON and hoping, you define the structure and let the mechanism enforce it. Flexible extraction patterns handle documents where some fields may legitimately be absent.
- **The text editor tool** — a built-in tool shape for viewing and editing files, a preview of agent-style work.

```python
tools = [{
    "toolSpec": {
        "name": "get_order_status",
        "description": "Look up the current status of one customer order by its ID.",
        "inputSchema": {"json": {
            "type": "object",
            "properties": {"order_id": {"type": "string", "description": "e.g. ORD-77341"}},
            "required": ["order_id"],
        }},
    }
}]
# Send with converse(toolConfig={"tools": tools}); when stopReason == "tool_use",
# run your function, then return a toolResult block in the next user message.
```

## 6. Retrieval-augmented generation

RAG grounds CLD in documents it was never trained on: your manuals, tickets, policies, codebase. Four decisions drive most of the quality:

1. **Chunking** — splitting documents into pieces small enough to retrieve precisely but large enough to retain meaning. Too large and every result drags in irrelevant material; too small and you retrieve fragments that lost their context.
2. **Embeddings** — vectors that let search match meaning rather than exact words, finding the passage about refunds when the user asked about getting their money back.
3. **Hybrid search** — adding BM25 keyword matching alongside semantic search, because exact terms like product codes, error identifiers, and part numbers are precisely where meaning-based search fails and literal matching shines. A multi-search pipeline runs both and merges results.
4. **Refinement** — *reranking* the top candidates with a more careful pass, and *contextual retrieval*: before indexing, ask CLD to write a short snippet situating each chunk inside its source document, then index snippet + chunk together. A fragment saying "the limit is 500" then carries knowledge of what limit, in what policy, it came from. For large documents, supply the opening chunks plus the preceding chunks as context instead of the whole text.

Retrieval quality caps answer quality: no prompt can rescue an answer from passages never found.

## 7. Advanced features: thinking, vision, citations, caching

- **Extended thinking** — a dedicated reasoning phase for hard problems; spend it where accuracy justifies tokens and latency.
- **Image and PDF support** — documents and screenshots enter the request directly, not as lossy text extraction.
- **Citations** — claims tied to source passages: "check for yourself" instead of "trust me."
- **Prompt caching** is the economics lever. Normally the preprocessing work on your input is thrown away after each response, then redone when the same content appears in the next request. Caching stores that work so repeated prefixes — long system prompts, reference documents, conversation history — are cheaper and faster on follow-up requests. Design rule: **stable content first, variable content last** — a timestamp at the top can defeat your whole caching strategy. Entries are short-lived, so caching pays off where content repeats in quick succession, which is most real applications.

## 8. MCP, CLD Code, computer use, and agents

**Model Context Protocol (MCP)** standardizes how applications expose tools, resources, and prompts to a model. Without it, integrating a service like GitHub means authoring schemas and functions for every operation yourself. With it, your MCP client connects to a server that already implements them. MCP and tool use are complementary, not competing: tool use is about CLD calling functions; MCP is about who provides those functions. The course builds both sides — defining tools, resources, and prompts in a server, testing with the server inspector, then implementing a client that consumes them.

**CLD Code** brings agentic coding to the terminal (MCP enhancements, parallel instances, automated debugging); **computer use** extends reach to graphical interfaces, with screenshots as feedback.

The closing lesson asks what makes agents succeed, and the pattern is consistent across both tools:

- **Focused tool sets running in loops** — a small number of simple, well-defined tools, executed iteratively until success criteria, an error, or a limit.
- **Observe first, then act** — most tool calls gather information about the environment; few modify it. Context quality determines performance.
- **High-value tasks with low error costs** — complex, knowledge-intensive work where mistakes are catchable, not high-stakes irreversible decisions.
- **Continuous evaluation** — rigorous testing against real scenarios, because that feedback loop is the only reliable way to build agents.


## Common mistakes

- **Debugging code when the model is not enabled** in that account and region.
- **Shipping an API key mindset into AWS.** Use IAM roles and least privilege; that governance is the point of the platform.
- **Leaving model IDs unpinned**, so someone else's rollout becomes your behavior change.
- **Tuning prompts without an eval dataset**, then mistaking churn for improvement.
- **Semantic-search-only RAG**, which misses exact identifiers that BM25 catches trivially.
- **Indexing naked chunks** that have lost their document context.
- **Putting variable content first** and silently defeating prompt caching.
- **Assuming feature parity or ignoring quotas** — verify features in your deployment region, and engineer retries with backoff before a spike teaches you.

## Key takeaways

- Same CLD, different surrounding platform: IAM identity, regional data residency, AWS billing and governance.
- Converse for cross-model consistency; InvokeModel for the native feature surface with least delay. Pin versions either way.
- Conversations are stateless; your application owns history and context.
- Evaluate before you engineer: datasets, model-based and code-based grading, then techniques measured against scores.
- Tool use is a loop your code executes; batch independent calls; use schemas to force structured extraction.
- RAG quality is chunking + embeddings + BM25 + reranking + contextual retrieval. Retrieval caps answer quality.
- Extended thinking, vision, and citations buy capability and verifiability; prompt caching buys economics — stable prefix first.
- MCP makes integrations reusable; effective agents use focused tools, observe before acting, pick low-error-cost work, and are continuously evaluated.
- Engineer for the platform: parity checks, quotas, retries, and the governance you came for.

## Lessons

One file per Academy lesson, in course order, at full lesson depth:

| # | Lesson |
|---|--------|
| 01 | [Lesson 1: Overview of CLD models](lessons/01-overview-of-CLD-models/README.md) |
| 02 | [Lesson 2: Accessing the API](lessons/02-accessing-the-api/README.md) |
| 03 | [Lesson 3: Making a request](lessons/03-making-a-request/README.md) |
| 04 | [Lesson 4: Multi-turn conversations](lessons/04-multi-turn-conversations/README.md) |
| 05 | [Lesson 5: System prompts](lessons/05-system-prompts/README.md) |
| 06 | [Lesson 6: Temperature](lessons/06-temperature/README.md) |
| 07 | [Lesson 7: Streaming](lessons/07-streaming/README.md) |
| 08 | [Lesson 8: Controlling model output](lessons/08-controlling-model-output/README.md) |
| 09 | [Lesson 9: Structured data](lessons/09-structured-data/README.md) |
| 10 | [Lesson 10: Prompt evaluation](lessons/10-prompt-evaluation/README.md) |
| 11 | [Lesson 11: A typical eval workflow](lessons/11-a-typical-eval-workflow/README.md) |
| 12 | [Lesson 12: Generating test datasets](lessons/12-generating-test-datasets/README.md) |
| 13 | [Lesson 13: Running the eval](lessons/13-running-the-eval/README.md) |
| 14 | [Lesson 14: Model-based grading](lessons/14-model-based-grading/README.md) |
| 15 | [Lesson 15: Code-based grading](lessons/15-code-based-grading/README.md) |
| 16 | [Lesson 16: Prompt engineering](lessons/16-prompt-engineering/README.md) |
| 17 | [Lesson 17: Being clear and direct](lessons/17-being-clear-and-direct/README.md) |
| 18 | [Lesson 18: Being specific](lessons/18-being-specific/README.md) |
| 19 | [Lesson 19: Structure with XML tags](lessons/19-structure-with-xml-tags/README.md) |
| 20 | [Lesson 20: Providing examples](lessons/20-providing-examples/README.md) |
| 21 | [Lesson 21: Introducing tool use](lessons/21-introducing-tool-use/README.md) |
| 22 | [Lesson 22: Tool functions](lessons/22-tool-functions/README.md) |
| 23 | [Lesson 23: JSON schema for tools](lessons/23-json-schema-for-tools/README.md) |
| 24 | [Lesson 24: Handling tool use responses](lessons/24-handling-tool-use-responses/README.md) |
| 25 | [Lesson 25: Running tool functions](lessons/25-running-tool-functions/README.md) |
| 26 | [Lesson 26: Sending tool results](lessons/26-sending-tool-results/README.md) |
| 27 | [Lesson 27: Multi-turn conversations with tools](lessons/27-multi-turn-conversations-with-tools/README.md) |
| 28 | [Lesson 28: Adding multiple tools](lessons/28-adding-multiple-tools/README.md) |
| 29 | [Lesson 29: Batch tool use](lessons/29-batch-tool-use/README.md) |
| 30 | [Lesson 30: Structured data with tools](lessons/30-structured-data-with-tools/README.md) |
| 31 | [Lesson 31: Flexible tool extraction](lessons/31-flexible-tool-extraction/README.md) |
| 32 | [Lesson 32: The text editor tool](lessons/32-the-text-editor-tool/README.md) |
| 33 | [Lesson 33: Introducing RAG](lessons/33-introducing-retrieval-augmented-generation/README.md) |
| 34 | [Lesson 34: Text chunking strategies](lessons/34-text-chunking-strategies/README.md) |
| 35 | [Lesson 35: Text embeddings](lessons/35-text-embeddings/README.md) |
| 36 | [Lesson 36: The full RAG flow](lessons/36-the-full-rag-flow/README.md) |
| 37 | [Lesson 37: Implementing the RAG flow](lessons/37-implementing-the-rag-flow/README.md) |
| 38 | [Lesson 38: BM25 lexical search](lessons/38-bm25-lexical-search/README.md) |
| 39 | [Lesson 39: A multi-search RAG pipeline](lessons/39-a-multi-search-rag-pipeline/README.md) |
| 40 | [Lesson 40: Reranking results](lessons/40-reranking-results/README.md) |
| 41 | [Lesson 41: Contextual retrieval](lessons/41-contextual-retrieval/README.md) |
| 42 | [Lesson 42: Extended thinking](lessons/42-extended-thinking/README.md) |
| 43 | [Lesson 43: Image support](lessons/43-image-support/README.md) |
| 44 | [Lesson 44: PDF support](lessons/44-pdf-support/README.md) |
| 45 | [Lesson 45: Citations](lessons/45-citations/README.md) |
| 46 | [Lesson 46: Prompt caching](lessons/46-prompt-caching/README.md) |
| 47 | [Lesson 47: Rules of prompt caching](lessons/47-rules-of-prompt-caching/README.md) |
| 48 | [Lesson 48: Introducing MCP](lessons/48-introducing-mcp/README.md) |
| 49 | [Lesson 49: MCP clients](lessons/49-mcp-clients/README.md) |
| 50 | [Lesson 50: Project setup](lessons/50-project-setup/README.md) |
| 51 | [Lesson 51: Defining tools with MCP](lessons/51-defining-tools-with-mcp/README.md) |
| 52 | [Lesson 52: The server inspector](lessons/52-the-server-inspector/README.md) |
| 53 | [Lesson 53: Implementing a client](lessons/53-implementing-a-client/README.md) |
| 54 | [Lesson 54: Defining resources](lessons/54-defining-resources/README.md) |
| 55 | [Lesson 55: Accessing resources](lessons/55-accessing-resources/README.md) |
| 56 | [Lesson 56: Defining prompts](lessons/56-defining-prompts/README.md) |
| 57 | [Lesson 57: Prompts in the client](lessons/57-prompts-in-the-client/README.md) |
| 58 | [Lesson 58: MCP review](lessons/58-mcp-review/README.md) |
| 59 | [Lesson 59: CLD Code in action](lessons/59-CLD-code-in-action/README.md) |
| 60 | [Lesson 60: Enhancements with MCP servers](lessons/60-enhancements-with-mcp-servers/README.md) |
| 61 | [Lesson 61: Parallelizing CLD Code](lessons/61-parallelizing-CLD-code/README.md) |
| 62 | [Lesson 62: Automated debugging](lessons/62-automated-debugging/README.md) |
| 63 | [Lesson 63: Computer use](lessons/63-computer-use/README.md) |
| 64 | [Lesson 64: How computer use works](lessons/64-how-computer-use-works/README.md) |
| 65 | [Lesson 65: Qualities of agents](lessons/65-qualities-of-agents/README.md) |

## Next module

Next: [Module 12: CLD on Google Cloud](../12-CLD-on-google-cloud/README.md).
