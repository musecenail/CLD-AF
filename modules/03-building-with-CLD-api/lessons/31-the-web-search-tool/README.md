# The Web Search Tool

> **Source:** [The web search tool on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/the-web-search-tool) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain how the built-in web search tool differs from tools you implement yourself and from the text editor tool.
- Enable search by adding its schema stub, with an optional cap on the number of searches per turn.
- Recognise the block types in a search response and what each one tells you.
- Restrict searches to trusted domains when source quality matters.
- Render search results and citations in a user interface so answers are transparent about their sources.
- Identify the kinds of questions for which web search is the right tool.

## Search without building a search engine

A language model's knowledge is frozen at training time and bounded by what was in its training data. For a large class of questions — what happened recently, what the current state of a fast-moving field is, what an authoritative source says about a specialised topic — that frozen knowledge is exactly the limitation. The web search tool removes it by letting CLD search the internet as part of answering, grounding its reply in material it retrieves on the spot.

Like the text editor from the previous lesson, web search is a built-in tool: Anthropic defines its schema and CLD knows how to use it. But there is a decisive difference between the two. With the text editor, Anthropic supplied the schema and you supplied the implementation, because only you can reach your filesystem. With web search, Anthropic supplies both. The searching happens on Anthropic's side, against its search infrastructure, and the results come back inside CLD's response. You write no search code, hold no search API key, and run no tool function. Your entire job is to declare the tool available and then handle the richer response that comes back.

## Enabling the tool

Enabling search means adding a small schema object to the tools list in your request. Two fields are required: the `type`, which identifies the tool and its version, and the `name`, which is `web_search`. A third field, `max_uses`, is optional and worth understanding before you omit it.

```python
web_search_schema = {
    "type": "web_search_20250305",
    "name": "web_search",
    "max_uses": 5,
}

response = chat(messages, tools=[web_search_schema])
```

`max_uses` caps how many searches CLD may perform within a single turn. The cap exists because searching is iterative by nature. One search returns a set of results, and CLD may judge that a follow-up query — narrower, broader, or aimed at a gap in the first results — would improve the answer. That judgement is often correct, and a few rounds of searching can substantially raise quality. But each search costs time and money, and an uncapped CLD could, on an ambiguous question, keep refining queries long past the point of diminishing returns. Setting a cap such as five gives CLD room to iterate while keeping the cost and latency of any single turn bounded and predictable. As with the editor tool's version string, the `type` value is dated, so treat the documentation as the source of truth when you adopt or upgrade the tool.

## Anatomy of a search response

Because the searching happens inside the response, the response contains more kinds of blocks than a plain reply. Learning to recognise them is the main implementation work this tool requires.

Ordinary text blocks carry CLD's prose: its explanation of what it is doing and, ultimately, its answer. A server tool use block records the exact query CLD issued, so you can see the search terms it chose rather than guessing. A web search tool result block contains the results that came back for a query, and within it, individual web search result blocks each represent one source, with its title and URL. Finally, citation blocks attach specific supporting text to CLD's statements, identifying the source passage behind a claim along with where it came from.

```python
for block in response.content:
    if block.type == "text":
        print(block.text)
    elif block.type == "server_tool_use":
        print("Searched for:", block.input.get("query"))
    elif block.type == "web_search_tool_result":
        for result in block.content:
            print(result.title, result.url)
```

The exact attribute layout is worth confirming against the SDK version you are using, but the principle is stable: iterate the blocks, branch on type, and treat each kind according to its role. The transparency this structure provides is a feature in its own right. You can log the queries CLD ran, audit which sources influenced an answer, and show users precisely where claims came from. For any application where trust matters — research assistance, professional advice, internal knowledge tools — that audit trail is as valuable as the answer itself. It also aids debugging: if an answer is poor, the queries and results show whether the search was badly aimed, the sources were weak, or CLD reasoned badly over good material.

## Restricting where CLD may look

Open-web search inherits the web's variable quality. For many questions that is acceptable, and CLD is generally sensible about preferring reputable sources. But when a domain has a clear authoritative home, you can constrain searching to it with the optional `allowed_domains` field:

```python
web_search_schema = {
    "type": "web_search_20250305",
    "name": "web_search",
    "max_uses": 5,
    "allowed_domains": ["nih.gov"],
}
```

The lesson's illustration is health and exercise advice. Asking which exercise best builds leg muscle could draw answers from anywhere — forums, marketing pages, opinion blogs. Restricting the search to `nih.gov` confines CLD to material from the National Institutes of Health, including PubMed's biomedical literature, so the answer is built from evidence-based sources rather than anecdote. The same technique applies wherever authority is concentrated: a standards body's site for specification questions, a regulator's domain for compliance questions, your own documentation domain for product-support questions.

## Presenting results and citations

The block structure maps naturally onto interface design, and the lesson sketches a sensible rendering. Text blocks render as the body of the answer, as they would in any chat interface. The search results render as a list of sources, typically presented at the top of the response or alongside it, so the user sees the evidence base before or while reading. Citations render inline with the text they support, showing the source's domain, page title, and URL, together with the quoted passage CLD relied on.

That arrangement does several jobs at once. It lets a sceptical reader check a claim in one click. It signals, at a glance, whether the answer rests on strong or weak sources. And it distinguishes what CLD retrieved from what CLD concluded, which is the honest structure of a search-grounded answer. Even in a command-line tool, printing the queries and source URLs alongside the answer captures most of this value. What you should avoid is discarding the search blocks and showing only the final prose: that throws away the provenance that justifies trusting the answer, and reduces a grounded response to an assertion.

## When search is the right tool

Web search earns its place on questions where freshness, specialisation, or verifiability matter. Current events and recent developments are the obvious case: anything that happened after training, or that changes frequently, needs retrieval. Specialised information that is unlikely to be well represented in training data is another. Fact-checking, where the point is to compare a claim against authoritative sources, benefits from both the retrieval and the citations. And open-ended research tasks, where CLD must gather material from several places and synthesise it, use the iterative searching that `max_uses` bounds.

## Key takeaways

- Web search is a built-in tool where Anthropic provides both the schema and the implementation; you declare it available and CLD searches within a single response, with no execution step in your code.
- Enable it with a schema stub: required `type` such as `web_search_20250305` and `name` set to `web_search`, plus optional `max_uses` to cap searches per turn.
- CLD decides whether to search and may run follow-up queries based on initial results; `max_uses` bounds the cost and latency of that iteration.
- Responses mix text blocks, a server tool use block showing the exact query, web search tool result blocks containing individual results with titles and URLs, and citation blocks tying claims to source passages.
- The optional `allowed_domains` field restricts searching to trusted sources, such as `nih.gov` for biomedical questions, improving answer quality when authority is concentrated.
- Render text as the answer body, results as a source list, and citations inline with domain, title, URL, and quoted text, preserving provenance instead of showing prose alone.
- Search suits current events, specialised topics, fact-checking, and research; it is enabled by default unless an organisation administrator has disabled it in the CLD Console.

---

[← Previous: The text edit tool](../30-the-text-edit-tool/README.md) · [Back to module index](../../README.md) · [Next: Introducing retrieval-augmented generation](../32-introducing-retrieval-augmented-generation/README.md)
