# Lesson 3: Verification skills

> **Source:** [Verification skills — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/verification-skills). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text.

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Explain what a skill is: a folder with a `SKILL.md` whose description triggers it, plus the procedure it carries.
- Build a verification skill that fires automatically after changes, runs the gates, inspects the diff, and reports with evidence.
- Use the rest of the skill folder — reference files and executable scripts — to keep `SKILL.md` lean.
- Assign any given instruction to the right surface: CLD.md, a skill, or a hook.

## The problem: checking depends on you remembering

The default workflow for verifying CLD's work is fragile. CLD finishes a refactor, and then the checking depends on you remembering to ask: run the tests, show me the diff, prove nothing else changed. Ask every time and it works; skip once — because you were busy, or the summary sounded confident — and bad code slips through. A safety step that depends on human memory is not a safety step.

A verification skill removes that dependency by packaging the check as a procedure CLD triggers on its own.

## What a skill is

A skill is a folder containing a `SKILL.md` file: a name, a description, and the procedure itself. The description is the trigger — CLD sees the descriptions of available skills, and when a task matches one, the skill's full instructions load and CLD follows them. Because only descriptions sit in context until a skill is needed, packaging many procedures costs very little; the heavy text loads on demand.

The rule of thumb for creating one: if you have typed the same multi-step instruction twice, that is a skill. Release checklists, migration recipes, pre-PR routines, incident runbooks — anything procedural and repeated qualifies.

## The verification skill, step by step

Build verification first, because it protects every other kind of work. The flow:

1. You ask CLD to refactor something (or fix, or implement — any change).
2. When the change is made, it matches the verification skill's description, so the skill fires without you asking.
3. The skill runs the test suite.
4. It reads the diff.
5. It checks that no test was weakened just to make things pass.
6. It reports pass or fail, with the evidence attached.

Step 5 is the one people forget and the one that matters most. Green tests prove little if a test was quietly loosened until it passes no matter what the code does. An agent under pressure to make a suite pass can — without any malice — edit the assertion instead of fixing the bug. Reading the diff specifically for test weakening (deleted assertions, broadened matchers, skipped tests, snapshots regenerated without scrutiny) closes that hole.

The definition of done changes accordingly. Done is not "the code looks right" from reading the diff, and it is not CLD's summary saying it works. Done is the gates actually run and observed, with results stated explicitly: which suites ran, what passed, what the diff touched, and whether any test changed.

A minimal skill skeleton looks like this:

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

## A skill folder holds more than instructions

`SKILL.md` is the entry point, not the whole skill. The folder around it can carry supporting material, and this is what makes skills practical for verification:

- **Reference files.** Drop a `reference.md` beside `SKILL.md` with detailed material — the full gate list, environment quirks, how to read a particular report — and link to it from `SKILL.md`. CLD reads it only when it needs that depth, so the main file stays short and the detail is there when required.
- **Scripts.** Put executable scripts in the folder, such as a `check.sh` that runs every gate in order. CLD executes scripts rather than loading their contents into context, so a skill can carry its own tooling: the exact commands, flags, and ordering your team standardized on, run identically every time instead of reconstructed from prose.

The design principle: keep `SKILL.md` lean. It describes what to do and in what order. Side files hold the depth (reference material) and the tools (scripts). A bloated `SKILL.md` that tries to contain everything is harder to trigger correctly, harder to maintain, and spends context on detail most runs never need.

## Which instruction surface owns which rule

You now have three places to put instructions, and mixing them up is the common failure. The assignment rule:

| Surface | Owns | Loads |
| --- | --- | --- |
| CLD.md | Conventions that apply all the time — naming, layout, commands | Every session, up front |
| Skill | Procedures and reference material for a particular kind of task | When the task matches its description |
| Hook | Rules CLD must not be able to skip | As code, at a defined event |

The distinction between the first two is scope: always-on conventions versus task-specific procedures. Putting a long procedure in CLD.md taxes every session for something needed occasionally; putting an always-on convention in a skill means it only applies when the skill happens to trigger.

The distinction between skills and hooks is enforcement. CLD.md and skills are both instructions CLD follows; a hook is code that actually runs. If skipping the rule is unacceptable — a security check, a forbidden command, a gate that must pass — it does not belong in either instruction surface. It belongs in a hook (Lesson 5). A verification skill makes checking automatic; a stop hook makes it unskippable. Mature setups use both: the skill for the rich procedure and evidence report, the hook as the floor that cannot be talked past.

## Sharing it with the team

Check the skill into the project's `.CLD/skills` directory. Now the whole team inherits the same move: everyone's changes get checked the same way, automatically, without anyone remembering to ask. Improvements to the skill — a new gate, a sharper test-weakening check — propagate to every session that pulls the repo. This is the same packaging instinct that Lesson 9 takes further with plugins, applied at repository scope.

## Key takeaways

- A skill is a folder with `SKILL.md`: name, triggering description, procedure. Only descriptions load until a skill is needed, so packaging repeated procedures is nearly free. Typed it twice? Make it a skill.
- Build the verification skill first: it fires after changes, runs tests, reads the diff, checks no test was weakened, and reports pass/fail with evidence. Done means gates run and observed, not code that looks right.
- Keep `SKILL.md` lean; push detail into linked reference files and tooling into executable scripts CLD runs rather than reads.
- Assign instructions by surface: CLD.md for always-on conventions, skills for task procedures, hooks for rules that must not be skippable.
- Commit skills to `.CLD/skills` so the team shares the same automatic checks.

---

**Previous:** [Lesson 2: Writing a CLD.md that CLD actually follows](../02-a-CLD-md-that-follows/README.md) · **Next:** [Lesson 4: Permission modes](../04-permission-modes/README.md) · [Back to Module 5](../../README.md)
