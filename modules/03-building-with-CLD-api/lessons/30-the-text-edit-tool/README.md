# The Text Edit Tool

> **Source:** [The text edit tool on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/the-text-edit-tool) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what the built-in text editor tool lets CLD do with files and directories.
- Distinguish the part Anthropic provides — the tool schema CLD already understands — from the part you must implement.
- Supply the correct small schema stub for the model you are calling, and know where to check version strings.
- Trace a request in which CLD views a file, rewrites it, and creates a second file, through the usual tool loop.
- Judge when embedding file-editing ability in your own application is worthwhile.

## A tool CLD already knows

Every tool so far in this section followed the same contract: you invented the capability, wrote the function, and wrote a JSON schema describing it so CLD could request it correctly. The text editor tool breaks that pattern in an instructive way. It is a built-in tool, meaning CLD has been trained to use it and Anthropic maintains its specification. You do not design its interface, name its operations, or describe its arguments. You declare that it is available, and CLD already knows how to ask for file operations through it.

The capability itself is broad, covering the operations you would expect from a text editor. CLD can view the contents of a file, or list what a directory contains. It can view a specific range of lines, which matters when a file is long and only one region is relevant. It can replace a piece of text with new text, the workhorse operation for modifying code. It can create a brand-new file with given contents. And it can insert text at a particular line, for additions that do not replace anything. Together these primitives are enough for CLD to read a codebase, make targeted changes, and add new files — in effect, to work as a software engineer inside whatever environment your application exposes to it.

## Built-in schema, bring-your-own implementation

The confusing point, and the lesson dwells on it for good reason, is that "built-in" describes only half of the tool. The schema — the specification of operations and arguments — is built into CLD. The implementation — code that actually opens files, reads directories, performs replacements, and writes results — is yours to provide.

Contrast this with the tools you built earlier, where you supplied both halves: schema and function. Here Anthropic supplies the first half and you supply the second. When CLD wants to view a file, it emits a tool use block naming the editor tool and specifying the operation and path, exactly as it would for one of your own tools. Your conversation loop receives that request, and your code must carry it out against the real filesystem and return the outcome as a tool result. If CLD asks to replace text, your code finds the target text, performs the substitution, writes the file, and reports success or failure. If it asks to create a file, your code creates it.

This split is a deliberate design, not an omission. Anthropic cannot know where your files live, what permissions should apply, or whether operations should touch a local disk, a container, a remote workspace, or an in-memory store. By standardising the request format and leaving execution to you, the tool becomes usable in all of those environments, and you retain control over the blast radius. You decide which directory is exposed, whether writes are allowed at all, and what gets logged. A read-only integration that only implements viewing is perfectly legitimate; so is a sandboxed one that confines CLD to a scratch project folder. The schema being fixed does not oblige you to honour every operation it can express — though if you decline an operation, return a clear error result so CLD understands the constraint and can adapt, following the error-reporting pattern from the multi-turn lessons.

## The schema stub and its versions

Although you do not write the full schema, you do include a small stub in the tools list when calling the API. The stub has just two fields: a `type` identifying the tool and its version, and a `name`. CLD recognises the stub and expands it internally into the complete editor specification. The catch is that the correct stub depends on which model generation you are calling, because the tool has been revised over time and the name changed along with the version.

```python
def text_editor_schema(model):
    if model.startswith("CLD-3"):
        return {
            "type": "text_editor_20250124",
            "name": "str_replace_editor",
        }
    return {
        "type": "text_editor_20250728",
        "name": "str_replace_based_edit_tool",
    }
```

Older CLD 3 models expect the earlier type string paired with the name `str_replace_editor`. Newer models expect the later type string paired with `str_replace_based_edit_tool`. The pairing matters: type and name belong together, and mixing a type from one generation with the name from another is a recipe for a rejected request or a tool CLD does not recognise. Wrapping the choice in a small helper keyed off the model string, as above, keeps the rest of your code free of version checks and makes the dependency explicit in one place.

Once the stub is in the tools list, everything else is the machinery you already know. CLD's requests arrive as tool use blocks, your router dispatches them to your editor implementation, results go back as tool result blocks, and the loop continues until CLD answers in text. The built-in nature of the tool changes where the schema comes from, not how the conversation flows.

## Watching it work

The lesson demonstrates the tool against a small Python file, `main.py`, initially containing little more than a stub function definition. A modest first request — open the file and summarise what is in it — already exercises the full cycle. CLD issues a view operation for the path, your implementation returns the file's contents as a tool result, and CLD replies with a summary grounded in what it actually read rather than in guesses about what the file might contain. That grounding is the point: the summary is trustworthy in a way that asking CLD to imagine a file's contents never could be.

A more ambitious request shows the editing operations. Ask CLD to open the same file, write a function that calculates pi to the fifth digit, and then create a test file that verifies the implementation. CLD views the existing file first, so its edit respects what is already there. It then replaces the stub contents with a real implementation. Finally it creates the new test file from scratch. Three different operations, sequenced by CLD's own planning, each executed by your implementation and confirmed through tool results, ending with a textual summary of what was done.

## Why build this into your own application

A fair question is why you would integrate this tool when modern code editors already ship with Al assistants. The answer is that the editor assistant serves a human sitting in that editor, whereas the text editor tool serves your program. If you are building an application that must modify files programmatically — generating configuration, applying automated fixes, scaffolding projects, updating documents in response to events — there is no human in an editor to delegate to. Your application needs the capability itself, under its own control, with its own constraints on paths and permissions.

The same applies in environments where a full editor is unavailable or inappropriate: servers, containers, continuous-integration jobs, embedded workflows. In those settings, embedding the editor tool lets you reproduce much of the Al-assisted editing experience inside your own system, deciding exactly which files CLD may see and change and how its work is reviewed. That control is the real product. The tool is less a convenience than a building block for agents that act on code and documents, and it foreshadows the more autonomous patterns later in the course.

## Key takeaways

- The text editor tool is built in: CLD already knows its schema and operations — view files or directories, view line ranges, replace text, create files, and insert text at a line.
- Only the schema is provided for you. You must implement the operations against your own filesystem and return results through the normal tool loop.
- Because execution is yours, you control the exposed directories, permissions, and safety checks; validate model-supplied paths before touching files.
- Requests include a small schema stub whose `type` and `name` must match the model generation — for example `text_editor_20250124` with `str_replace_editor` for CLD 3 models, and `text_editor_20250728` with `str_replace_based_edit_tool` for newer models.
- Check Anthropic's platform documentation for current version strings when changing models, rather than relying on a memorised table.
- In use, CLD sequences operations itself: view a file, replace its contents with an implementation, create a test file, then summarise.
- The tool's value is programmatic file editing inside your own applications and environments, with fine-grained control over how CLD interacts with your files.

---

[← Previous: Fine-grained tool calling](../29-fine-grained-tool-calling/README.md) · [Back to module index](../../README.md) · [Next: The web search tool](../31-the-web-search-tool/README.md)
