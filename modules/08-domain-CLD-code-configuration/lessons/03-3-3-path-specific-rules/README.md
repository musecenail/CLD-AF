# 3.3 Apply path-specific rules for conditional convention loading

> **Source:** Task statement 3.3 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Recognize conventions that follow a file type rather than a folder, and explain why directory `CLD.md` files cannot express them.
- Write rules in `.CLD/rules/` with correct `paths:` glob frontmatter, including multi-pattern and brace-expansion forms.
- Choose among project `CLD.md`, directory `CLD.md`, unconditional rules, and path-specific rules for a given convention.
- Design a rule set that covers tests, migrations, infrastructure, and generated code without overlap or contradiction.
- Diagnose a rule that fails to load, or loads when it should not.

## The gap in the hierarchy

The memory hierarchy from lesson 3.1 scopes instructions by *location*: user, project, directory. But a large class of conventions is scoped by *kind*. Test files live beside the code they test, scattered through every package. Database migrations live in one folder per service, several folders in a monorepo. React components, Terraform modules, SQL files, and generated code each carry conventions that apply wherever those files appear — and nowhere else.

Forcing kind-scoped conventions into location-scoped files fails two ways. Put testing conventions in the project `CLD.md` and every session pays for them, including sessions that never touch a test — and worse, the instructions sit far from the moment of use, diluted among everything else. Duplicate them into each directory's `CLD.md` and you have N copies to keep in sync, which means they will drift. Path-specific rules are the missing axis: a file in `.CLD/rules/` whose frontmatter declares glob patterns, loaded into context when CLD reads or edits a file matching those patterns.

## Anatomy of a rule

```markdown
---
paths:
  - "**/*.test.ts"
  - "**/*.test.tsx"
  - "test/fixtures/**"
---

# Testing conventions
- Name tests by behavior: "rejects expired tokens", not "test validateToken 3".
- Build state with the factories in `test/fixtures/`; never hand-roll
  database rows inline.
- A test that only asserts a mock was called is not a valuable test;
  assert on observable behavior or state.
- Every bug fix lands with a regression test named after the failure.
```

Three properties matter. First, loading is **triggered by file access**: the rule enters context when a matching file is read or edited, which is exactly when its instructions become actionable — proximity in time is part of why conditional rules are followed more reliably than the same text buried in a monolith. Second, **multiple rules stack**: editing `src/api/users.test.ts` can load the testing rule and an API rule simultaneously, so rules must compose rather than contradict. Third, a rules file **without** `paths:` frontmatter loads unconditionally, every session — useful purely as organization, splitting a monolith into topic files, but with no token savings.

## Glob patterns that do what you mean

Patterns match paths relative to the project root. The forms you will actually use:

| Pattern | Matches | Typical use |
| --- | --- | --- |
| `**/*.test.ts` | Test files at any depth | File-type conventions |
| `src/api/**/*` | Everything under one subtree | Subtree conventions without a directory file |
| `**/*.{ts,tsx}` | Brace expansion: either extension | Avoid duplicating a rule per extension |
| `**/migrations/*.sql` | Migration files in any service | Monorepo-wide kind conventions |
| `terraform/**/*` | One top-level tree | Infrastructure rules |

The common glob mistakes: `*.test.ts` matches only the project root, not nested files — you almost always want the leading `**/`. And a pattern anchored too narrowly (`src/billing/**/*.test.ts`) silently stops covering the new package someone adds next quarter. Prefer patterns that describe the *kind* (`**/*.test.ts`) over patterns that enumerate today's locations, unless the convention truly is location-bound.

## Choosing the right container

| Convention shape | Container | Example |
| --- | --- | --- |
| True everywhere, every session | Project `CLD.md` | "Money is integer cents" |
| True in one subtree, whatever the file type | Directory `CLD.md` | Payments state-machine rules |
| True for a file type scattered across the tree | Path-specific rule | Test naming, fixture usage |
| Topic file, always relevant, split for readability | Unconditional `.CLD/rules/` file | Deployment checklist |
| Procedure run occasionally | Skill (lesson 3.2) | Quarterly dependency audit |

The tell that you need a path rule: you catch yourself writing a convention beginning "when editing…" in a file that loads always. That conditional clause is the rule asking to be born — move the condition into frontmatter where the loader enforces it, instead of asking the model to remember to apply it.

## A worked rule set

Four rules cover most codebases' kind-scoped conventions:

```markdown
---
paths:
  - "**/migrations/**"
---
# Migration conventions
- Migrations are append-only: never edit a migration that has run
  anywhere; write a new one.
- Every migration ships with a tested rollback, or an explicit
  comment explaining why rollback is impossible.
- Backfills over 100k rows run in batches; no single-statement updates.
```

```markdown
---
paths:
  - "terraform/**/*"
  - "**/*.tf"
---
# Infrastructure conventions
- Every resource carries `owner` and `environment` tags.
- No inline secrets; reference the secret manager.
- Changes that force resource replacement must be called out
  explicitly in the summary, with the blast radius.
```

```markdown
---
paths:
  - "src/generated/**"
  - "**/*.gen.ts"
---
# Generated code
- Never edit these files directly. Change the source schema and
  regenerate with `pnpm codegen`; hand edits are overwritten.
```

```markdown
---
paths:
  - "src/api/**/*.ts"
---
# API handler conventions
- Validate input with a Zod schema before any database access.
- Errors leave the handler as `AppError`; never leak raw exceptions
  or stack traces to clients.
```

Note the generated-code rule: it is a *negative* convention — do not touch — and path rules are the only container that delivers it at the exact moment CLD opens the file it must not edit. In a project `CLD.md` it is one line among two hundred; as a path rule it is the whole message, arriving on time.

Keep each rule short and single-topic. A rule is loaded alongside everything else in context; a 200-line testing rule recreates the monolith problem at smaller scale. If a rule needs reference material, point to a document CLD can read on demand rather than inlining it.

## Failure modes and diagnosis

- **Rule never loads.** Check the pattern against a real path: missing `**/` prefix, wrong extension, or frontmatter that is not valid YAML (unquoted `*` can be parsed as an alias — quote your patterns). Confirm by opening a matching file and running `/memory` to see whether the rule appears.
- **Rule loads but is ignored.** It contradicts the project file or another stacked rule, or it is too long and vague. Search all containers for the opposing instruction; shorten and make the rule checkable.
- **Rule loads everywhere.** The pattern is broader than intended — `src/**/*` where you meant `src/api/**/*` — or the file has no `paths:` frontmatter at all and loads unconditionally. Both waste the budget the mechanism exists to save.
- **Coverage quietly rots.** A new file type appears (`*.spec.ts` alongside `*.test.ts`) and the rule's patterns no longer describe the kind. When the team adopts a new convention for naming, grep the rules directory as part of the change.
- **Discussion without file access.** Like directory `CLD.md` files, path rules trigger on file access. Planning a testing overhaul in the abstract may not load the testing rule until a test file is opened; reference one explicitly if the conventions must shape the discussion.

## Key takeaways

- Location-scoped memory cannot express kind-scoped conventions; path-specific rules add the missing axis.
- A rule in `.CLD/rules/` with `paths:` glob frontmatter loads when a matching file is read or edited — relevant, timely, and free in sessions that never touch those files.
- Write patterns that describe the kind (`**/*.test.ts`), quote them in YAML, and use brace expansion instead of duplicating rules.
- "When editing…" in an always-loaded file is a path rule waiting to be extracted.
- Rules stack, so they must compose; keep each short, single-topic, and checkable.
- Diagnose with `/memory` after opening a matching file; most failures are pattern or frontmatter errors.

---

**Previous:** [3.2 Create and configure custom slash commands and skills](../02-3-2-slash-commands-and-skills/README.md) · **Next:** [3.4 Determine when to use plan mode vs. direct execution](../04-3-4-plan-mode-vs-direct-execution/README.md) · [Module overview](../../README.md)
