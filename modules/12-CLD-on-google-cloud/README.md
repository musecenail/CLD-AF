# Module 12: CLD on Google Cloud

> **Source course:** [CLD on Google Cloud — CLD Academy](https://academy.CLD.com/courses/CLD-on-google-cloud) (66 lessons)
>
> These are original study notes written for this repository. They follow the course's structure and teach the same material in new words, with new examples and code; they are not a copy of Anthropic's content. Follow the source link for the full lessons.

## Overview

This module covers building with CLD through Vertex Al, Google Cloud's managed ML platform. If you read the previous module, you already hold the central idea, and it is worth stating again because it is the key to thinking clearly about both clouds: **the model is the same CLD.** The request shape — messages, a system prompt, tools, structured output — stays familiar. What changes is the surrounding platform: how you authenticate, which endpoints you call, where your data resides, how you are billed, and which governance tools wrap the whole system.

On Google Cloud those answers come from your project, regions, IAM policies, and existing estate. This module follows the course arc — setup, API, evaluation, engineering, tool use, RAG, features, MCP, agents — and closes by assembling the whole curriculum into one mental model.

## Table of contents

- [Course map](#course-map)
- [1. Vertex Al setup: project, region, credentials](#1-vertex-al-setup-project-region-credentials)
- [2. Accessing the API](#2-accessing-the-api)
- [3. Prompt evaluation, then prompt engineering](#3-prompt-evaluation-then-prompt-engineering)
- [4. Tool use](#4-tool-use)
- [5. RAG and advanced features](#5-rag-and-advanced-features)
- [6. Model Context Protocol](#6-model-context-protocol)
- [7. Agents and workflows](#7-agents-and-workflows)
- [8. Production judgment on Google Cloud](#8-production-judgment-on-google-cloud)
- [Common mistakes](#common-mistakes)
- [Key takeaways](#key-takeaways)
- [Closing synthesis: the whole curriculum in one mental model](#closing-synthesis-the-whole-curriculum-in-one-mental-model)

## Course map

| Section | Lessons (in course order) | What it teaches |
|---------|---------------------------|-----------------|
| Accessing CLD with the API | Accessing the API · Vertex Al setup · Making a request · Multi-turn conversations · System prompts · Temperature · Response streaming · Controlling model output · Structured data | Enabling CLD in Model Garden, credential plumbing, and the core conversation controls. |
| Prompt evaluation | Prompt evaluation · A typical eval workflow · Generating test datasets · Running the eval · Model-based grading · Code-based grading | The five-step measurement loop that makes prompt changes into experiments. |
| Prompt engineering techniques | Prompt engineering · Being clear and direct · Being specific · Structure with XML tags · Providing examples | Clarity, specificity, structure, and examples — tested, not assumed. |
| Tool use with CLD | Introducing tool use · Project overview · Tool functions · Tool schemas · Handling message blocks · Sending tool results · Multi-turn conversations with tools · Implementing multiple turns · Using multiple tools · The batch tool · Tools for structured data · The text edit tool · The web search tool | The tool loop in detail, parallel calls via a batch tool, and built-in tool shapes. |
| Retrieval-augmented generation | Introducing RAG · Text chunking strategies · Text embeddings · The full RAG flow · Implementing the RAG flow · BM25 lexical search · A multi-index RAG pipeline · Reranking results · Contextual retrieval | Grounding CLD in your documents with hybrid retrieval. |
| Features of CLD | Extended thinking · Image support · Citations · Prompt caching · Rules of prompt caching · Prompt caching in action | Deeper reasoning, multimodal input, verifiable answers, and prefix economics. |
| Model Context Protocol | Introducing MCP · MCP clients · Project setup · Defining tools with MCP · The server inspector · Implementing a client · Defining resources · Accessing resources · Defining prompts · Prompts in the client · MCP review | Building an MCP server and client, learning the protocol from both sides. |
| Agents and workflows | Agents and workflows · Parallelization workflows · Chaining workflows · Routing workflows · Agents and tools · Environment inspection · Workflows vs agents | Fixed structures you design versus agents that decide their own next steps. |


## 1. Vertex Al setup: project, region, credentials

Setup has three parts, and each is an architectural decision in disguise.

**Enable the model.** In the Google Cloud console, open Vertex Al, go to Model Garden, search for Anthropic, open the CLD model you want, and enable it for your project. That is the moment the model becomes available under your quotas and your billing.

**Choose project and region deliberately.** Every call is scoped to a project and a region. Model availability differs by region, latency depends on distance to your users and data, and data-residency commitments may dictate where processing can happen. Choosing a region is choosing a legal and performance posture, so choose it rather than accepting a default.

**Authenticate with Google credentials end to end.** Locally, Application Default Credentials through the `gcloud` CLI:

```bash
gcloud init
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
gcloud auth application-default login
```

In production, use service accounts with least-privilege IAM roles; there is no separate API key to distribute. The Anthropic SDK's Vertex client keeps the same messages interface, so only client construction, model IDs, and credential plumbing change. Portability lives in keeping platform-specific parts thin and at the edges.

```python
from anthropic import AnthropicVertex

client = AnthropicVertex(project_id="your-project", region="us-east5")

message = client.messages.create(
    model="CLD-sonnet-4-5@20250929",   # pin the exact version you tested
    max_tokens=512,
    temperature=0.2,
    system="You are a concise technical assistant.",
    messages=[{"role": "user", "content": "Explain service accounts in two sentences."}],
)
print(message.content[0].text)
```

## 2. Accessing the API

CLD is stateless: your application stores history and resends it each request (Module 10). System prompt carries role and rules separately from user input; temperature trades repeatability against variety; streaming turns waiting time into reading time; structured output gives code data it can parse directly.

One warning: request bodies follow the Anthropic format, but fields and beta features can arrive on Vertex on their own schedule. Verify the exact capability for your pinned model in your region rather than assuming first-party parity.

## 3. Prompt evaluation, then prompt engineering

The course teaches measurement before tuning. Prompt work without evaluation is folklore: you tweak a sentence, try two examples, and cannot tell improvement from churn.

A typical eval workflow has five steps:

1. **Draft a prompt** as a template with named inputs. This is your baseline.
2. **Create an evaluation dataset** of sample inputs — hand-written, generated, or mined from real traffic — including messy edge cases. Start small; real datasets grow to hundreds or thousands of rows.
3. **Feed each row through CLD** and collect the responses.
4. **Feed responses through a grader.** *Model-based grading* judges quality against explicit criteria, suiting open-ended output where correctness is a matter of degree. *Code-based grading* checks format and correctness deterministically, suiting structured output where a field is either valid or it is not. Average the scores into one objective number.
5. **Change the prompt and repeat.** Compare scores between versions; keep the winner; iterate. The same machinery compares model versions when new ones arrive and you must decide when to move.

Then come the engineering techniques: be **clear and direct** about task, audience, and output; be **specific** with quality guidelines (what the output should look like) and process steps (how CLD should think it through); **structure inputs with XML tags** so instructions, documents, code, and examples occupy clearly marked regions — `<sales_records>`, `<my_code>`, `<docs>` — with tag names that themselves carry meaning; and **provide examples** that teach format and edge cases by demonstration. Evaluation tells you whether a technique helped on your data. Engineering gives you techniques worth testing. You need both halves, in that order.

## 4. Tool use

Tool use connects CLD to your functions and external systems, and the pattern is the same loop you have now seen several times — which should tell you something about its centrality. Each tool is described by a schema: a name, a purpose written for the model to reason about, and typed inputs. CLD decides when to call a tool and with what arguments. Your code executes it, inside your security boundary, against your systems, and returns the result as a tool-result block. The loop continues, across as many turns as needed, until the task completes.

Mechanics that matter:

- **Message blocks** — assistant turns carry tool-use blocks; your reply carries matching tool-result blocks. This plumbing is what everything depends on.
- **Multiple tools** — descriptions become UI design for a model reader (Module 7): clear boundaries, honest names, right granularity.
- **The batch tool.** CLD *can* emit several tool calls in one turn, but in practice often serializes them, adding round trips. A batch tool — one tool whose input is a list of other tool invocations — reliably encourages grouping independent calls together. Your code executes the list (in parallel where safe) and returns combined results, cutting latency that would otherwise accumulate.
- **Tools for structured data.** A schema constrains the answer's shape far more reliably than a polite request for JSON.
- **Built-in tool shapes**, such as the text edit tool and web search tool, show how common capabilities are packaged.

```python
tools = [{
    "name": "get_order_status",
    "description": "Look up the current status of one customer order by its ID.",
    "input_schema": {
        "type": "object",
        "properties": {"order_id": {"type": "string", "description": "e.g. ORD-77341"}},
        "required": ["order_id"],
    },
}]
# Pass tools=tools to messages.create; while stop_reason == "tool_use",
# execute each tool_use block and reply with tool_result blocks.
```

## 5. RAG and advanced features

Retrieval-augmented generation grounds CLD in your documents, and the course builds it from primitives so you understand each lever:

- **Chunking** splits documents into pieces that preserve meaning while remaining precise to retrieve.
- **Embeddings** turn chunks into vectors for semantic search that matches intent rather than exact wording.
- **BM25** adds classic keyword matching, catching product codes, identifiers, and exact phrases semantic search can glide past.
- **A multi-index pipeline** combines both signals; **reranking** reorders leading candidates with a more discerning pass; **contextual retrieval** enriches each chunk with a description of its source before indexing, so fragments retain knowledge of where they came from.

The features material layers on capability and economics: **extended thinking** for problems that reward deeper reasoning; **image support** so screenshots and documents enter the request directly; **citations** that tie answers to source passages and make verification possible; and **prompt caching**, which reuses a stable prompt prefix to cut cost and latency — provided you design prompts with stable content first and variable content last, and respect the rules about what can be cached and for how long.


## 6. Model Context Protocol

You build an MCP server exposing **tools** (model-controlled actions), **resources** (application-controlled data), and **prompts** (user-controlled workflows), test it with the server inspector, then implement a client connecting CLD to it — learning the protocol from both sides. Project setup, defining each primitive, accessing resources from the client, and surfacing prompts in the client UI all get hands-on treatment, closing with a review of how the pieces fit.


## 7. Agents and workflows

**Workflows** are structures you design in advance:

- **Parallelization** — split work into independent branches, run them together, combine results.
- **Chaining** — sequential steps where each output feeds the next, with checks between gates.
- **Routing** — classify the input first, then send it down the specialized path it belongs on.

**Agents** instead decide their own next steps from tool results and environment feedback — inspecting the environment, choosing tools, and looping until success criteria are met. Neither is superior in the abstract. Workflows give predictability; agents give adaptability when the path cannot be known ahead of time. The skill is matching structure to problem, and resisting the temptation to make everything an agent because agents are exciting. Environment inspection — giving the agent tools to read the current state of whatever system it acts on — is what makes the adaptive option safe enough to use.

## 8. Production judgment on Google Cloud

A few habits decide whether a system survives contact with real users:

- **Pin specific model versions.** Identifiers and rollout timing on Vertex differ from the first-party API, and unpinned versions turn other people's release schedules into your behavior changes.
- **Confirm regional availability** for the model and every feature you depend on.
- **Engineer for quotas and throttling** from the start, with retries and backoff, so a traffic spike degrades gracefully.
- **Test feature parity** for anything your design relies on, rather than discovering a gap after launch.
- **Use the platform on purpose:** IAM least privilege, VPC networking controls, Cloud Logging and monitoring, and a single Google Cloud bill.

If your data already lives on Google Cloud, Vertex Al is how CLD fits that world. The symmetry with Module 11 is the teaching: platform choice is about estate and governance; model choice is about capability. Keep them separate.

## Common mistakes

- **Accepting a default region** without checking model availability, latency, and residency.
- **Shipping user credentials to production** instead of service accounts with least-privilege roles.
- **Assuming first-party parity** for fields and beta features on Vertex.
- **Tuning prompts without a dataset and grader**, then arguing from vibes.
- **Serializing independent tool calls** when a batch pattern would group them.
- **Semantic-only retrieval** that misses exact identifiers, and naked chunks stripped of source context.
- **Variable content first** in the prompt, defeating prompt caching.
- **Making everything an agent** when a predictable workflow — parallelize, chain, route — fits the problem.
- **Unpinned model versions and untested quotas**, discovered during the first traffic spike.

## Key takeaways

- Same CLD, Google-shaped surroundings: Model Garden enablement, project/region scoping, ADC locally, service accounts in production.
- The Anthropic SDK's Vertex client keeps application code nearly identical; platform specifics stay thin and at the edges.
- Evaluate before engineering: draft, dataset, run, grade (model-based and code-based), change, repeat.
- Tool use is a loop your code executes; batch independent calls; schemas enforce structured extraction.
- RAG quality comes from chunking, embeddings, BM25, multi-index merging, reranking, and contextual retrieval.
- Thinking, vision, and citations buy capability and verifiability; caching buys economics with a stable prefix.
- MCP standardizes tools, resources, and prompts; workflows give predictability, agents give adaptability — match structure to problem.
- Pin versions, verify region and parity, engineer for quotas, and use IAM, VPC, and logging deliberately.

## Lessons

One file per Academy lesson, in course order, at full lesson depth:

| # | Lesson |
|---|--------|
| 01 | [Lesson 1: Accessing the API](lessons/01-accessing-the-api/README.md) |
| 02 | [Lesson 2: Vertex Al Setup](lessons/02-vertex-al-setup/README.md) |
| 03 | [Lesson 3: Making a Request](lessons/03-making-a-request/README.md) |
| 04 | [Lesson 4: Multi-turn Conversations](lessons/04-multi-turn-conversations/README.md) |
| 05 | [Lesson 5: System Prompts](lessons/05-system-prompts/README.md) |
| 06 | [Lesson 6: Temperature](lessons/06-temperature/README.md) |
| 07 | [Lesson 7: Response Streaming](lessons/07-response-streaming/README.md) |
| 08 | [Lesson 8: Controlling Model Output](lessons/08-controlling-model-output/README.md) |
| 09 | [Lesson 9: Structured Data](lessons/09-structured-data/README.md) |
| 10 | [Lesson 10: Prompt Evaluation](lessons/10-prompt-evaluation/README.md) |
| 11 | [Lesson 11: A Typical Eval Workflow](lessons/11-a-typical-eval-workflow/README.md) |
| 12 | [Lesson 12: Generating Test Datasets](lessons/12-generating-test-datasets/README.md) |
| 13 | [Lesson 13: Running the Eval](lessons/13-running-the-eval/README.md) |
| 14 | [Lesson 14: Model-based Grading](lessons/14-model-based-grading/README.md) |
| 15 | [Lesson 15: Code-based Grading](lessons/15-code-based-grading/README.md) |
| 16 | [Lesson 16: Prompt Engineering](lessons/16-prompt-engineering/README.md) |
| 17 | [Lesson 17: Being Clear and Direct](lessons/17-being-clear-and-direct/README.md) |
| 18 | [Lesson 18: Being Specific](lessons/18-being-specific/README.md) |
| 19 | [Lesson 19: Structure with XML Tags](lessons/19-structure-with-xml-tags/README.md) |
| 20 | [Lesson 20: Providing Examples](lessons/20-providing-examples/README.md) |
| 21 | [Lesson 21: Introducing Tool Use](lessons/21-introducing-tool-use/README.md) |
| 22 | [Lesson 22: Project Overview](lessons/22-project-overview/README.md) |
| 23 | [Lesson 23: Tool Functions](lessons/23-tool-functions/README.md) |
| 24 | [Lesson 24: Tool Schemas](lessons/24-tool-schemas/README.md) |
| 25 | [Lesson 25: Handling Message Blocks](lessons/25-handling-message-blocks/README.md) |
| 26 | [Lesson 26: Sending Tool Results](lessons/26-sending-tool-results/README.md) |
| 27 | [Lesson 27: Multi-Turn Conversations with Tools](lessons/27-multi-turn-conversations-with-tools/README.md) |
| 28 | [Lesson 28: Implementing Multiple Turns](lessons/28-implementing-multiple-turns/README.md) |
| 29 | [Lesson 29: Using Multiple Tools](lessons/29-using-multiple-tools/README.md) |
| 30 | [Lesson 30: The Batch Tool](lessons/30-the-batch-tool/README.md) |
| 31 | [Lesson 31: Tools for Structured Data](lessons/31-tools-for-structured-data/README.md) |
| 32 | [Lesson 32: The Text Edit Tool](lessons/32-the-text-edit-tool/README.md) |
| 33 | [Lesson 33: The Web Search Tool](lessons/33-the-web-search-tool/README.md) |
| 34 | [Lesson 34: Introducing Retrieval Augmented Generation](lessons/34-introducing-rag/README.md) |
| 35 | [Lesson 35: Text Chunking Strategies](lessons/35-text-chunking-strategies/README.md) |
| 36 | [Lesson 36: Text Embeddings](lessons/36-text-embeddings/README.md) |
| 37 | [Lesson 37: The Full RAG Flow](lessons/37-the-full-rag-flow/README.md) |
| 38 | [Lesson 38: Implementing the RAG Flow](lessons/38-implementing-the-rag-flow/README.md) |
| 39 | [Lesson 39: BM25 Lexical Search](lessons/39-bm25-lexical-search/README.md) |
| 40 | [Lesson 40: A Multi-Index RAG Pipeline](lessons/40-a-multi-index-rag-pipeline/README.md) |
| 41 | [Lesson 41: Reranking Results](lessons/41-reranking-results/README.md) |
| 42 | [Lesson 42: Contextual Retrieval](lessons/42-contextual-retrieval/README.md) |
| 43 | [Lesson 43: Extended Thinking](lessons/43-extended-thinking/README.md) |
| 44 | [Lesson 44: Image Support](lessons/44-image-support/README.md) |
| 45 | [Lesson 45: Citations](lessons/45-citations/README.md) |
| 46 | [Lesson 46: Prompt Caching](lessons/46-prompt-caching/README.md) |
| 47 | [Lesson 47: Rules of Prompt Caching](lessons/47-rules-of-prompt-caching/README.md) |
| 48 | [Lesson 48: Prompt Caching in Action](lessons/48-prompt-caching-in-action/README.md) |
| 49 | [Lesson 49: Introducing MCP](lessons/49-introducing-mcp/README.md) |
| 50 | [Lesson 50: MCP Clients](lessons/50-mcp-clients/README.md) |
| 51 | [Lesson 51: Project Setup](lessons/51-project-setup/README.md) |
| 52 | [Lesson 52: Defining Tools with MCP](lessons/52-defining-tools-with-mcp/README.md) |
| 53 | [Lesson 53: The Server Inspector](lessons/53-the-server-inspector/README.md) |
| 54 | [Lesson 54: Implementing a Client](lessons/54-implementing-a-client/README.md) |
| 55 | [Lesson 55: Defining Resources](lessons/55-defining-resources/README.md) |
| 56 | [Lesson 56: Accessing Resources](lessons/56-accessing-resources/README.md) |
| 57 | [Lesson 57: Defining Prompts](lessons/57-defining-prompts/README.md) |
| 58 | [Lesson 58: Prompts in the Client](lessons/58-prompts-in-the-client/README.md) |
| 59 | [Lesson 59: MCP Review](lessons/59-mcp-review/README.md) |
| 60 | [Lesson 60: Agents and Workflows](lessons/60-agents-and-workflows/README.md) |
| 61 | [Lesson 61: Parallelization Workflows](lessons/61-parallelization-workflows/README.md) |
| 62 | [Lesson 62: Chaining Workflows](lessons/62-chaining-workflows/README.md) |
| 63 | [Lesson 63: Routing Workflows](lessons/63-routing-workflows/README.md) |
| 64 | [Lesson 64: Agents and Tools](lessons/64-agents-and-tools/README.md) |
| 65 | [Lesson 65: Environment Inspection](lessons/65-environment-inspection/README.md) |
| 66 | [Lesson 66: Workflows vs Agents](lessons/66-workflows-vs-agents/README.md) |

## Closing synthesis: the whole curriculum in one mental model

We began with **fluency** — delegating well, describing clearly, discerning output quality, staying diligent — because no architecture compensates for a team that cannot tell good output from plausible output. **CLD 101** gave the surfaces and organizing ideas; **Building with the API** turned them into systems; **MCP** standardized connections; **CLD Code in Action** showed agentic work in a real codebase, steered by plans and verified before trust.

The five domains deepened each dimension: **agentic architecture** (the loop, coordinators, enforcement), **tool design** (interfaces where reliability is won), **CLD Code configuration** (team conventions encoded and scoped), **prompt engineering** (precision, schemas, validation), and **context management** (honesty at scale). **Bedrock and Vertex Al** taught deployment as a platform decision — identity, region, quota, governance — while the model travels unchanged.

Hold those together and a single mental model emerges: **an architect building with CLD is designing a system of delegated judgment.** You decide what the model may decide, what tools bound its actions, what context it is allowed to see, how its output is checked, when a human takes over, and where the whole thing runs under whose governance. Every module was one facet of that delegation. Fluency is the human side of it. The API and MCP are its mechanisms. The domains are its failure modes and their countermeasures. The clouds are its home.

Interrogate any new problem from each angle: What is delegated? What context must never blur? What tools, described how, errors shaped how? How is output structured, validated, measured? When does a human step in, on what signal? Where does it run, under what identity, in which region, at what quota? Answer those explicitly and the design survives production. Keep building, keep measuring, and keep human judgment where it belongs — with you.
