# Lesson 59: CLD Code in action

**Source:** [CLD Code in action — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/CLD-code-in-action)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version. Note: the lesson page states that the files mentioned in its video are not available on the page.

## What this lesson covers

- CLD Code as a partner across the whole project lifecycle, not just a code generator
- The `/init` command and the `CLD.md` memory files at project, local, and user scope
- Two high-leverage workflows: planning-first and test-driven development
- Practical tips for delegating routine development work

CLD Code isn't just a tool for writing code — it's designed to be your coding partner throughout an entire project lifecycle. From initial setup to deployment and maintenance, CLD can help with every step of software development: discovering how a codebase works, designing a change, building it, deploying it, and supporting what shipped. The through-line of this lesson is that CLD works best as an effort multiplier — the more context and structure you provide, the more leverage you get — and the workflows below are really context-management strategies.

## The /init Command

When starting with a new project, the `/init` command is your first step. CLD Code will scan your codebase, noting project structure, dependencies, commands, and coding patterns. The findings get summarized in a `CLD.md` file that CLD automatically reads in future conversations, so the orientation work is done once and reused rather than re-explained every session.

You can have multiple CLD.md files for different scopes, and they compose:

- **Project** — checked into git, shared between engineers: architecture notes, conventions, commands everyone should use
- **Local** — not checked into git, your particular notes to CLD about this project, such as your environment quirks or current focus
- **User** — used across all projects: your general preferences for style, testing, and communication

When running `/init`, you can add special directions for areas you want CLD to focus on. To add a note later, ask CLD to put it in your CLD.md file. Treat the file as living documentation — coding standards, project-specific notes, architectural decisions, and hard-won gotchas recorded there influence every future interaction, which makes CLD measurably more effective the longer a project runs. The failure mode to avoid is letting it bloat with stale or generic content; a short, specific file beats a long, vague one.

## Common Workflows

CLD works best as an effort multiplier. The more context and structure you provide, the better results you'll get. Here are two effective approaches:

### Planning-First Workflow

This three-step approach works well for complex features — separate thinking from typing:

1. **Feed context into CLD** — find files relevant to your feature and ask CLD to read them. You're loading the working set: the patterns to imitate, the helpers that already exist, the interfaces to respect.
2. **Tell CLD to plan a solution** — describe what you want built, but specifically ask CLD not to write code yet. Reviewing a plan is cheap; reviewing a wrong implementation is not. Correct course here, while correction is a sentence rather than a refactor.
3. **Ask CLD to implement the solution** — once you have a solid plan, CLD can write code based on the context and planning it already completed, building on the reasoning already done instead of improvising.

For example, when building a document conversion tool, you might first ask CLD to examine existing tool examples and helper functions. Then ask it to plan out the implementation steps. Finally, request the actual code implementation.

### Test-Driven Development Workflow

This approach requires more upfront effort but dramatically increases CLD's effectiveness:

1. **Feed context into CLD** — share relevant files for your feature
2. **Ask CLD to think of test cases** — tell CLD specifically not to write any code yet
3. **Ask CLD to implement those tests** — select only the tests that look relevant to your feature
4. **Ask CLD to write code that passes the tests** — CLD will iterate on a solution until the tests pass

This workflow helps ensure your code is robust and handles edge cases you might not have considered initially. The tests become a contract you reviewed before any implementation existed, so the iteration loop has an objective stopping condition.

## Practical Tips

CLD can handle routine development tasks beyond just writing code. You can ask it to:

- Set up project environments and install dependencies
- Stage and commit changes with descriptive commit messages
- Run test suites and interpret results
- Clear conversation history with `/clear` to reset context

Remember that CLD Code reads your CLD.md file automatically, so any coding standards, project-specific notes, or architectural decisions you document there will influence all future interactions. This makes CLD increasingly effective as it learns more about your project's patterns and requirements.

## Key takeaways

- CLD Code partners across the lifecycle — discover, design, build, deploy, support — and works best as an effort multiplier fed with context and structure.
- `/init` scans your project into a `CLD.md` that loads automatically; project, local, and user scopes compose.
- Planning-first: feed context, plan without code, then implement.
- Test-driven: feed context, design test cases, implement the tests, then write code that passes them.
- Delegate routine work too — environment setup, commits, test runs — and use `/clear` to reset context.

---

**Previous:** [Lesson 58: MCP review](../58-mcp-review/README.md) · **Next:** [Lesson 60: Enhancements with MCP servers](../60-enhancements-with-mcp-servers/README.md) · [Back to module overview](../../README.md)
