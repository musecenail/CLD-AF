# Code Execution and the Files API

> **Source:** [Code execution and the Files API on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/code-execution-and-the-files-api) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson: download `notebooks.zip` and `streaming.zip` from the Downloads section at the end of the lesson, unzip them, and put `005_code_execution.ipynb` and `streaming.csv` in the same folder as your `.env` file. The notebook needs an older version of the Anthropic Python SDK — run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel.

## Objectives

- Upload files with the Files API and reference them by ID instead of embedding base64 data.
- Enable the server-side code execution tool and describe its sandbox: isolated container, no network.
- Combine the two: pass uploaded data into the execution container, have CLD analyze it, and download generated outputs.
- Parse the multi-block response: text, server tool use, and code execution result blocks.
- Recognise task shapes beyond data analysis that suit this combination.

The Anthropic API offers two powerful features that work exceptionally well together: the Files API and Code Execution. While they might seem separate at first, combining them opens up some really interesting possibilities for delegating complex tasks to CLD.

Separately each is useful; together they form a delegation workflow: you supply data as files, CLD writes and runs code over it, and results — including generated files like plots and reports — come back through the same file channel.

## Files API

The Files API provides an alternative way to handle file uploads. Instead of encoding images or PDFs directly in your messages as base64 data, you can upload files ahead of time and reference them later.

Here's how it works:

- Upload your file (image, PDF, text, etc.) to CLD using a separate API call
- Receive a file metadata object containing a unique file ID
- Reference that file ID in future messages instead of including raw file data

This approach is particularly useful when you want to reference the same file multiple times or when working with larger files that would be cumbersome to include in every request. In the image and PDF lessons, files travelled inside the message as base64, which means re-sending the full encoded payload on every request that references the file. Referencing by ID replaces embedding with pointing: you upload once and reference the file repeatedly, across conversations, without re-uploading.

For ordinary message content, a file reference slots into the familiar block shapes: an image or document block whose source is the file ID rather than base64 data. For code execution, a dedicated block type is used, shown below.

Manage the lifecycle through the same API: list uploaded files, retrieve metadata, download content, and delete files you no longer need. Uploaded data persists until you remove it, so treat retention as your responsibility.

## Code Execution Tool

Code execution is a server-based tool that doesn't require you to provide an implementation. You simply include a predefined tool schema in your request, and CLD can optionally execute Python code in an isolated Docker container.

```python
tools = [{"type": "code_execution_20250825", "name": "code_execution"}]
```

The dated type string versions the tool; check the docs for the current version identifier. Unlike the tools you built in the tool use section, there's no function of yours to run — Anthropic runs whatever code CLD writes and returns the results for CLD to interpret.

Key characteristics of the code execution environment:

- Runs in an isolated Docker container, separated from your systems and from other users — CLD cannot touch your infrastructure
- No network access (can't make external API calls or fetch URLs, so anything the code needs must be provided)
- CLD can execute code multiple times during a single conversation, inspecting output, fixing errors, and executing again within one turn
- Results are captured and interpreted by CLD for the final response, so numbers in the reply come from actual computation, not estimation — asking for pi to fifty decimal places becomes a computation CLD performs rather than digits it recalls

Give the response room: code plus output plus analysis needs a generous `max_tokens` (the lesson raises it to 10,000), or the turn can truncate mid-analysis.

## Combining Files API and Code Execution

The real power comes from using these features together. Since the Docker containers have no network access, the Files API becomes the primary way to get data in and out of the execution environment.

Here's a typical workflow:

1. Upload your data file (like a CSV) using the Files API
2. Include a container upload block in your message with the file ID
3. Ask CLD to analyze the data
4. CLD writes and executes code to process your file
5. CLD can generate outputs (like plots) that you can download

## Practical Example

Let's look at a real example using streaming service data. The CSV file contains user information including subscription tiers, viewing habits, and whether they've churned (canceled their subscription).

First, upload the file using a helper function:

```python
from pathlib import Path

def upload_file(path):
    return client.beta.files.upload(file=Path(path))

file_metadata = upload_file("streaming.csv")
print(file_metadata.id, file_metadata.filename)
```

Raise `max_tokens` in your `chat` function to 10000, so CLD has room to write its code. Then create a message that includes both the uploaded file and a request for analysis:

```python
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
    {"type": "container_upload", "file_id": file_metadata.id},
])

response = chat(
    messages,
    tools=[{"type": "code_execution_20250825", "name": "code_execution"}],
)
```

The `container_upload` block type is what places the file inside the execution container's filesystem. CLD then explores the data, writes analysis code — pandas and plotting libraries are available in the container — executes it, iterates on errors or follow-up questions it poses itself, and produces findings plus a visualization file.

Prompting still matters: specifying the deliverable (a detailed plot, not just prose) shapes what CLD builds. For analysis tasks, naming the question precisely, the output format, and any required artifacts turns an open-ended exploration into a directed one.

## Understanding the Response

When CLD uses code execution, the response contains multiple types of blocks:

- **Text blocks** — CLD's analysis and explanations
- **Server tool use blocks** — The actual code CLD decided to run, visible for inspection; this transparency is your audit trail for exactly what computation produced the numbers
- **Code execution tool result blocks** — Output from running the code: stdout, errors, and references to generated files

CLD might execute code multiple times during a single response, iteratively building up its analysis. Each execution cycle includes the code and its results. Your rendering code should walk the blocks in order, present the text, and decide how much of the code and raw output to surface — end users may want only the findings and the plot, while analysts will want the code as well.

## Downloading Generated Files

One of the most powerful features is CLD's ability to generate files (like plots or reports) and make them available for download. When CLD creates a visualization, it gets stored in the container and you can download it using the Files API.

Look for blocks with `type: "bash_code_execution_output"` in the response — these contain file IDs for generated content:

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

Sanitizing the filename before writing to disk is a small but real safety habit: filenames originate from model-generated content, so never let one dictate a path on your filesystem.

The result is a comprehensive analysis with professional visualizations that would have taken significant manual coding to produce — in the lesson's run, a multi-panel churn analysis figure with the overall churn rate, driver comparisons, and segment breakdowns, delivered as a downloadable file.

## Beyond Data Analysis

While data analysis is a natural fit, the combination of Files API and code execution opens up many possibilities:

- Image processing and manipulation — resize, annotate, composite, or extract regions from uploaded images
- Document parsing and transformation — parse uploads into structured data, convert formats, merge or split documents
- Mathematical computations and modeling — simulations, optimization, financial or statistical modeling where exact arithmetic matters
- Report generation with custom formatting — assemble formatted documents, spreadsheets, or slide-ready charts from raw inputs

The key is that you can delegate complex, computational tasks to CLD while maintaining control over the inputs and outputs through the Files API. This creates a powerful workflow where CLD becomes your coding assistant that can actually execute and iterate on solutions — with an inspectable trail, since the code it ran is right there in the response.

## Key takeaways

- The Files API uploads once and references by ID, replacing repeated base64 payloads; manage retention and deletion yourself.
- Code execution is a server tool: CLD runs Python in an isolated, network-less container, iterating within a single response.
- `container_upload` blocks place uploaded files into the container; generated files come back as downloadable file IDs.
- Responses interleave text, server tool use (the code), and execution results — walk blocks in order and surface what your users need.
- Raise `max_tokens` for code-heavy turns, specify deliverables in the prompt, and sanitize generated filenames before writing them to disk.

---

**Previous:** [Lesson 45: Prompt caching in action](../45-prompt-caching-in-action/README.md) · **Next:** [Lesson 47: Introducing MCP](../47-introducing-mcp/README.md) · [Back to module overview](../../README.md)
