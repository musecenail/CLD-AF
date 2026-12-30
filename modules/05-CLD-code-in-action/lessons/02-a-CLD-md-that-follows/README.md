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

## First question: is CLD.md even the right tool?

Before writing any rule, classify it. Some rules are guidance — conventions you want followed in the ordinary course of work. Others are hard lines that must never be crossed. CLD.md is the right home for the first kind and the wrong home for the second.

Consider "never push to main." Written in CLD.md, it is a request CLD will honor almost all of the time. Almost is not good enough for an action that can break everyone's day. A hard rule belongs in a PreToolUse hook: code that runs before the action and can actually block it. Even if CLD attempts the push, the hook stops it. That is enforcement rather than persuasion.

The division of labor: hooks guard the lines that cannot be crossed; CLD.md carries the softer conventions that shape everyday work. Lesson 5 covers hooks in depth; the point here is to stop asking a markdown file to do a guardrail's job.

## The four locations

CLD.md is not one file. There are four places it can live, CLD loads all of them together at launch, and they stack — nothing is dropped in favor of another file.

| Location | Path | Owner | Purpose |
| --- | --- | --- | --- |
| Managed policy | Organization-managed location | Platform team | Org-level instructions for every session |
| User | `~/.CLD/CLD.md` | You | Personal preferences that follow you across all projects on the machine |
| Project | `CLD.md` in the repo | The team | Shared conventions, checked into version control |
| Local | `CLD.local.md` in the repo | You, for this repo | Personal notes for one repository only; git-ignore it |

Details that matter:

- **Managed policy** cannot be excluded on its own, but a session skips it entirely if CLD.md loading is off, as with `--bare`. So if the organization needs a hard rule enforced, it belongs in a deny rule or hook in managed settings, not in the managed CLD.md.
- **User** is for how you personally like to work — response style, preferred tools, your own conventions — and applies everywhere.
- **Project** is the team's shared briefing: build and test commands, architecture notes, conventions a new teammate would need. Because it is committed, changes to it go through review like code.
- **Local** is the overlooked one. Suppose you are mid-refactor on your own branch and want CLD to hold some provisional architectural decisions in mind. That does not belong in the shared project file, where it would steer your whole team. It belongs in `CLD.local.md`, which you add to `.gitignore` so it never gets committed.

Choosing the location is choosing the audience. Putting a personal preference in the project file imposes it on teammates; putting a team convention in your user file means teammates' sessions never see it.

## Split a big file with imports

When the project file grows unwieldy, split it into topic files and import them with path syntax:

```markdown
# Project instructions

@.CLD/conventions/code-style.md

@.CLD/conventions/testing.md

@.CLD/conventions/workflow.md
```

Imports are an organization tool, and it is important to know exactly what they buy. At launch, CLD loads the imported files along with CLD.md itself. Everything still enters context up front. Imports do **not** reduce the context load; they only keep the material tidy and maintainable, letting different owners edit different files without merge conflicts in one giant document.

If your goal is genuinely reducing what loads, the answer is a shorter file or moving task-specific procedures into skills (Lesson 3), whose full text loads only when triggered. Imports will not do that job.

## Phrasing is what makes rules stick

Most ignored rules fail on phrasing, not on CLD's willingness. Three fixes cover most cases.

### Be specific and checkable

Vague rules cannot be followed because compliance cannot be verified — by CLD or by you. Compare:

- Vague: "Follow best practices for API routes."
- Specific: "Put new API routes in `src/api/handlers`, one handler per file."

The second version can be checked at a glance. That is the bar: if you cannot tell whether a rule was followed by looking at the result, rewrite it until you can. Specificity also means naming paths, commands, and formats rather than gesturing at quality.

### Name the replacement, don't just ban

A prohibition without an alternative leaves a vacuum CLD fills by guessing:

- Leaves it open: "Don't use default exports." (Then what?)
- Closes it: "Use named exports, not default exports."

Every "don't" should be paired with the "do this instead." This applies to libraries ("use `date-fns`, not moment"), patterns ("prefer composition over inheritance here"), and workflows ("open a pull request rather than pushing to the shared branch").

### Word it plainly instead of shouting

Sprinkling "IMPORTANT" and "YOU MUST" through the file rarely rescues a rule CLD keeps missing. Current models follow plainly worded instructions; heavy emphasis mostly causes over-application, where CLD enforces the rule in situations it was never meant for. If a rule truly cannot bend, it is a hook. If it is getting lost, the file is probably too long — shorten it so the rule stands out.

That last point generalizes: attention is a budget. A lean file of real conventions gets followed; an exhaustive rulebook gets skimmed, and its critical rules drown among trivia. Write the briefing you would give a strong new teammate on day one, not an encyclopedia.

## Keep the file under revision

CLD.md is never finished. Treat it like living code that is edited continuously. When CLD does the wrong thing, do not just fix the output by hand and move on — treat the mistake as a bug report against the instruction file. Often the fix is a missing rule, a vague rule, or a rule in the wrong location. You can even delegate the edit: tell CLD to add the rule to CLD.md, and it writes it for you. Done consistently, the file improves every time something goes wrong, and the same mistake stops recurring.

The corollary is deletion. If you cannot justify a line — if it duplicates what the code already makes obvious, describes a workflow nobody uses, or was a one-off preference from months ago — delete it. Every unjustified line spends attention that justified lines need.

## A worked shape

A healthy project CLD.md tends to contain: how to build, test, and lint (exact commands); the handful of architectural facts that are not obvious from the code; conventions stated specifically with replacements named; and known gotchas. It does not contain hard safety rules (hooks), long procedures for specific tasks (skills), or personal preferences (user/local files).

## Key takeaways

- Hard rules belong in hooks that can block; CLD.md is for conventions. "Most of the time" is not enforcement.
- Four locations stack: managed policy, user (`~/.CLD/CLD.md`), project (committed), and local (`CLD.local.md`, git-ignored). Choose by audience. Managed CLD.md is skipped under `--bare`, so org hard rules need managed settings.
- Imports organize a long file but load everything up front; they do not save context.
- Rules stick when they are specific and checkable, name the replacement instead of only banning, and are worded plainly rather than shouted.
- Revise continuously: every CLD mistake is a bug report against the file, and unjustified lines get deleted. The leaner the file, the more of it gets followed.

---

**Previous:** [Lesson 1: Steering long sessions](../01-steering-long-sessions/README.md) · **Next:** [Lesson 3: Verification skills](../03-verification-skills/README.md) · [Back to Module 5](../../README.md)
