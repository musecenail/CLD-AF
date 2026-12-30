# Lesson 32: The text editor tool

**Source:** [The text editor tool — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/the-text-editor-tool)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain how the built-in text editor tool differs from custom tools.
- Select the correct tool version and name for your model generation.
- Implement handlers for the view, create, str_replace, and insert commands.
- Apply the safety discipline file-editing tools demand.

The Text Editor Tool is CLD's built-in capability that gives it file system access and text editing abilities. Unlike the other tools you have built, where you write both the schema and the implementation, CLD already knows how to request text editor operations — you just need to handle those requests.

## What the Text Editor Tool Does

This tool gives CLD the ability to work with files and directories the way a software engineer would:

- View file or directory contents.
- View specific ranges of lines in a file, instead of the whole thing.
- Replace text in files.
- Create new files.
- Insert text at specific line numbers.

With those primitives plus your loop, CLD can read a codebase, explain it, fix bugs, add features, create tests, and refactor. This bridges your tool-use mechanics to later agentic applications and coding-assistant products.

## How It Works

The Text Editor Tool differs from your custom tools because only the JSON schema is built into CLD. You still provide the actual implementation.

For your reminder tools, you wrote both sides: the schema and the function. Here CLD already has the schema; you write the functions handling its view, edit, and create requests, and your server reads and writes the files.

## Setting Up the Tool

To use the tool, you provide the tool version that matches your model:

```python
# For CLD 4 and later models
text_editor = "text_editor_20250728"

# For earlier CLD models
text_editor = "text_editor_20250124"
```

The version determines details you must handle correctly, so pin it alongside your model ID and treat the two as a pair. The rest of this lesson uses the CLD 4 and later version, `text_editor_20250728`: requests arrive under the tool name `str_replace_based_edit_tool`, and four commands exist — `view`, `str_replace`, `create`, and `insert`. With the earlier `text_editor_20250124`, the tool name is `str_replace_editor` instead, and an additional `undo_edit` command also exists. Mismatching version, name, and handler is a classic setup bug: CLD requests a tool your dispatcher does not recognize, and your loop fills with unknown-tool errors.

You also modify your `chat` function to accept the text editor parameter and include it in the model configuration, following the Bedrock tool configuration pattern from earlier lessons, so CLD knows the capability is available. Declaring the built-in tool replaces writing a schema; that is the conceptual point.

## Tool Commands

When CLD wants to use the text editor, it sends back tool-use requests carrying specific commands. The requests arrive as ordinary `toolUse` parts whose `input` contains a `command` field plus command-specific arguments. Your implementation needs to handle all four commands — `view`, `str_replace`, `create`, and `insert` — so your dispatcher branches on the tool name, then on the command:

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

The `text_editor_tool` object is yours to implement. Here is a compact, safe version:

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

Several design choices here are load-bearing. You resolve every path and confine it to a workspace root, so `../../etc/passwd` cannot escape: CLD chooses the paths, and your implementation decides what is reachable. Your `str_replace` demands that the old string occur exactly once — zero occurrences means CLD is editing from a stale view, and multiple occurrences means the edit is ambiguous, and both should error back so CLD re-views and retries rather than guessing. Your `create` refuses to overwrite an existing file. And each command returns a short confirmation string, which becomes the tool result CLD sees.

## Example: File Analysis

Here is how the tool works in practice. Ask CLD to "Write a one sentence description of the code in the ./main.py file," and this happens: CLD sends a tool-use request with `{"command": "view", "path": "./main.py"}`. Your server uses your TextEditorTool class to read the file — say it holds a small `hello` function printing a greeting — and returns the contents as the tool result. CLD then provides its analysis of the code it read. One loop iteration, exactly the machinery you already built; only the tool is new.

## Practical Applications

The Text Editor Tool essentially turns CLD into a code assistant that can:

- Read existing code and provide analysis.
- Create new files and functions.
- Modify existing code.
- Set up test files.
- Refactor code across multiple files.

Scale your request up: ask CLD to "write a function to calculate pi to the 5th digit in main.py, then create a test.py file to test it." CLD reads the existing file, adds the new function with insert or replace, creates the test file, and may view again to verify — chaining the commands through your loop while it plans the order. That is the coding-assistant pattern in miniature, and it is how you build Al-powered development tools similar to modern code editors with integrated Al features, where you request code changes and have them implemented directly in your file system.

### Safety discipline

File editing is the first tool in this section with real destructive potential, so treat it accordingly:

- **Confine the root.** Resolve every path and reject escapes, as above. Never hand CLD your home directory or your filesystem root.
- **Prefer exact-match edits.** The unique-`old_str` rule prevents ambiguous or stale edits.
- **Version control underneath.** Run in a git working tree so every CLD edit is diffable and revertible. Your undo story should be git, not hope.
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
