# Lesson 2: Writing a CLD.md that CLD actually follows

> **Source:** [Writing a CLD.md that CLD actually follows — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/a-CLD-md-that-follows). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text.

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Decide whether a rule belongs in CLD.md at all, or in a hook where it is enforced by code.
- Place instructions correctly across the four CLD.md locations and explain how they stack.
- Split a large file with imports, knowing what imports do and do not save.
- Phrase rules so they are specific, checkable, and name the replacement behavior.
- Maintain the file as living code, revising it every time CLD gets something wrong.

## First, ask if CLD.md is even the right tool

Before you write a rule down, sort it. Is it guidance you want followed in the ordinary course of work, or is it a line that must never be crossed? Those are different jobs, and they belong in different places.

Take "never push to main." In CLD.md, that's a request CLD will respect almost every time. Almost isn't good enough when one slip can break everyone's day.

Put hard lines in a PreToolUse hook instead. A hook is code that runs before the action, and it can block the action outright. Even if CLD tries the push, the hook stops it. That's enforcement, not persuasion.

So divide the labor. Hooks guard what can't be crossed. CLD.md carries the softer conventions that shape everyday work. Lesson 5 covers hooks in depth — for now, just stop asking a markdown file to do a guardrail's job.

## The four locations

CLD.md isn't one file. It can live in four places, CLD loads all of them together at launch, and they stack — nothing is dropped in favor of another file.

| Location | Path | Owner | Purpose |
| --- | --- | --- | --- |
| Managed policy | Organization-managed location | Platform team | Org-level instructions for every session |
| User | `~/.CLD/CLD.md` | You | Personal preferences that follow you across all projects on the machine |
| Project | `CLD.md` in the repo | The team | Shared conventions, checked into version control |
| Local | `CLD.local.md` in the repo | You, for this repo | Personal notes for one repository only; git-ignore it |

A few details matter:

- **Managed policy** can't be excluded on its own, but a session skips it entirely if CLD.md loading is off, as with `--bare`. So if the organization needs a hard rule enforced, put it in a deny rule or hook in managed settings, not in the managed CLD.md.
- **User** is for how you personally like to work — response style, preferred tools, your own conventions. It applies everywhere.
- **Project** is the team's shared briefing: build and test commands, architecture notes, the conventions a new teammate would need. Because it's committed, changes to it go through review like code.
- **Local** is the easy one to overlook. Say you're mid-refactor on your own branch and want CLD to hold some provisional architectural decisions in mind. That doesn't belong in the shared project file, where it would steer your whole team. It goes in `CLD.local.md`, which you add to `.gitignore` so it never gets committed.

Choosing the location is choosing the audience. A personal preference in the project file imposes it on teammates. A team convention in your user file means your teammates' sessions never see it.

## Split up a big file with imports

When the project file gets unwieldy, break it into topic files and pull them in with path syntax:

```markdown
# Project instructions

@.CLD/conventions/code-style.md

@.CLD/conventions/testing.md

@.CLD/conventions/workflow.md
```

Imports are an organization tool, so know exactly what they buy you. At launch, CLD loads the imported files right along with CLD.md itself. Everything still enters context up front.

Imports do **not** reduce the context load. They keep the material tidy and maintainable, and they let different owners edit different files without merge conflicts in one giant document. That's all.

If you actually want less loaded up front, shorten the file, or move task-specific procedures into skills (Lesson 3), whose full text loads only when triggered. Imports won't do that job.

## Phrasing is what makes rules stick

Once a rule belongs in CLD.md, whether CLD follows it mostly comes down to phrasing. Most ignored rules fail here, not on willingness. Three fixes cover most cases.

### Be specific and checkable

A vague rule can't really be followed, because compliance can't be verified — by CLD or by you. Compare:

- Vague: "Follow best practices for API routes."
- Specific: "Put new API routes in `src/api/handlers`, one handler per file."

The second one you can check at a glance. That's the bar: if you can't tell whether a rule was followed by looking at the result, rewrite it until you can.

Specificity also means naming paths, commands, and formats instead of gesturing at quality.

### Name the replacement, don't just ban something

A prohibition with no alternative leaves a vacuum CLD fills by guessing:

- Leaves it open: "Don't use default exports." Then what?
- Closes it: "Use named exports, not default exports."

Pair every "don't" with a "do this instead." That goes for libraries ("use `date-fns`, not moment"), patterns ("prefer composition over inheritance here"), and workflows ("open a pull request rather than pushing to the shared branch").

### Word it plainly instead of shouting

Sprinkling "IMPORTANT" and "YOU MUST" through the file rarely rescues a rule CLD keeps missing. Current models follow plainly worded instructions. Heavy emphasis mostly causes over-application, where CLD enforces the rule in situations it was never meant for.

If a rule truly can't bend, it's a hook. If it's getting lost, the file is probably too long — shorten it so the rule stands out.

That last point generalizes. Attention is a budget. A lean file of real conventions gets followed; an exhaustive rulebook gets skimmed, and its critical rules drown among trivia. Write the briefing you'd give a strong new teammate on day one, not an encyclopedia.

## Keep the file under revision

Your CLD.md is never finished. Treat it like living code that keeps getting edited.

When CLD does the wrong thing, don't just fix the output by hand and move on. Treat the mistake as a bug report against the instruction file. Often the fix is a missing rule, a vague rule, or a rule sitting in the wrong location.

You can even delegate the edit. Tell CLD to add the rule to CLD.md, and it writes it for you. Do that consistently and the file improves every time something goes wrong — and the same mistake stops recurring.

The corollary is deletion. If you can't justify a line — it duplicates what the code already makes obvious, describes a workflow nobody uses, or was a one-off preference from months ago — delete it. Every unjustified line spends attention that justified lines need.

## The bottom line

Treat your CLD.md like production code. A healthy project file tends to hold how to build, test, and lint (exact commands), the handful of architectural facts that aren't obvious from the code, conventions stated specifically with replacements named, and known gotchas.

It doesn't hold hard safety rules (hooks), long procedures for specific tasks (skills), or personal preferences (user and local files).

To keep it lean and followable:

1. Move hard rules to hooks, where they're actually enforced.
2. Organize long files with imports — just remember they don't reduce context.
3. Make every rule specific and checkable, and name the replacement.
4. Word rules plainly instead of adding emphasis.
5. Keep revising whenever CLD gets something wrong, and delete lines you can't justify.

The whole idea is simple: the leaner the file, the more of it CLD follows.

## Key takeaways

- Hard rules belong in hooks that can block; CLD.md is for conventions. "Most of the time" is not enforcement.
- Four locations stack: managed policy, user (`~/.CLD/CLD.md`), project (committed), and local (`CLD.local.md`, git-ignored). Choose by audience. Managed CLD.md is skipped under `--bare`, so org hard rules need managed settings.
- Imports organize a long file but load everything up front; they do not save context.
- Rules stick when they are specific and checkable, name the replacement instead of only banning, and are worded plainly rather than shouted.
- Revise continuously: every CLD mistake is a bug report against the file, and unjustified lines get deleted. The leaner the file, the more of it gets followed.

---

**Previous:** [Lesson 1: Steering long sessions](../01-steering-long-sessions/README.md) · **Next:** [Lesson 3: Verification skills](../03-verification-skills/README.md) · [Back to Module 5](../../README.md)
