# 3.1 Configure CLD.md files: hierarchy, scoping, and modular organization

> **Source:** Task statement 3.1 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Place any given instruction at the correct level of the memory hierarchy — user, project, local, or directory — and justify the placement.
- Explain how the levels combine at load time, and why "more specific refines more general" is a tendency you must engineer, not a guarantee.
- Split a growing instruction set across `@import` references and `.CLD/rules/` files so each session pays only for relevant context.
- Write instructions that are checkable and durable instead of vague or perishable.
- Diagnose inconsistent behavior between people or sessions by inspecting which files actually loaded.

## The mental model: layered briefings, not a settings file

A `CLD.md` file is not configuration in the sense of a linter config. Nothing parses it, validates it, or enforces it mechanically. It is prose that CLD Code inserts into context at the start of a session, where it competes for the model's attention alongside your prompt, the files it reads, and everything else. Two consequences follow. First, instructions are followed probabilistically: a crisp, prominent, unambiguous rule is followed almost always; a rule buried in paragraph nine of a 600-line file is followed when the model happens to attend to it. Second, every line you add taxes every session that loads it, whether or not it is relevant. Configuration design is therefore an attention-budget problem, and the hierarchy exists to spend that budget at the right scope.

## The hierarchy and how it composes

| Level | Location | Shared? | Typical contents |
| --- | --- | --- | --- |
| User | `~/.CLD/CLD.md` | No — one person, all projects | Explanation style, preferred shell tools, personal testing taste |
| Project | `./CLD.md` or `./.CLD/CLD.md` | Yes — committed to the repo | Build/test commands, architecture, team conventions |
| Project-local | `./CLD.local.md` | No — gitignored, one checkout | Your sandbox URLs, local ports, personal notes about this repo |
| Directory | `CLD.md` in a subdirectory | Yes, if committed | Conventions for that subtree only |

At session start CLD Code walks from the filesystem root down to your working directory, collecting the `CLD.md` (and `CLD.local.md`) files along the way, plus your user file. Files in subdirectories *below* where you started are loaded lazily, when CLD reads or edits files in those directories. All collected files are concatenated into context — there is no merge algorithm resolving conflicts. When two levels disagree, the model tends to favor the more specific, later, more concrete instruction, but "tends to" is doing real work in that sentence. If your user file says "always write tests first" and the project file says "this legacy module has no test harness; do not add one," you have created a coin flip. The fix is not to hope specificity wins; it is to write the exception explicitly at the specific level ("in `legacy/`, skip the usual test-first rule because there is no harness") so there is no contradiction to resolve.

## The placement test

For each instruction you are tempted to write, ask three questions in order:

1. **Would this be wrong in a different project?** If yes, it is not user-level. "Use `pnpm`" is a project fact; "prefer showing me the diff before committing" is a personal one.
2. **Would a teammate need this to get correct behavior?** If yes, it must be committed — project or directory level. This is the single most common configuration failure: excellent team knowledge stranded in `~/.CLD/CLD.md`, invisible to everyone else and to CI. The symptom is "it works great on my machine" applied to an agent.
3. **Is it true everywhere in the repo, or only in one subtree?** Everywhere goes in the project file; subtree-only goes in that directory's file (or a path-specific rule — lesson 3.3).

A worked layering for a payments service:

```markdown
<!-- ~/.CLD/CLD.md — personal, follows you everywhere -->
- Explain trade-offs briefly before large refactors; skip preamble for small fixes.
- Prefer `rg` over `grep` when searching.
```

```markdown
<!-- ./CLD.md — committed, the team's contract -->
# Acme Billing

## Commands
- Install: `pnpm install` · Test: `pnpm test` · Typecheck: `pnpm typecheck`
- Never run tests with `DATABASE_URL` pointing at production; the test
  harness refuses, but do not work around the refusal.

## Architecture
- `src/api/` handlers validate input with a Zod schema before any DB access.
- Errors crossing a service boundary use `AppError` from `src/errors.ts`;
  never throw raw strings.
- Money is integer cents (`amountCents`), never floating point.
```

```markdown
<!-- src/payments/CLD.md — committed, subtree only -->
# Payments subtree
- All state transitions go through `transition()` in `state-machine.ts`;
  direct status writes are a review blocker.
- Idempotency keys are required on every mutating endpoint here.
- Changes to retry logic need a test simulating a provider timeout.
```

Notice what each level omits. The project file does not repeat the personal style preferences; the payments file does not repeat build commands. Duplication across levels is not harmless redundancy — when the copies drift, you have manufactured a contradiction.

## Writing instructions that survive contact with the model

- **Make them checkable.** "Write clean code" cannot be verified, so it cannot be followed in any measurable way. "Functions over 60 lines need a comment explaining why they are not split" can. Prefer rules a reviewer could mark pass/fail.
- **Give the command, not the concept.** "Run the tests" invites guessing; "`pnpm test --filter billing` runs this package's suite in ~40s" gets executed. Include the fast, scoped variant of slow commands — agents avoid commands they believe are expensive.
- **State the why for non-obvious rules.** "Never edit `src/generated/`" is stronger as "Never edit `src/generated/`; it is regenerated from `schema.graphql` on every build and edits are silently overwritten." The reason lets the model generalize correctly to cases you did not enumerate.
- **Keep perishable facts out.** "The migration to Postgres 16 finishes in March" will be false and still loaded in October. Dates, sprint goals, and temporary workarounds belong in issues, not in a file loaded every session. If a temporary rule is unavoidable, date it and delete it when it expires.
- **Never put secrets in any level.** Project files are committed; user files get pasted into bug reports. Reference where a secret lives ("token is in 1Password under `billing-ci`"), never its value.

## Modular organization: imports and rules

A project file that grows past a few hundred lines usually contains several audiences' instructions stapled together. Two mechanisms split it:

**`@import` references** pull another file's contents into the importing file at load time:

```markdown
# Acme Billing
@docs/architecture.md
@docs/testing-standards.md

## Commands
- Test: `pnpm test`
```

Imports are resolved relative to the file containing them (home-relative paths like `@~/.CLD/standards.md` also work), and imported files may import further files. The important design point: an import is unconditional — importing a 300-line testing document into the root file costs those tokens in every session. Imports shine when different packages import different subsets: `packages/api/CLD.md` imports the API standards, `packages/web/CLD.md` imports the frontend standards, and neither pays for the other's.

**`.CLD/rules/`** holds topic files (`testing.md`, `api-conventions.md`, `deployment.md`) that load alongside the project file. A rules file with no frontmatter loads in every session — organizationally cleaner than a monolith, but the same token cost. A rules file with `paths:` frontmatter loads only when matching files are touched; that conditional loading is the subject of lesson 3.3 and is where the real savings live.

A practical growth path: start with one project file. When a section applies to only one subtree, move it down into that directory. When a section applies to a file *type* scattered across the tree, move it into a path-scoped rule. When a section is a procedure run occasionally rather than a standing rule, it does not belong in memory at all — it belongs in a skill (lesson 3.2).

## Failure modes and diagnosis

- **Teammate gets different behavior.** Almost always team knowledge in a user file, or a project file that was never committed. Run `/memory` in both sessions and diff the loaded-file lists; the discrepancy names itself.
- **A rule is followed only sometimes.** The file is too long, the rule is vague, or another level contradicts it. Shorten, sharpen, and search all levels for the opposing instruction.
- **CLD runs the wrong command.** The documented command is stale, or two levels document different ones. Verify every command in the file by running it; treat a broken documented command as a bug in the repo.
- **Nothing loads at all.** Check the filename is exactly `CLD.md`, that you launched from inside the tree you think you did, and use `/memory` to see the actual list rather than assuming.
- **Directory rules seem ignored.** They load when files in that directory are accessed, not at session start. If you only *discuss* the payments module without opening its files, its `CLD.md` may not be in context yet — reference a file there, or promote truly universal rules to the project level.

`/memory` is the master diagnostic: it lists every file loaded into the session. Check it before rewriting prompts — most "the model ignored me" incidents are "the instruction was never in the room."

## Key takeaways

- The hierarchy is user → project → directory (plus gitignored local notes); files concatenate, so contradictions are resolved by model judgment — eliminate them instead of relying on specificity.
- Placement test: wrong in another project → not user-level; needed by teammates → must be committed; subtree-only → push it down.
- Team knowledge in `~/.CLD/CLD.md` is the classic failure; it is invisible to teammates and CI.
- Write checkable rules with real commands and stated reasons; keep secrets and perishable facts out.
- Split growth with `@import` subsets per package and `.CLD/rules/` topic files; conditional path-scoped rules are where token savings happen.
- Diagnose surprises with `/memory` before changing anything else.

---

**Next:** [3.2 Create and configure custom slash commands and skills](../02-3-2-slash-commands-and-skills/README.md) · [Module overview](../../README.md)
