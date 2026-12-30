# Lesson 3: Verification skills

> **Source:** [Verification skills — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/verification-skills). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text.

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Explain what a skill is: a folder with a `SKILL.md` whose description triggers it, plus the procedure it carries.
- Build a verification skill that fires automatically after changes, runs the gates, inspects the diff, and reports with evidence.
- Use the rest of the skill folder — reference files and executable scripts — to keep `SKILL.md` lean.
- Assign any given instruction to the right surface: CLD.md, a skill, or a hook.

## Why a verification skill is the one to build first

Think about how checking usually goes. CLD finishes a refactor, and then the verification depends on you remembering to ask for it: run the tests, show me the diff, prove nothing else changed.

Ask every time and it works. Skip once — you're busy, or the summary sounded confident — and bad code slips through. A safety step that depends on human memory isn't a safety step.

A verification skill removes that dependency. You ask CLD to refactor something (or fix, or implement — any change). When the change is made, it matches the skill's description, so the skill fires on its own. From there it:

- Runs the test suite.
- Reads the diff.
- Checks that no test was weakened just to make things pass.
- Reports pass or fail, with the evidence attached.

The whole flow runs without you asking. The description is the trigger, and once triggered, the skill walks the same steps every time.

Pay attention to that third check. Green tests prove little if a test was quietly loosened until it passes no matter what the code does. An agent under pressure to make a suite pass can — without any malice — edit the assertion instead of fixing the bug.

So the skill reads the diff specifically for test weakening: deleted assertions, broadened matchers, skipped tests, snapshots regenerated without scrutiny. That closes the hole.

Your definition of done changes with it. Done isn't "the code looks right" from reading the diff, and it isn't CLD's summary saying it works. Done is the gates actually run and observed, with results stated explicitly: which suites ran, what passed, what the diff touched, and whether any test changed.

A minimal skeleton looks like this:

```markdown
---
name: verify-change
description: Use after any code change, refactor, or bug fix, before
  reporting the work as done. Runs tests, inspects the diff, and checks
  that no test was weakened.
---

# Verify the change

1. Run the full test suite and the type checker. Record the exact commands
   and their results.
2. Read the complete diff, including new and deleted files.
3. Inspect every test change: flag deleted or loosened assertions, newly
   skipped tests, and regenerated snapshots. A test change must be justified
   by the behavior change, never by convenience.
4. Report: pass or fail, the evidence (commands, results, files touched),
   and anything you could not verify.
```

The description does the triggering work, so write it to match the situations where the skill should fire, in the words those situations would use.

And verification is just the first example. The same shape carries any procedure your team repeats: a release checklist, a migration recipe, a pre-PR routine, an incident runbook. The rule of thumb: if you've typed the same multi-step instruction twice, that's a skill.

Build verification first, though. It protects every other kind of work.

## A skill folder can hold more than instructions

A skill isn't just a single `SKILL.md` file. It's a folder, and the folder around that file can carry supporting material. That's what makes skills practical for verification.

- **Reference files.** Drop a `reference.md` beside `SKILL.md` with the detailed material — the full gate list, environment quirks, how to read a particular report — and link to it from `SKILL.md`. CLD reads it only when it needs that depth, so your main file stays short and the detail is there when required.
- **Scripts.** Put executable scripts in the folder too, like a `check.sh` that runs every gate in order. CLD executes scripts rather than loading their contents into context, so a skill can carry its own tooling: the exact commands, flags, and ordering your team standardized on, run identically every time instead of reconstructed from prose.

The design principle is simple: keep `SKILL.md` lean. It describes what to do and in what order. Side files hold the depth (reference material) and the tools (scripts).

A bloated `SKILL.md` that tries to contain everything is harder to trigger correctly, harder to maintain, and spends context on detail most runs never need.

## Which instruction surface owns which rule

By now you've got three places to put instructions, and mixing them up is the common failure. Here's how to keep them straight:

| Surface | Owns | Loads |
| --- | --- | --- |
| CLD.md | Conventions that apply all the time — naming, layout, commands | Every session, up front |
| Skill | Procedures and reference material for a particular kind of task | When the task matches its description |
| Hook | Rules CLD must not be able to skip | As code, at a defined event |

The line between the first two is scope: always-on conventions versus task-specific procedures. Put a long procedure in CLD.md and you tax every session for something needed occasionally. Put an always-on convention in a skill and it only applies when the skill happens to trigger.

The line between skills and hooks is enforcement. CLD.md and skills are both instructions CLD follows. A hook is code that actually runs.

So if skipping a rule is unacceptable — a security check, a forbidden command, a gate that must pass — it doesn't belong in either instruction surface. It belongs in a hook (Lesson 5).

A verification skill makes checking automatic. A stop hook makes it unskippable. Mature setups use both: the skill for the rich procedure and evidence report, the hook as the floor that can't be talked past.

## The recap

A skill is a folder with a `SKILL.md` inside it: a name, a description that triggers it, and the procedure itself. Only the descriptions load into context until a skill is needed, so packaging every procedure you repeat costs very little.

Start with verification. Build the skill and check it into your project's `.CLD/skills` directory. Now the whole team inherits the same move: everyone's changes get checked the same way, automatically, without anyone remembering to ask.

Improvements propagate, too. A new gate or a sharper test-weakening check reaches every session that pulls the repo. It's the same packaging instinct Lesson 9 takes further with plugins, applied at repository scope.

## Key takeaways

- A skill is a folder with `SKILL.md`: name, triggering description, procedure. Only descriptions load until a skill is needed, so packaging repeated procedures is nearly free. Typed it twice? Make it a skill.
- Build the verification skill first: it fires after changes, runs tests, reads the diff, checks no test was weakened, and reports pass/fail with evidence. Done means gates run and observed, not code that looks right.
- Keep `SKILL.md` lean; push detail into linked reference files and tooling into executable scripts CLD runs rather than reads.
- Assign instructions by surface: CLD.md for always-on conventions, skills for task procedures, hooks for rules that must not be skippable.
- Commit skills to `.CLD/skills` so the team shares the same automatic checks.

---

**Previous:** [Lesson 2: Writing a CLD.md that CLD actually follows](../02-a-CLD-md-that-follows/README.md) · **Next:** [Lesson 4: Permission modes](../04-permission-modes/README.md) · [Back to Module 5](../../README.md)
