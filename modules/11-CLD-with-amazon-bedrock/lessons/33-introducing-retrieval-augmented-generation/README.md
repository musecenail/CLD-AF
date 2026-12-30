# Lesson 33: Introducing RAG

**Source:** [Introducing Retrieval Augmented Generation — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/introducing-retrieval-augmented-generation)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain the problem RAG solves when documents are too large to prompt with directly.
- Compare stuffing a whole document into one prompt against retrieving selected chunks.
- Name the benefits RAG buys and the new complexity it introduces.
- Decide when RAG is worth building and when a plain long prompt is the better tool.

Retrieval Augmented Generation (RAG) helps you answer questions about large documents without sending CLD the whole document every time. You break the document into smaller pieces ahead of time, then, for each question, you find the pieces that matter and put only those in the prompt. Instead of overwhelming CLD with an entire 800-page financial report, you hand it just the sections that bear on what was asked.

## The Problem with Large Documents

Say you have a massive document and you want to ask CLD specific questions about it. You immediately hit a basic challenge: how do you get the right information to CLD without running into limits or hurting performance?

Picture a private financial report of 800-plus pages, with sections like Executive Summary, Risk Factors, and Future Outlook. Now ask, "What risk factors does this company have?" The answer is in there — but CLD can only help you if the relevant content actually reaches it.

## Option 1: Include Everything in the Prompt

The straightforward approach is to extract all the text and stuff it into a single prompt: an instruction to answer the user's question about the financial document, followed by the whole report wrapped in `financial_document` tags.

For short documents this works fine, and it has one real virtue: CLD sees everything, so a search step can't miss anything relevant. At scale, though, it runs into serious limitations:

- Hard token limits mean very long documents simply won't fit
- CLD gets less effective as prompts grow extremely long — asking it to sift hundreds of pages for a few relevant paragraphs makes answers less reliable
- Bigger prompts cost more and take longer to process, and you pay that on every question, including for the 99% of the document that had nothing to do with what was asked
- Performance degrades when there's too much information to work through

## Option 2: Break Documents into Chunks

RAG takes a smarter approach. You preprocess the document into manageable pieces, then retrieve only the relevant chunks for each question.

Here's how it works:

1. Split the document into smaller chunks — Strategy Outlook, Risk Factors, Balance Sheet, and so on
2. When a user asks a question, analyze what they're looking for
3. Find the chunks most relevant to their question
4. Include only those chunks in the prompt you send to CLD

For a question about company risks, your system identifies and retrieves the "Risk Factors" chunk, so CLD gets focused, relevant context instead of the entire document. Notice what this does to your prompt size: it stays small no matter how large the underlying collection grows, because it's governed by how many chunks you choose to include, not by the size of your corpus.

The final assembly step on Bedrock looks like this. Retrieval itself is covered in the following lessons, so here `retrieve` is a placeholder for whatever search you build:

```python
import boto3, json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def answer(question, retrieve, k=4):
    chunks = retrieve(question, k=k)  # list of strings, best first
    evidence = "\n\n".join(
        f"<chunk index='{i}'>\n{c}\n</chunk>" for i, c in enumerate(chunks)
    )
    prompt = (
        "Answer the question using only the evidence below. "
        "If the evidence does not contain the answer, say so.\n\n"
        f"<evidence>\n{evidence}\n</evidence>\n\n"
        f"Question: {question}"
    )
    resp = bedrock.invoke_model(
        modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 1024,
            "messages": [{"role": "user", "content": prompt}],
        }),
    )
    return json.loads(resp["body"].read())["content"][0]["text"]
```

Two details in that sketch matter more than they look. First, telling CLD to answer only from the evidence — and to say so when the evidence doesn't contain the answer — is what keeps your system honest. Without it, CLD may fill gaps from its training knowledge, and you lose the grounding you built RAG for. Second, wrapping each chunk in its own tag keeps your sources distinguishable, which makes citations and debugging much easier later.

## Benefits of RAG

- CLD can focus on only the most relevant content, which generally gives you sharper answers than reasoning over an entire corpus
- It scales to very large documents and to multiple documents — retrieval absorbs the growth, not your prompt
- It works across document collections, not just single files
- Smaller prompts mean faster processing and lower costs
- Updating your knowledge means re-indexing the documents that changed, not retraining anything. A new document becomes answerable as soon as you've chunked and indexed it

## Challenges with RAG

RAG introduces complexity that you now have to manage:

- You need a preprocessing step to chunk your documents, and that pipeline has to run again whenever documents change
- You need a search mechanism to find relevant chunks — embeddings, keyword matching, or both — and that decision becomes a component you own and tune
- Retrieved chunks might not contain all the context you need: a paragraph that references a table on the previous page, or a definition established three sections earlier. If that context isn't retrieved, CLD can't use it
- There are many ways to chunk text, and you have to figure out which approach works best for your material

You can chunk by equal portions, by headers and sections, by semantic meaning, or by other strategies. Each approach has tradeoffs you'll need to evaluate for your specific use case.

The deepest challenge is the missing-context one. With the stuff-everything approach, the model's job is the only job. With RAG, your answer quality is capped by your retrieval quality: a perfect model handed the wrong chunks still produces a wrong or empty answer. That's why most RAG engineering effort goes into chunking and search, not into the prompt.

## When to Use RAG

RAG shines when you're working with large documents or document collections where users ask specific questions that only require portions of the content. The preprocessing complexity pays off when you need to scale beyond what fits in a single prompt, when you want faster responses, when many queries will be served against the same collection so the preprocessing amortizes, or when you're managing costs across many queries.

Skip it when your material comfortably fits in a prompt and questions are few. A single 30-page policy document asked about twice a day doesn't need an indexing pipeline — putting the document in the prompt, ideally with prompt caching (covered later in this section), is simpler and lets CLD see everything.

The key is analyzing whether the technical overhead of chunking, search, and retrieval makes sense for your application. Sometimes the simple "dump everything in a prompt" approach works fine. Other times, RAG is what makes your system practical and performant.

## Key takeaways

- RAG = chunk documents in advance, retrieve the chunks relevant to each question, and prompt CLD with only those.
- Stuffing everything into the prompt fails on limits, attention, cost, and latency as documents grow.
- Retrieval quality caps answer quality; most of the engineering is in chunking and search.
- Instruct CLD to answer from the retrieved evidence only, and to say when it is insufficient.
- Use RAG for large collections and repeated specific questions; use a plain long prompt when the material is small and queries are rare.

---

[← Previous: Lesson 32 — The text editor tool](../32-the-text-editor-tool/README.md) · [Module index](../../README.md) · [Next: Lesson 34 — Text chunking strategies →](../34-text-chunking-strategies/README.md)
