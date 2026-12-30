# Lesson 32: The text editor tool

**Source:** [The text editor tool — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/the-text-editor-tool)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain how the built-in text editor tool differs from custom tools.
- Select the correct tool version and name for your model generation.
- Implement handlers for the view, create, str_replace, and insert commands.
- Apply the safety discipline file-editing tools demand.

## A tool CLD already knows

Every tool so far required two artifacts from you: a schema describing it and a function implementing it. The text editor tool splits that pair. The schema is built into CLD — it already knows how to request file operations — and you provide only the implementation: code on your server that actually reads and writes files when CLD asks.

What it gives CLD is the working surface of a software engineer:

- **View** a file's contents, or a directory listing.
- **View a line range** of a large file instead of the whole thing.
- **Replace** an exact string in a file with new text.
- **Create** a new file with given contents.
- **Insert** text at a specific line number.

With those primitives plus the conversation loop, CLD can read a codebase, explain it, fix bugs, add features, create test files, and refactor across files — the foundation of coding-assistant products. This lesson is the bridge from the tool-use mechanics you have built to the agentic applications later in the course.

## Versions and names

The tool is versioned, and the version must match your model generation:

```python
# CLD 4 and later models
text_editor_version = "text_editor_20250728"

# Earlier CLD models
# text_editor_version = "text_editor_20250124"
```

The version determines details you must handle correctly. With the newer version, requests arrive under the tool name `str_replace_based_edit_tool` and four commands exist: `view`, `str_replace`, `create`, `insert`. With the older `text_editor_20250124`, the tool name is `str_replace_editor` and there is an additional `undo_edit` command. Mismatching version, name, and handler is a classic setup bug: CLD requests a tool your dispatcher does not recognize, and the loop fills with unknown-tool errors. Pin the version alongside your model ID and treat them as a pair.

You also extend your `chat` helper to accept the text editor configuration and include it in the request's tool configuration, so CLD knows the capability is available. The exact envelope follows the Bedrock tool configuration pattern from earlier lessons; the conceptual point is that declaring the built-in tool replaces writing a schema.

## Handling the commands

Requests arrive as ordinary `toolUse` parts whose `input` contains a `command` field plus command-specific arguments. Your dispatcher branches on the tool name, then on the command:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "str_replace_based_edit_tool":
        command = tool_input.get("command", "")

        if command == "view":
            return text_editor_tool.view(
                tool_input.get("path", ""),
                tool_input.get("view_range"),
            )
        elif command == "str_replace":
            return text_editor_tool.str_replace(
                tool_input.get("path", ""),
                tool_input.get("old_str", ""),
                tool_input.get("new_str", ""),
            )
        elif command == "create":
            return text_editor_tool.create(
                tool_input.get("path", ""),
                tool_input.get("file_text", ""),
            )
        elif command == "insert":
            return text_editor_tool.insert(
                tool_input.get("path", ""),
                tool_input.get("insert_line", 0),
                tool_input.get("new_str", ""),
            )
        raise ValueError(f"Unknown text editor command: {command!r}")

    # ... other tools as before ...
    raise Exception(f"Unknown tool name: {tool_name}")
```

The `text_editor_tool` object is yours to implement. A compact, safe version:

```python
from pathlib import Path

class TextEditorTool:
    def __init__(self, root="."):
        self.root = Path(root).resolve()

    def _resolve(self, path):
        resolved = (self.root / path).resolve()
        if self.root not in resolved.parents and resolved != self.root:
            raise ValueError(f"Path escapes the workspace: {path}")
        return resolved

    def view(self, path, view_range=None):
        target = self._resolve(path)
        if target.is_dir():
            return "\n".join(sorted(p.name for p in target.iterdir()))
        lines = target.read_text().splitlines()
        if view_range:
            start, end = view_range
            lines = lines[start - 1:end]
        return "\n".join(f"{i}: {line}" for i, line in enumerate(lines, start=1))

    def str_replace(self, path, old_str, new_str):
        target = self._resolve(path)
        text = target.read_text()
        if text.count(old_str) != 1:
            raise ValueError(
                f"old_str must occur exactly once; found {text.count(old_str)}"
            )
        target.write_text(text.replace(old_str, new_str))
        return f"Edited {path}"

    def create(self, path, file_text):
        target = self._resolve(path)
        if target.exists():
            raise ValueError(f"File already exists: {path}")
        target.parent.mkdir(parents=True, exist_ok=True)
        target.write_text(file_text)
        return f"Created {path}"

    def insert(self, path, insert_line, new_str):
        target = self._resolve(path)
        lines = target.read_text().splitlines()
        lines.insert(insert_line, new_str)
        target.write_text("\n".join(lines) + "\n")
        return f"Inserted at line {insert_line} in {path}"

text_editor_tool = TextEditorTool(root="./workspace")
```

Several design choices here are load-bearing. Paths are resolved and confined to a workspace root, so `../../etc/passwd` cannot escape — CLD chooses paths, and your implementation decides what is reachable. `str_replace` demands the old string occur exactly once; zero occurrences means CLD is editing from a stale view, and multiple occurrences means the edit is ambiguous, and both should error back so CLD re-views and retries rather than guessing. `create` refuses to overwrite. Each returns a short confirmation string that becomes the tool result.

## A worked interaction

Ask: "Write a one-sentence description of the code in ./main.py." CLD requests `{"command": "view", "path": "./main.py"}`. Your handler reads the file — say it contains a small `hello` function printing a greeting — and returns the contents as the tool result. CLD then answers with the description. One loop iteration, exactly the machinery from Lessons 24–27; only the tool is new.

Scale the request up: "Write a function to calculate pi to the fifth digit in main.py, then create a test.py file to test it." Now CLD chains: view the file, insert or replace to add the function, create the test file, possibly view again to verify. The loop you built carries the whole sequence, and CLD plans the order. That is the coding-assistant pattern in miniature.

## Safety discipline

File editing is the first tool in this section with real destructive potential, so treat it accordingly:

- **Confine the root.** Resolve every path and reject escapes, as above. Never hand CLD your home directory or filesystem root.
- **Prefer exact-match edits.** The unique-`old_str` rule prevents ambiguous or stale edits.
- **Version control underneath.** Run in a git working tree so every CLD edit is diffable and revertible. The undo story should be git, not hope.
- **Review before trusting.** For consequential codebases, surface diffs for human approval, or run tests automatically after edits and feed failures back through the loop.
- **Mind secrets.** A viewable workspace is a readable workspace; keep credentials out of it entirely.

## Key takeaways

- The text editor tool is built into CLD; you supply only the implementation.
- Match tool version to model generation; names and commands differ by version.
- Handle view, str_replace, create, and insert; error specifically so CLD can retry.
- Confine paths to a workspace, require unique exact-match replacements, refuse overwrites.
- Combined with the conversation loop, this is the coding-assistant foundation.

---

[← Previous: Flexible tool extraction](../31-flexible-tool-extraction/README.md) · [Module index](../../README.md) · [Next: Introducing RAG →](../33-introducing-retrieval-augmented-generation/README.md)
