# Lesson 61: Parallelizing CLD Code

**Source:** [Parallelizing CLD Code — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/parallelizing-CLD-code)

> Original study notes written to mirror the source lesson's structure and coverage, with independently written example prompts. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- Why running several CLD Code instances at once is a major productivity multiplier
- The file-conflict problem that makes naive parallelism dangerous
- Git worktrees as isolated workspaces, one branch and directory per instance
- Automating worktree creation and merging with custom slash commands
- The parallel workflow in practice and how it scales

Running multiple instances of CLD Code in parallel is one of the biggest productivity gains you can achieve. Since CLD is lightweight, you can easily spin up several copies, assign each a different task, and have them work simultaneously. This effectively gives you a team of virtual software engineers working on your project. A single session works sequentially — one task at a time, while you wait — but nothing stops you from running several at once: one adding logging, one adding support for a new file format, one investigating a failing test.

## The Challenge: File Conflicts

The main problem with parallel instances is that they might try to modify the same files at the same time. This can lead to conflicting or invalid code since each instance isn't aware of what the others are doing — conflicting writes, half-merged code, and changes that silently overwrite each other.

The solution is to give each CLD instance its own separate workspace. Each instance works with its own copy of your project, makes changes in isolation, and then merges those changes back into your main project. Parallelism needs isolation first.

## Git Worktrees

Git worktrees are perfect for this workflow. If your project is already managed by Git, you can use worktrees immediately. They're like an extension of Git's branching functionality that lets you create complete copies of your project in separate directories on your machine — an additional working directory attached to the same repository, checked out on its own branch. The repository history is shared, but the files on disk are independent.

Each worktree corresponds to a separate branch. You can have one folder for feature A and another for feature B, each containing a complete copy of your codebase. Then you run separate CLD Code instances in each worktree, working in total isolation: each agent edits its own tree, commits to its own branch, and never sees the others' in-progress state.

Once each CLD instance finishes its feature, you commit the work and merge it back into your main branch, just like merging any normal Git branch — resolving any conflicts the way you would with a human teammate's branch.

Two practical details make worktrees pleasant rather than fiddly. First, dependencies that Git doesn't track — a Python `.venv`, `node_modules` — don't come along automatically; symlink them from the main checkout so each worktree runs without a fresh install. Second, keep worktrees in a predictable location, such as a `.trees/` folder inside or beside the project, so creating, finding, and cleaning them up is mechanical.

## Automating Worktree Creation

This might sound complicated to manage, but you can delegate the entire workflow to CLD Code itself. You can write a prompt that asks CLD to:

1. Create a new git worktree in a specific folder — and stop if it already exists
2. Symlink dependencies that aren't tracked by Git, such as `.venv`
3. Launch a new VS Code instance in that directory

Worktree bookkeeping is exactly the kind of chore to delegate. But pasting a long prompt for every feature is its own friction, which is where custom commands come in.

## Custom Commands

Rather than copying and pasting long prompts every time, you can create custom slash commands in CLD Code. Add a `.md` file to `.CLD/commands` to create a custom command whose body is the prompt template.

The custom command can reference `$ARGUMENTS`, which gets replaced with whatever arguments you pass to your command. For example:

- `/project:create_worktree feature_a` creates a worktree named "feature_a"
- `/project:create_worktree develop` creates a worktree named "develop"

## Parallel Development in Action

Here's how the complete workflow looks in practice. You can create multiple worktrees for different features, each in its own editor window over the same project files.

Each CLD instance works on its assigned task:

- Update document tests
- Add logging
- Add note-taking tools
- Add a subtract tool

## Merging Changes

When the features are complete, you can automate the merge process too. Create another custom command that tells CLD to:

1. Change into the worktree directory
2. Examine the latest commit
3. Change back to the root directory
4. Merge the worktree branch
5. Handle any merge conflicts automatically

CLD can even resolve merge conflicts automatically based on its understanding of the changes made in each branch.

## Results

This approach scales to as many parallel instances as you can manage. Instead of working on features sequentially, you can have multiple CLD instances developing different parts of your project simultaneously. It's like having your own team of developers, each working in their own isolated environment before bringing their work together.

The productivity gains are substantial — you're essentially multiplying your development capacity by the number of parallel instances you run. The limit is your supervision: reviewing, merging, and keeping the tasks independent enough that the branches merge cleanly.

## Key takeaways

- Parallel CLD Code instances multiply your development capacity, but only with isolation.
- Git worktrees give each instance its own directory and branch over one shared repository; merge back like any branch.
- Symlink untracked dependencies (`.venv`, `node_modules`) into each worktree and keep worktrees in a predictable folder.
- Turn the setup and merge prompts into custom slash commands in `.CLD/commands`, parameterized with `$ARGUMENTS`.
- Scale to as many instances as you can supervise; review and merging are the bottleneck.

---

**Previous:** [Lesson 60: Enhancements with MCP servers](../60-enhancements-with-mcp-servers/README.md) · **Next:** [Lesson 62: Automated debugging](../62-automated-debugging/README.md) · [Back to module overview](../../README.md)
