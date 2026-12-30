# 2.5 Select and apply built-in tools effectively

> **Source:** Task statement 2.5 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material, not Anthropic's text.

## Objectives

By the end of this lesson you should be able to:

- Choose correctly among Grep, Glob, Read, Write, and Edit for a given file task.
- Use Edit's unique-anchor matching reliably, and know the fallback when an anchor is not unique.
- Explore an unfamiliar codebase incrementally instead of loading it wholesale into context.
- Trace a function or feature through wrapper modules and re-exports.
- Avoid the classic built-in tool misuses that waste context and produce fragile changes.

## The core five, and what each is for

CLD Code ships with built-in tools for working in a codebase. Five of them handle nearly all file work, and most inefficiency comes from using one where another belongs:

| Tool | Job | Classic confusion |
| --- | --- | --- |
| `Grep` | Search file **contents** for patterns: function names, error messages, imports, string literals | Using it to find files by name |
| `Glob` | Match file **paths** by pattern, such as `**/*.test.tsx` or `src/**/index.ts` | Using it to search inside files |
| `Read` | Load a file's contents, whole or a selected range | Reading entire large files when a range would do |
| `Write` | Create a file, or replace one wholesale | Rewriting a whole file for a one-line change |
| `Edit` | Targeted change by replacing a uniquely matched piece of text | Failing when the anchor text appears more than once |

The Grep/Glob distinction is the one to burn in first, because it is purely about *where the pattern lives*. If the thing you are looking for is text inside files — where is `processPayment` defined, which files import this module, where does this error message come from — that is Grep. If the thing you are looking for is a set of files identified by their names or locations — all test files, every migration, the config files under `src/` — that is Glob. Asking Grep to find files by name or Glob to find code by content produces empty or noisy results and burns turns; asking the right one usually answers in a single call.

Read and Write are whole-file operations, and their cost scales with file size. Read supports reading a range of lines, which matters for large files: locate the relevant region with Grep first, then Read just that region with some surrounding context. Write is for new files and for genuine rewrites; using it to change one line means regenerating the entire file, which costs output tokens and risks silently altering lines that were never meant to change.

## Edit and the unique anchor

Edit works by exact text matching: you supply the existing text to replace and the new text, and the tool swaps one for the other. The catch is that the existing text — the anchor — must match **exactly once** in the file. If it matches zero times, the file has changed since you read it, or your memory of it is wrong. If it matches several times, the tool refuses rather than guess which occurrence you meant. Both refusals are protective; an edit applied to the wrong occurrence is a bug that looks like success.

The craft is choosing anchors that are unique by construction. A single line like `return null;` is rarely unique. The same line with two or three surrounding lines — the function signature above it, a distinctive comment, the closing brace structure — almost always is. When an Edit fails on non-uniqueness, widen the anchor before doing anything else; that fixes the large majority of cases.

When widening is not enough — heavily repetitive generated code, or a change so extensive that anchoring is impractical — the reliable fallback is **Read followed by Write**: load the full file, make the change in full knowledge of its contents, and write it back. It costs more, but it is deterministic. What you should not do is reach for shell text manipulation (`sed`, `awk`, heredocs) to force the change through: those bypass the safety checks, produce diffs nobody reviewed, and are a common source of corrupted files. The same applies to using Bash to read files with `cat` or search with shell `grep` when dedicated tools exist — the built-ins return structured, bounded output designed for the model's context, and they respect the permission model you configured.

## Incremental exploration: search, narrow, read, follow

The deeper skill in this lesson is not any single tool but the order you use them in. The anti-pattern is reading a whole codebase up front — or even a whole directory of files — on the theory that more context means better answers. It does not. It drowns the context window in irrelevant code, crowds out the details that matter, and makes every subsequent step slower and less focused.

Effective exploration is incremental, in four moves:

1. **Search for entry points.** Grep for the function name, route, error message, or symbol the task mentions. Glob for the file patterns that likely contain the relevant layer.
2. **Narrow.** From the hits, identify the few files that actually define or orchestrate the behavior, as opposed to tests, call sites, and mentions in comments.
3. **Read.** Load those files, or the relevant ranges, and understand the local flow.
4. **Follow.** Trace imports and calls outward from what you read, one hop at a time, searching again when the trail crosses into a new module.

Each move is cheap and each result tells you where to look next. You end up holding exactly the slice of the codebase the task touches, with context to spare for the actual work.

A worked example: you are asked why password resets sometimes fail. Grep for `resetPassword` finds a definition in `src/auth/reset.ts`, a route registration, and several test files. Read the definition; it calls `sendResetEmail` from a mailer module. Grep that name, read its implementation, and you find it swallows errors from the mail provider. Three searches and two reads have taken you from symptom to cause, and you never loaded the other two hundred files in the repository.

## Tracing through wrappers and re-exports

Real codebases interpose layers: barrel files that re-export symbols, wrapper modules that adapt an internal API, facades that rename things. Grepping for a function name finds the wrapper, and the trail seems to end at a re-export line. The reliable technique is to **identify all the exported names first, then search for each name across the codebase**. A wrapper module's export list tells you the vocabulary the rest of the system uses; searching each exported name reveals both the true definition and every consumer, so you can distinguish the implementation from its many call sites and follow renames as they happen.

The same approach handles the reverse question — "what breaks if I change this?" Grep for the symbol, sort hits into definition, re-exports, and call sites, and you have an impact map before you touch anything. Searching first and editing second is what separates a confident change from a hopeful one.

## Context economy and parallelism

Two habits keep built-in tool use efficient. First, **bound your output**: Grep can return matching lines, file names only, or counts, and for a first pass file names or counts often tell you enough to narrow before pulling full content. Read ranges instead of whole files when Grep has already told you where the action is. Every token of tool output competes with reasoning room, so spend it on signal.

Second, **parallelize independent searches**. If you need to find where three unrelated symbols are defined, those Grep calls do not depend on each other and can go out together, collapsing three round trips into one. Sequential calls are for when each result determines the next question — the search-narrow-read-follow chain — not for independent lookups issued one at a time out of habit.

## Failure modes to watch for

- **Contents/paths mix-up:** Globbing for a function name or Grepping for a filename pattern. Decide where the pattern lives first.
- **Reading everything:** loading whole directories "for context" and then reasoning poorly over the flood. Explore incrementally.
- **Non-unique Edit anchors:** retrying the same failing edit instead of widening the anchor or falling back to Read plus Write.
- **Shell workarounds:** `cat`, `sed`, and heredocs substituting for Read, Edit, and Write, bypassing structure and permissions.
- **Editing before mapping:** changing a symbol without Grepping for its call sites, then discovering the impact from failing tests.
- **Serial independent searches:** issuing unrelated lookups one by one instead of in parallel.

None of these are exotic. They are the everyday ways built-in tools get misapplied, and each has a simple correction once you see the pattern.

## Key takeaways

- Grep searches file contents; Glob matches file paths. Deciding where your pattern lives chooses the tool.
- Read ranges for large files, Write for new files and true rewrites, and Edit for targeted changes with anchors made unique by including surrounding lines.
- When an Edit anchor cannot be made unique, fall back to Read followed by Write — never to shell text manipulation.
- Explore incrementally: search for entry points, narrow to the defining files, read, then follow imports one hop at a time. Do not load a codebase wholesale.
- To trace through wrappers, list the exported names first and search for each across the codebase to separate definitions from call sites.
- Bound tool output to what you need and run independent searches in parallel.

---

**Previous:** [2.4 Integrate MCP servers into CLD Code and agent workflows](../04-2-4-mcp-integration/README.md) · **Next module:** [Domain 3 — CLD Code Configuration & Workflows](../../../08-domain-CLD-code-configuration/README.md) · [Module overview](../../README.md)
