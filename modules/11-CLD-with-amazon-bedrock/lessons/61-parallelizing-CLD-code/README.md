# Lesson 61: Parallelizing CLD Code

**Source:** [Parallelizing CLD Code — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/parallelizing-CLD-code)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example prompts. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Why running several CLD Code instances at once is a major productivity multiplier
- The file-conflict problem that makes naive parallelism dangerous
- Git worktrees as isolated workspaces, one branch and directory per instance
- Automating worktree creation and merging with custom slash commands
- The parallel workflow in practice and how it scales

## A team of virtual engineers

A single CLD Code session works sequentially: one task at a time, while you wait. But CLD Code instances are lightweight, so nothing stops you from running several at once, each assigned a different task — one adding logging, one adding support for a new file format, one investigating a failing test. Done well, this is among the largest productivity gains available in agentic coding: development capacity multiplied by the number of instances you can supervise.

The catch is obvious the moment you picture it. Instances sharing one working directory will edit the same files concurrently, each unaware of the others. The results are conflicting writes, half-merged code, and changes that silently overwrite each other. Parallelism needs isolation first.

## Git worktrees: isolation with a merge path

The solution is to give each instance its own copy of the project, and Git already has the mechanism: **worktrees**. A worktree is an additional working directory attached to the same repository, checked out on its own branch. One folder holds `feature_a`, another holds `feature_b`, each a complete copy of the codebase; the repository history is shared, but the files on disk are independent.

Run one CLD Code instance per worktree and the conflict problem disappears: each agent edits its own tree, commits to its own branch, and never sees the others' in-progress state. When a feature is done, merging is ordinary Git — merge the branch back into main, resolve any conflicts the way you would with a human teammate's branch. If your project is already in Git, worktrees are available immediately with no extra tooling.

Two practical details make worktrees pleasant rather than fiddly. First, dependencies that Git does not track — a Python `.venv`, `node_modules` — do not come along automatically; symlink them from the main checkout so each worktree runs without a fresh install. Second, keep worktrees in a predictable location, such as a `.trees/` folder inside or beside the project, so creating, finding, and cleaning them up is mechanical.

## Automating setup with a prompt, then a command

Worktree bookkeeping is exactly the kind of chore to delegate. A single prompt can instruct CLD Code to create a worktree in a named folder, stop if it already exists, symlink the untracked dependencies, and open a new editor window there. But pasting a long prompt for every feature is its own friction, so the lesson turns it into a **custom slash command**: drop a markdown file into `.CLD/commands/` and it becomes an invocable command whose body is the prompt template. The template can reference `$ARGUMENTS`, replaced by whatever you type after the command name:

```text
/project:create_worktree feature_a
/project:create_worktree develop
```

A `create_worktree.md` command file might contain instructions along these lines (written here in original wording):

```markdown
Create a git worktree for the branch named $ARGUMENTS inside the .trees
folder. If that worktree already exists, stop and tell me. Symlink the
.venv directory from the main checkout into the new worktree so Python
dependencies resolve. Then open the worktree in a new VS Code window
using the `code` command.
```

The pattern generalizes: any multi-step ritual you perform repeatedly — scaffolding, releasing, reviewing — can become a parameterized command stored with the project and shared with the team.

## Parallel development in action

With setup automated, the workflow is: create a worktree per task, launch an instance in each, and brief them independently. The lesson's example runs four at once — updating document tests, adding logging, adding a note-taking tool, adding a math tool — each in its own editor window and branch. Your job shifts from writing code to decomposition and review: choosing tasks that are genuinely independent, writing briefs with enough context, and checking results as they land. Tasks that touch the same files are poor candidates; tasks in separate modules are ideal.

## Automating the merge

Merging gets the same treatment — a second custom command, `merge_worktree`, parameterized by branch name. Its instructions tell CLD to enter the worktree directory, examine the latest commit to understand what changed, return to the root, merge the branch, and handle conflicts. Conflict resolution is where the agent earns its keep: because it can read both sides and understand the intent of each change, it can resolve most conflicts sensibly rather than mechanically. You still review the merged result — automation proposes, you dispose — but the tedious parts (finding conflicted files, reconstructing what each side meant) are handled.

## How far it scales

The approach scales to as many instances as you can meaningfully supervise. The bottleneck moves from typing speed to task decomposition and review bandwidth, which is a much better bottleneck to have. Start with two or three parallel tasks in well-separated areas, build the create/merge command pair, and expand as your review process proves it can keep up.

## Key takeaways

- Parallel CLD Code instances multiply capacity, but shared files cause conflicts; isolation is mandatory.
- Git worktrees give each instance its own directory and branch, with ordinary merging at the end.
- Symlink untracked dependencies (`.venv`, `node_modules`) into each worktree.
- Custom slash commands in `.CLD/commands/` with `$ARGUMENTS` automate worktree creation and merging.
- Your role becomes decomposition and review; pick independent tasks and verify merged results.

---

**Previous:** [Lesson 60: Enhancements with MCP servers](../60-enhancements-with-mcp-servers/README.md) · **Next:** [Lesson 62: Automated debugging](../62-automated-debugging/README.md) · [Back to module overview](../../README.md)
