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

**Important note:** Web search is enabled for your organization unless an administrator has disabled it in the CLD Console.

If you are following along in the notebook, download `notebooks.zip` from the Downloads section at the end of the lesson and unzip it. Put `006_web_search.ipynb` in the same folder as your `.env` file.

The notebook needs an older version of the Anthropic Python SDK. Run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel.

To run a search, make three changes to the notebook's last cell. Paste this lesson's first code block at the top, type a prompt between the triple quotes — such as `Search the web for the best exercise for gaining leg muscle` — and change `chat(messages)` to `chat(messages, tools=[web_search_schema])`.

CLD includes a built-in web search tool. It lets CLD search the internet for current or specialized information while it answers your questions.

Your model's knowledge is frozen at training time; web search removes that limit by retrieving material on the spot and grounding the reply in it. It also helps you debug: the queries and results show whether a poor answer came from a badly aimed search, weak sources, or bad reasoning over good material.

Like the text editor from the previous lesson, web search is a built-in tool: Anthropic defines its schema and CLD knows how to use it. But there is a decisive difference between the two.

With the text editor, Anthropic supplied the schema and you supplied the implementation, because only you can reach your filesystem. With web search, Anthropic supplies both.

Unlike other tools where you need to provide the implementation, CLD handles the entire search process automatically. The searching happens on Anthropic's side, against its search infrastructure, and the results come back inside CLD's response.

You write no search code, hold no search API key, and run no tool function. You just provide a simple schema to enable it, and then handle the richer response that comes back.

## Setting Up the Web Search Tool

To use the web search tool, you create a schema object and add it to the tools list in your request. The `type` and `name` fields are required, and `max_uses` is optional:

```python
web_search_schema = {
    "type": "web_search_20250305",
    "name": "web_search",
    "max_uses": 5,
}

response = chat(messages, tools=[web_search_schema])
```

The `type` identifies the tool and its version, and the `name` is `web_search`. As with the editor tool's version string, the `type` value is dated, so treat the documentation as your source of truth when you adopt or upgrade the tool.

The `max_uses` field limits how many searches CLD can perform in a single turn. It is worth understanding before you leave it out.

Searching is iterative by nature. A single search returns multiple results, and CLD might decide that a follow-up query — narrower, broader, or aimed at a gap in the first results — would improve the answer.

That judgement is often correct, and a few rounds of searching can substantially raise quality. But each search costs time and money.

An uncapped CLD could, on an ambiguous question, keep refining queries long past the point of diminishing returns. Setting a cap such as five gives CLD room to iterate while keeping the cost and latency of any single turn bounded and predictable.

## How the Response Works

Because the searching happens inside the response, the response contains more kinds of blocks than a plain reply. Learning to recognise them is the main implementation work this tool requires of you.

When CLD uses the web search tool, the response contains several types of blocks:

- **Text blocks** — CLD's explanation of what it's doing, and ultimately its answer.
- **ServerToolUseBlock** — shows the exact search query CLD used, so you can see the terms it chose rather than guessing.
- **WebSearchToolResultBlock** — contains the search results that came back for a query.
- **WebSearchResultBlock** — individual search results, each with its title and URL.
- **Citation blocks** — the specific text that supports CLD's statements, identifying the source passage behind a claim along with where it came from.

You handle them the way you handle blocks elsewhere: iterate the content and branch on type.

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

This structure lets you see exactly what CLD searched for and which sources it found. Citations include the specific text CLD used to support its answers, along with the source URLs.

That transparency is a feature in its own right. You can log the queries CLD ran, audit which sources influenced an answer, and show users precisely where claims came from.

## Restricting Search Domains

Open-web search inherits the web's variable quality. For many questions that is acceptable, and CLD is generally sensible about preferring reputable sources.

But when a domain has a clear authoritative home, you can limit searches to specific domains using the optional `allowed_domains` field. This is particularly useful when you want reliable, authoritative sources:

```python
web_search_schema = {
    "type": "web_search_20250305",
    "name": "web_search",
    "max_uses": 5,
    "allowed_domains": ["nih.gov"],
}
```

For example, when you ask about medical or exercise advice, restricting to domains like PubMed (nih.gov) ensures you get evidence-based information rather than random blog content. PubMed comprises more than 38 million citations for biomedical literature.

Asking which exercise best builds leg muscle could otherwise draw answers from anywhere: forums, marketing pages, opinion blogs. Restricting the search to `nih.gov` confines CLD to material from the National Institutes of Health, so the answer is built from evidence rather than anecdote.

The same technique applies wherever authority is concentrated. Think of a standards body's site for specification questions, a regulator's domain for compliance questions, or your own documentation domain for product-support questions.

## Rendering Search Results

The different block types in the response are designed for specific UI rendering, and they map naturally onto interface design:

- Render text blocks as regular content — the body of the answer, as in any chat interface.
- Display web search results as a list of sources at the top, so the user sees the evidence base before or while reading.
- Show citations inline with the text they support, including the source domain, page title, URL, and quoted text.

This structure helps users understand how CLD arrived at its answers and provides transparency about the sources being used. The citation format makes it clear which specific information came from which sources, building trust in the Al's responses.

What you should avoid is discarding the search blocks and showing only the final prose. That throws away the provenance that justifies trusting the answer, and reduces a grounded response to an assertion.

## Practical Usage

The web search tool works best for:

- Current events and recent developments — anything that happened after training, or that changes frequently, needs retrieval.
- Specialized information not in CLD's training data, or unlikely to be well represented there.
- Fact-checking and finding authoritative sources, where the point is to compare a claim against them; this benefits from both the retrieval and the citations.
- Research tasks requiring up-to-date information, where CLD must gather material from several places and synthesise it, using the iterative searching that `max_uses` bounds.

Simply include the schema in your tools array when you make API calls. CLD will automatically decide when a web search would help answer the user's question.

## Downloads

The lesson's `notebooks.zip` includes `006_web_search.ipynb`, the notebook for this lesson, and a completed version.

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
