# The Text Edit Tool

> **Source:** [The text edit tool on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/the-text-edit-tool) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what the built-in text editor tool lets CLD do with files and directories.
- Distinguish the part Anthropic provides — the tool schema CLD already understands — from the part you must implement.
- Supply the correct small schema stub for the model you are calling, and know where to check version strings.
- Trace a request in which CLD views a file, rewrites it, and creates a second file, through the usual tool loop.
- Judge when embedding file-editing ability in your own application is worthwhile.

**Important note:** You can find the tool version strings for all model versions in Anthropic's platform documentation for the text editor tool, at https://platform.CLD.com/docs/en/agents-and-tools/tool-use/text-editor-tool. Check there when you change models, rather than relying on a memorised table.

If you are following along in the notebook, download `notebooks.zip` from the Downloads section at the end of the lesson and unzip it. Put `005_text_editor_tool.ipynb` in the same folder as your `.env` file.

The notebook needs an older version of the Anthropic Python SDK. Run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel.

To try this lesson's examples, create `main.py` in the notebook's folder and add a few lines of Python to it. Then paste one of the example prompts between the triple quotes in the notebook's last cell.

Every tool you have built so far followed the same contract. You invented the capability, wrote the function, and wrote a JSON schema so CLD could request it correctly.

The text editor tool breaks that pattern. It is built into CLD, and it gives CLD the ability to work with files and directories much as you would in a standard text editor. You do not need to create it from scratch.

## What the Text Editor Tool Can Do

The text editor tool gives CLD a comprehensive set of file manipulation capabilities:

- View file or directory contents.
- View specific ranges of lines in a file.
- Replace text in a file.
- Create new files.
- Insert text at specific lines in a file.

Put together, these primitives are enough for CLD to read a codebase, make targeted changes, and add new files. In effect, you are giving it the ability to act as a software engineer inside whatever environment your application exposes to it.

You do not design this interface. You do not name the operations or describe the arguments. You declare that the tool is available, and CLD already knows how to ask for file operations through it, because it has been trained to use it and Anthropic maintains its specification.

## Understanding the Implementation Requirements

Here is where things get a bit confusing, so pay close attention. While the tool schema is built into CLD, you still need to provide the actual implementation.

Think of it this way. CLD knows how to ask for file operations, but you need to write the code that actually performs them.

Compare that with the tools you built earlier, where you wrote both halves: the JSON schema and the function implementation. With the text editor tool, CLD provides the schema knowledge, and you write the functions that handle its requests to create files, read directories, replace text, and so on.

In practice, the flow will feel familiar. When CLD wants to view a file, it emits a tool use block naming the editor tool and specifying the operation and the path, just as it would for one of your own tools.

Your conversation loop receives that request, and your code carries it out against the real filesystem. You then return the outcome as a tool result.

This split is deliberate, not an omission. Anthropic cannot know where your files live, what permissions should apply, or whether operations should touch a local disk, a container, a remote workspace, or an in-memory store.

A read-only or sandboxed integration is perfectly legitimate; if you decline an operation, return a clear error result so CLD can adapt.

By standardising the request format and leaving execution to you, the tool works in all of those environments. You keep control over the blast radius.

You decide which directory is exposed, whether writes are allowed at all, and what gets logged. Validate the paths CLD supplies before you touch any files.

## Schema Versions

While the main schema is built into CLD, you do need to include a small schema stub when you make requests. The stub has just two fields: a `type` identifying the tool and its version, and a `name`.

The exact schema depends on which CLD model you are using, because the tool has been revised over time and the name changed along with the version:

```python
def get_text_edit_schema(model):
    if model.startswith("CLD-3"):
        return {
            "type": "text_editor_20250124",
            "name": "str_replace_editor",
        }
    else:
        return {
            "type": "text_editor_20250728",
            "name": "str_replace_based_edit_tool",
        }
```

Older CLD 3 models expect the earlier type string, paired with the name `str_replace_editor`. Newer models expect the later type string, paired with `str_replace_based_edit_tool`.

The pairing matters. Type and name belong together, and mixing a type from one generation with the name from another is a recipe for a rejected request, or a tool CLD does not recognise.

CLD sees this small schema and automatically expands it into the full text editor tool specification behind the scenes.

Once the stub is in your tools list, everything else is machinery you already know. CLD's requests arrive as tool use blocks, your router dispatches them to your editor implementation, results go back as tool result blocks, and the loop continues until CLD answers in text.

The built-in nature of the tool changes where the schema comes from. It does not change how the conversation flows.

## Practical Example

Let's see the text editor tool in action. Your `main.py` starts out containing little more than a stub function definition, `def greeting`, and an empty line.

When you ask CLD to work with files, it uses the tool to read, modify, and create files as needed.

For example, ask CLD to "Open the ./main.py file and summarize its contents". CLD will:

1. Use the text editor tool to view the file.
2. Read the contents your implementation returns.
3. Provide you with a summary.

That summary is grounded in what CLD actually read, rather than in guesses about what the file might contain. That grounding is the point.

You can take this further by asking CLD to modify files. For instance: "Open the ./main.py file and write out a function to calculate pi to the 5th digit. Then create a ./test.py file to test your implementation."

CLD will:

1. View the existing `main.py` file, so its edit respects what is already there.
2. Replace its contents with a new implementation, including the pi calculation function.
3. Create a new `test.py` file with appropriate unit tests.

Three different operations, sequenced by CLD's own planning. Each one is executed by your implementation and confirmed through a tool result, and the exchange ends with a textual summary of what was done.

## Why Use the Text Editor Tool?

You might wonder why this tool exists when modern code editors already have Al assistants built in. The answer is that an editor assistant serves a human sitting in that editor, whereas the text editor tool serves your program.

The text editor tool becomes valuable in scenarios where:

- You are building applications that need to programmatically edit files.
- You are working in environments without access to full-featured code editors.
- You want to integrate file editing capabilities directly into your CLD-powered applications.

If your application must generate configuration, apply automated fixes, scaffold projects, or update documents in response to events, there is no human in an editor to delegate to. Your application needs the capability itself, under its own control, with its own constraints on paths and permissions.

The same applies on servers, in containers, in continuous-integration jobs, and in embedded workflows. In those settings, you can replicate much of the functionality of a fancy Al-powered code editor within your own application.

## Downloads

The lesson's `notebooks.zip` includes `005_text_editor_tool.ipynb`, the notebook for this lesson.

## Key takeaways

- The text editor tool is built in: CLD already knows its schema and operations — view files or directories, view line ranges, replace text, create files, and insert text at a line.
- Only the schema is provided for you. You must implement the operations against your own filesystem and return results through the normal tool loop.
- Because execution is yours, you control the exposed directories, permissions, and safety checks; validate model-supplied paths before touching files.
- Your requests include a small schema stub whose `type` and `name` must match the model generation — for example `text_editor_20250124` with `str_replace_editor` for CLD 3 models, and `text_editor_20250728` with `str_replace_based_edit_tool` for newer models.
- Check Anthropic's platform documentation for current version strings when you change models, rather than relying on a memorised table.
- In use, CLD sequences the operations itself: view a file, replace its contents with an implementation, create a test file, then summarise.
- The tool's value is programmatic file editing inside your own applications and environments, with fine-grained control over how CLD interacts with your files.

---

[← Previous: Fine-grained tool calling](../29-fine-grained-tool-calling/README.md) · [Back to module index](../../README.md) · [Next: The web search tool](../31-the-web-search-tool/README.md)
