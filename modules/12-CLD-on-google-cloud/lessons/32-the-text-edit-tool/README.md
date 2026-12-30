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

**Important note:** you can find the tool version strings for all model versions in Anthropic's text editor tool documentation at platform.CLD.com. Check there before you wire this up.

CLD ships with one built-in tool you do not have to design from scratch: the text editor tool. It lets CLD work with files and directories the way you would in an ordinary editor.

## What the Text Editor Tool Can Do

You get the core operations of a text editor:

- **View** a file's contents, or list a directory.
- **View a range of lines** in a file, so a large file does not swamp the context.
- **Replace text** — find an exact string and substitute new text. This is your workhorse for code edits.
- **Create new files** with content CLD supplies.
- **Insert text** at a specific line.

Together, these let CLD act as a working software engineer inside your application. It can read a codebase file by file, make targeted edits, create tests, and iterate — the same loop Al code editors run, except embedded in your product instead of theirs.

## Understanding the Implementation Requirements

Here is the part that trips people up. The schema is built into CLD, but the implementation is still yours. CLD knows how to *ask* for file operations; you write the code that actually performs them on your filesystem.

Compare that with your custom tools, where you wrote both halves: the JSON schema and the function. Here Anthropic defines the interface and trains CLD on it, so CLD uses these commands fluently and predictably — better than it would use a home-grown file-editing schema you invented. In exchange, you own the handler, and every safety decision that comes with it.

That split defines a category worth naming: Anthropic-defined tools, where the interface is standardized and the execution environment is yours. You will meet the third category, server tools, in the next lesson.

### Implementing the commands

When CLD calls the tool, the tool-use block's `input` carries a `command` and its parameters: a `path`, plus a `view_range`, `old_str`/`new_str` for replacement, `file_text` for creation, or an insert line and text, depending on the command. Your handler dispatches on the command:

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

Plug this into the machinery you already have: a branch in `run_tool` for the tool's name, results returned as tool-result blocks, errors as `is_error` results CLD can react to.

Note the guard on `str_replace`: the target must match exactly once. That check is the difference between a precise edit and silent corruption when the string appears several times. Tell CLD the match was ambiguous and it will view more context, then retry with a longer, unique string. Your error messages are guidance, as ever.

### Safety is your job

Because you implement execution, you own the blast radius. Before you offer this tool anywhere real:

- **Confine paths.** Resolve every requested path and verify it sits inside an allowed workspace directory. Without this, `../../` walks CLD — or a prompt injection steering CLD — across your filesystem.
- **Decide your write policy.** Viewing is far safer than editing. Many applications allow view freely and gate writes behind review, tests, or version control.
- **Work in a sandbox or a git checkout**, so every change is diffable and revertible. Treat CLD's edits like a junior engineer's pull request: inspect before you merge.
- **Log every operation**, so file mutations by an Al stay auditable after the fact.

None of this is optional garnish. A file-editing tool is, by design, adjacent to code execution, and the standardization that makes it fluent also makes it powerful.

## Schema Versions

You do include a schema entry when you offer the tool, but it is only a stub: a versioned `type` string and the tool `name`. The exact stub depends on which model you are running:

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

CLD expands that stub internally into the full specification it was trained on — commands, paths, line ranges, old and new text. Get the version string wrong and the tool will not work, so consult the documentation when you wire this up and again when you change models. The stub has to change with them.

Also verify availability for your deployment path. Built-in tool support can vary by platform and model, so confirm the combination you run on Vertex supports the version you declare before you build on it.

## Practical Example

Ask CLD to open `./main.py` and summarize what is in it. CLD will:

1. Call the tool to view the file.
2. Read the contents from your result.
3. Answer from what the file actually says.

Then push further. Ask CLD to write a function in `main.py` that computes pi to the fifth digit, and to create a `./test.py` that tests it. CLD will:

1. View the existing `main.py`.
2. Replace its contents with the new implementation.
3. Create `test.py` with the tests.

The conversation reads like pair programming because, mechanically, it is: read, edit, create, verify, all chained through the loop you built.

## Why Use the Text Editor Tool?

You might wonder why this exists when modern editors already have Al assistants built in. If a human is sitting in an editor, use that editor's assistant.

Reach for the text editor tool when there is no editor. It earns its place when you are building an application that must edit files programmatically — an automated refactoring service, a document pipeline, a coding agent running headless on Vertex — or when you are working somewhere a full IDE is unavailable. You get editor-grade file manipulation inside your own product, under your own safety policy, driven by your own prompts.

## Key takeaways

- The text editor tool is Anthropic-defined: CLD knows the schema; you implement view, view-range, replace, create, and insert.
- Offer it with a small versioned stub (`type` + `name`); the correct version string depends on the model — check the docs, and verify support on your platform.
- Guard replacements with an exactly-one-match rule and return instructive errors.
- Confine paths, gate writes, sandbox the workspace, and log operations — execution safety is yours.
- Use it to embed coding-assistant file editing in applications, not to replace an IDE a human is already using.

---

**Previous:** [Lesson 31: Tools for Structured Data](../31-tools-for-structured-data/README.md) · **Next:** [Lesson 33: The Web Search Tool](../33-the-web-search-tool/README.md) · [Back to Module 12 index](../../README.md)
