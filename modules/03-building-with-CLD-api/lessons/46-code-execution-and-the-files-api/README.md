# Code Execution and the Files API

> **Source:** [Code execution and the Files API on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/code-execution-and-the-files-api) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson (`005_code_execution.ipynb` plus `streaming.csv` sample data); needs the older Anthropic Python SDK (`anthropic<1`).

## Objectives

- Upload files with the Files API and reference them by ID instead of embedding base64 data.
- Enable the server-side code execution tool and describe its sandbox: isolated container, no network.
- Combine the two: pass uploaded data into the execution container, have CLD analyze it, and download generated outputs.
- Parse the multi-block response: text, server tool use, and code execution result blocks.
- Recognise task shapes beyond data analysis that suit this combination.

## Two features that complete each other

This lesson pairs two API capabilities. The **Files API** lets you upload a file once and reference it by ID in later requests. The **code execution tool** lets CLD run Python in a sandbox Anthropic hosts. Separately each is useful; together they form a delegation workflow: you supply data as files, CLD writes and runs code over it, and results — including generated files like plots and reports — come back through the same file channel. The pairing is not incidental. The execution container has no network access, so the Files API is the way data gets in and out.

## The Files API

In Lessons 40–41, images and PDFs travelled inside the message as base64. That works, but it means re-sending the full encoded payload on every request that references the file, and it caps how large a file can practically be. The Files API replaces embedding with referencing:

1. **Upload** the file in a separate API call — image, PDF, text, CSV, and other types.
2. **Receive a metadata object** containing a unique file ID (plus filename, size, and type).
3. **Reference the ID** in subsequent messages in place of raw data.

```python
from pathlib import Path

def upload_file(path):
    return client.beta.files.upload(file=Path(path))

metadata = upload_file("streaming.csv")
print(metadata.id, metadata.filename)
```

Reference it repeatedly, across conversations, without re-uploading. This is the right default when the same document is questioned many times (pair it with prompt caching, Lessons 43–45), when files are large, or when files need to reach the code execution container. Manage the lifecycle through the same API: list uploaded files, retrieve metadata, download content, and delete files you no longer need — uploaded data persists until you remove it, so treat retention as your responsibility.

For ordinary message content, a file reference slots into the familiar block shapes: an image or document block whose source is the file ID rather than base64 data. For code execution, a dedicated block type is used, shown below.

## The code execution tool

Code execution is a **server tool**: unlike the tools you built in Section 4, you provide no implementation. You declare the predefined tool in your request, and Anthropic runs whatever code CLD writes, in an isolated Docker container, returning the results for CLD to interpret.

```python
tools = [{"type": "code_execution_20250825", "name": "code_execution"}]
```

(The dated type string versions the tool; check the docs for the current version identifier.) Key properties of the environment:

- **Isolated container.** Code runs in a sandbox, separated from your systems and from other users. CLD cannot touch your infrastructure.
- **No network access.** The container cannot call external APIs or fetch URLs. Anything the code needs must be provided — hence the Files API.
- **Iterative within one response.** CLD can execute code, inspect the output, fix errors, and execute again, multiple times in a single turn, building an analysis stepwise rather than betting everything on one script.
- **Results feed the answer.** Execution output returns to CLD, which interprets it and composes the final response — numbers in the reply come from actual computation, not estimation. Asking for pi to fifty decimal places, for instance, becomes a computation CLD performs rather than digits it recalls.

Give the response room: code plus output plus analysis needs a generous `max_tokens` (the lesson raises it to 10,000), or the turn can truncate mid-analysis.

## The combined workflow

The lesson's example analyzes a streaming service's user data — a CSV with subscription tiers, viewing hours, and a churn flag — and asks what drives churn, with at least one detailed plot in the output. The workflow:

1. Upload `streaming.csv` via the Files API, receiving its file ID.
2. Send a message containing the analysis request as text plus a **`container_upload`** block referencing the file ID. That block type is what places the file inside the execution container's filesystem.
3. Include the code execution tool in the request.
4. CLD explores the data, writes analysis code (pandas and plotting libraries are available in the container), executes it, iterates on errors or follow-up questions it poses itself, and produces findings plus a visualization file.
5. Download the generated plot through the Files API.

```python
metadata = upload_file("streaming.csv")

messages = []
add_user_message(messages, [
    {
        "type": "text",
        "text": (
            "Run a detailed analysis to determine the major drivers of churn. "
            "Your final output should include at least one detailed plot "
            "summarizing your findings."
        ),
    },
    {"type": "container_upload", "file_id": metadata.id},
])

response = chat(
    messages,
    tools=[{"type": "code_execution_20250825", "name": "code_execution"}],
)
```

Prompting still matters: specifying the deliverable (a detailed plot, not just prose) shapes what CLD builds. For analysis tasks, naming the question precisely, the output format, and any required artifacts turns an open-ended exploration into a directed one.

## Reading the response

A code-execution response interleaves several block types:

- **Text blocks** — CLD's narration, interpretation, and final answer.
- **Server tool use blocks** — the code CLD decided to run, visible for inspection. This transparency is your audit trail: you can see exactly what computation produced the numbers.
- **Code execution tool result blocks** — stdout, errors, and references to generated files from each run.

Expect multiple execution cycles in one response: exploratory code, a result, refined code, a plot. Your rendering code should walk the blocks in order, present text, and decide how much of the code and raw output to surface — end users may want only the findings and the plot; analysts will want the code as well.

## Downloading generated files

Files CLD creates in the container — plots, spreadsheets, reports — are stored and downloadable via the Files API. In the response, look for output blocks (type `bash_code_execution_output`) carrying file IDs, then fetch metadata and content:

```python
def download_generated(file_id, dest_dir="."):
    meta = client.beta.files.retrieve_metadata(file_id)
    safe_name = Path(meta.filename).name  # strip any directories
    client.beta.files.download(file_id).write_to_file(
        Path(dest_dir) / safe_name
    )
    return safe_name

for block in response.content:
    if block.type == "bash_code_execution_output":
        print("generated:", download_generated(block.file_id))
```

Sanitizing the filename before writing to disk is a small but real safety habit: filenames originate from model-generated content, so never let one dictate a path on your filesystem. The lesson's result is a multi-panel churn analysis figure — overall churn rate, driver comparisons, segment breakdowns — the kind of artifact that would take a human analyst a sitting to produce manually, delivered as a downloadable file.

## Beyond data analysis

The upload → execute → download loop generalizes well past CSV analysis:

- **Image processing:** resize, annotate, composite, or extract regions from uploaded images.
- **Document transformation:** parse uploads into structured data, convert formats, merge or split documents.
- **Computation and modelling:** simulations, optimization, financial or statistical modelling where exact arithmetic matters.
- **Report generation:** assemble formatted documents, spreadsheets, or slide-ready charts from raw inputs.

The architectural point: you retain control of inputs and outputs through the Files API, while CLD supplies the code and the iteration. It is delegation of computational work with an inspectable trail — the code it ran is right there in the response.

## Key takeaways

- The Files API uploads once and references by ID, replacing repeated base64 payloads; manage retention and deletion yourself.
- Code execution is a server tool: CLD runs Python in an isolated, network-less container, iterating within a single response.
- `container_upload` blocks place uploaded files into the container; generated files come back as downloadable file IDs.
- Responses interleave text, server tool use (the code), and execution results — walk blocks in order and surface what your users need.
- Raise `max_tokens` for code-heavy turns, specify deliverables in the prompt, and sanitize generated filenames before writing them to disk.

---

**Previous:** [Lesson 45: Prompt caching in action](../45-prompt-caching-in-action/README.md) · **Next:** [Lesson 47: Introducing MCP](../47-introducing-mcp/README.md) · [Back to module overview](../../README.md)
