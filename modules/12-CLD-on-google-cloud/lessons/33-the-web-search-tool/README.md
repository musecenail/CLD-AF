# Lesson 33: The Web Search Tool

> **Source:** [The web search tool — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/the-web-search-tool)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Enable CLD's built-in web search with a schema stub and a `max_uses` cap.
- Explain how server-side execution differs from the custom tools you implemented.
- Identify the block types in a search response and what each contains.
- Restrict searches to allowed domains for source quality.
- Render results and citations so users can verify claims.

CLD includes a built-in web search tool, so it can look up current or specialized information instead of answering only from training. Unlike the tools you built, this one needs no implementation from you. You declare it, and Anthropic handles the searching.

Think back to the weather example that opened this section: your code had to call an external API. Web search removes even that work. When CLD judges that a question needs fresh information, Anthropic's infrastructure runs the search, feeds the results into CLD's context, and CLD answers from them — all inside your single API request. No search API key, no retrieval code, no extra loop iterations in your application.

You have now seen all three tool categories:

- **Custom tools** — your schema, your implementation. That was the reminder project.
- **Anthropic-defined, client-executed tools** — Anthropic's schema, your implementation. That was the text editor.
- **Server tools** — Anthropic's schema and Anthropic's execution. That is web search.

Each step trades control for convenience. With web search you give up choosing the search provider and inspecting raw retrieval, and in return current information is one schema stub away. One caution before you design around it: server-tool availability can depend on platform and model, so confirm web search is supported for the model and Vertex configuration you run.

## Setting Up the Web Search Tool

Your schema is a stub, like the text editor's. The `type` and `name` fields are required, and `max_uses` is optional:

```python
web_search_schema = {
    "type": "web_search_20250305",
    "name": "web_search",
    "max_uses": 5,
}
```

Include it in the `tools` list on your request, alongside any custom tools you offer.

Set `max_uses` deliberately. It caps how many searches CLD may run in a single turn. CLD sometimes follows up, refining a query after seeing the first results, and your cap keeps that diligence bounded. Five is a sensible starting ceiling: raise it for research-style tasks, lower it when latency matters. Remember that every search adds tokens to the context, so your cap is a cost control as well as a speed control.

## How It Works

Once the schema is in your tools list, CLD decides for itself when to search. Ask about the latest developments in a fast-moving field, or current best practice on a training question — say, the best exercise for building leg muscle — and CLD will search. Ask something timeless and it may answer directly. That discretion is usually what you want, since searching costs time and money, and CLD is reasonably good at knowing when its training knowledge is thin or stale.

Your response will contain richer block types than plain text, so learn to read them:

- **Text blocks** — CLD's prose: what it is doing, and the final answer.
- **Server tool-use blocks** — the searches CLD actually ran, including the exact queries. Show these for transparency, and use them to debug why an answer came out as it did.
- **Web search tool-result blocks** — the container for what a search returned.
- **Web search result blocks** — the individual results inside that container, each with a title and a URL.
- **Citation locations** — markers attached to CLD's statements, pointing at the specific source text that supports them.

Build around the citations. CLD does not just absorb results and paraphrase from memory; it ties claims to sources, so your interface can show *which* page backs *which* sentence. Wherever trust matters — research, support, analysis — that claim-to-source link is the difference between an answer your users take on faith and one they can check.

## Restricting Search Domains

Unrestricted search returns whatever the web offers, quality included. When you want authoritative sources, limit CLD to domains you trust with the optional `allowed_domains` field:

```python
web_search_schema = {
    "type": "web_search_20250305",
    "name": "web_search",
    "max_uses": 5,
    "allowed_domains": ["nih.gov"],
}
```

For a health or fitness question, restricting CLD to `nih.gov` grounds the answer in government health research instead of content-farm blogs. The same pattern serves your other domains: your own documentation site for product support, regulatory sources for compliance questions, a shortlist of journals for scientific topics.

Treat domain restriction as a quality policy expressed in one field, and use it whenever a bad source would cost you more than a narrower search. The API also supports blocking domains; check the current documentation for the exact fields your version accepts.

## Rendering Search Results

The response structure is designed for a transparent reading experience. In your interface, you typically:

- Display the answer text as regular content.
- Show the search results as a reference list — titles and URLs — near the answer.
- Render citations inline, linked back to their sources, so each claim is one click from its evidence.
- Highlight the cited text, so users see how CLD supports its statements. You can also surface the queries CLD ran, so users see how the information was gathered.

This is not decoration. A search-backed answer asks your users to trust material neither they nor CLD wrote, and visible sources with citations are how that trust is earned and how errors get caught. Flatten the response to plain text and you have thrown away the tool's main advantage over CLD's unaided memory.

Web search also closes the arc of this section. You began with a model that could only refuse questions about the present. You end with three ways to connect it to the world: tools you build, tools Anthropic defines for you to run, and tools Anthropic runs entirely. The reminder assistant, structured extraction, file editing, and cited web answers are one pattern at different points on the control–convenience spectrum — and choosing where a capability sits on that spectrum is now a design decision you can make deliberately.

## Key takeaways

- Web search is a server tool: declare the stub, Anthropic executes searches within your request.
- `max_uses` bounds searches per turn — a latency and cost control.
- Responses carry text, server tool-use, result, and citation blocks; render citations inline and sources as references.
- `allowed_domains` enforces source quality, e.g. `nih.gov` for health questions.
- Verify server-tool availability for your model/platform combination before depending on it.

---

**Previous:** [Lesson 32: The Text Edit Tool](../32-the-text-edit-tool/README.md) · **Next:** [Lesson 34: Introducing Retrieval Augmented Generation](../34-introducing-rag/README.md) · [Back to Module 12 index](../../README.md)
