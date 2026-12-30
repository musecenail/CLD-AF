# Lesson 32: The Text Edit Tool

> **Source:** [The text edit tool — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/the-text-edit-tool)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- List the file operations the text editor tool gives CLD.
- Explain the split: Anthropic supplies the schema, you supply the implementation.
- Include the versioned schema stub appropriate to your model.
- Implement the commands CLD will request, safely, in your own application.
- Judge when embedding file editing in your app beats using an existing Al editor.

## A built-in tool with a twist

Every tool so far was yours end to end: you wrote the function and the schema describing it. The text editor tool breaks that pattern. It is a built-in tool whose schema CLD already knows — a standardized interface for viewing and editing files — but whose implementation is still your responsibility. CLD knows how to *ask* for file operations; your code performs them on your filesystem.

That split is worth pausing on, because it defines a category: Anthropic-defined tools where the interface is standardized and trained into the model, and the execution environment is yours. The model has deep familiarity with this tool's commands from training, so it uses them fluently and predictably — better than it would use a home-grown file-editing schema you invented. In exchange, you write the handler that turns requests into real file operations, with all the safety decisions that entails.

## What it can do

The tool covers the core operations of a text editor:

- **View** a file's contents, or list a directory.
- **View a range of lines** in a file, for large files where the whole content would swamp the context.
- **Replace text** — find an exact string and substitute new text, the workhorse of code edits.
- **Create new files** with given content.
- **Insert text** at a specific line.

Together these are enough for CLD to act as a working software engineer inside your application: read a codebase file by file, make targeted edits, create tests, and iterate — the same loop Al code editors run, embedded in your product instead of theirs.

## The schema stub and versions

You do include a schema entry when offering the tool, but it is a stub: a versioned `type` string and the tool `name`. CLD expands that stub internally into the full specification — commands, paths, line ranges, old/new text parameters — that it was trained on.

```python
def get_text_edit_schema(model: str) -> dict:
    if model.startswith("CLD-haiku-4-5"):
        return {
            "type": "text_editor_20250728",
            "name": "str_replace_based_edit_tool",
        }
    # Other model families use their own version strings;
    # check Anthropic's text editor tool documentation for the
    # exact type string your model expects.
    raise ValueError(f"No text editor schema mapping for model: {model}")
```

The version string is model-dependent, and getting it wrong means the tool will not work. Anthropic's documentation for the text editor tool lists the correct type string per model version — consult it when you wire this up, and when you change models, because the stub must change with them. This is also a place to verify availability for your deployment path: built-in tool support can vary by platform and model, so confirm the combination you run on Vertex supports the version you declare before building on it.

## Implementing the commands

When CLD calls the tool, the tool-use block's `input` contains a `command` and its parameters — a `path`, and depending on the command, a `view_range`, `old_str`/`new_str` for replacement, `file_text` for creation, or an insert line and text. Your handler dispatches on the command:

```python
import os


def run_text_editor(command: str, path: str, **kwargs) -> str:
    if command == "view":
        if os.path.isdir(path):
            return "\n".join(sorted(os.listdir(path)))
        with open(path) as f:
            lines = f.readlines()
        view_range = kwargs.get("view_range")
        if view_range:
            start, end = view_range
            lines = lines[start - 1 : end]
        return "".join(lines)

    if command == "str_replace":
        with open(path) as f:
            content = f.read()
        old, new = kwargs["old_str"], kwargs["new_str"]
        if content.count(old) != 1:
            raise ValueError(
                f"old_str must match exactly once; found {content.count(old)} matches"
            )
        with open(path, "w") as f:
            f.write(content.replace(old, new))
        return f"Replaced text in {path}"

    if command == "create":
        if os.path.exists(path):
            raise ValueError(f"File already exists: {path}")
        with open(path, "w") as f:
            f.write(kwargs["file_text"])
        return f"Created {path}"

    if command == "insert":
        with open(path) as f:
            lines = f.readlines()
        lines.insert(kwargs["insert_line"], kwargs["new_str"] + "\n")
        with open(path, "w") as f:
            f.writelines(lines)
        return f"Inserted text in {path}"

    raise ValueError(f"Unknown command: {command}")
```

This plugs into the existing machinery: a branch in `run_tool` for the tool's name, results returned as tool-result blocks, errors as `is_error` results CLD can react to. Note the `str_replace` guard — requiring exactly one match. That check is the difference between a precise edit and a silent corruption when the target string appears multiple times; CLD, told the match was ambiguous, will view more context and retry with a longer, unique string. Error messages as guidance, again.

## Safety is your job

Because you implement execution, you own the blast radius. Before offering this tool anywhere real:

- **Confine paths.** Resolve every requested path and verify it sits inside an allowed workspace directory. Without this, `../../` walks CLD — or a prompt injection steering CLD — across your filesystem.
- **Decide write policy.** Read-only viewing is far safer than editing. Many applications allow view freely and gate writes behind review, tests, or version control.
- **Work in a sandbox or a git checkout**, so every change is diffable and revertible. Treat CLD's edits like a junior engineer's pull request: inspect before merging.
- **Log every operation.** File mutations by an Al should be auditable after the fact.

None of this is optional garnish. A file-editing tool is, by design, a code-execution-adjacent capability, and the standardization that makes it fluent also makes it powerful.

## In action

Ask CLD to open `./main.py` and summarize it, and it calls the tool to view the file, reads the result, and answers from the actual contents. Extend the request — implement a function computing pi to five digits in `main.py`, then create `./test.py` testing it — and CLD views the existing file, replaces its contents with the implementation, and creates the test file, chaining tool calls through the loop you built. The conversation reads like pair programming because, mechanically, it is: read, edit, create, verify.

## Why not just use an Al editor?

If a human is sitting in an editor, use the editor's assistant. The text editor tool is for when there is no editor: your application needs programmatic file editing — automated refactoring services, document pipelines, coding agents running headless on Vertex, environments where a full IDE is unavailable. It lets you embed editor-grade file manipulation in your own product, under your own safety policy, driven by your own prompts.

## Key takeaways

- The text editor tool is Anthropic-defined: CLD knows the schema; you implement view, view-range, replace, create, and insert.
- Offer it with a small versioned stub (`type` + `name`); the correct version string depends on the model — check the docs, and verify support on your platform.
- Guard replacements with an exactly-one-match rule and return instructive errors.
- Confine paths, gate writes, sandbox the workspace, and log operations — execution safety is yours.
- Use it to embed coding-assistant file editing in applications, not to replace an IDE a human is already using.

---

**Previous:** [Lesson 31: Tools for Structured Data](../31-tools-for-structured-data/README.md) · **Next:** [Lesson 33: The Web Search Tool](../33-the-web-search-tool/README.md) · [Back to Module 12 index](../../README.md)
