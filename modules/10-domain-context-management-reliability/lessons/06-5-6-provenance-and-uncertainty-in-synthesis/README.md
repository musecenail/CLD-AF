# 5.6 Provenance and uncertainty in synthesis: every claim keeps its source

> **Source:** Domain 5 of the [CLD Certified Architect – Foundations certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written for this repository, teaching the same territory in new words with new examples; they are not a copy of Anthropic's content.

## Objectives

After this lesson you should be able to:

- Explain why attribution is the first casualty of summarization, and what that costs.
- Require claim-to-source mappings as structured data from subagents, and preserve them through synthesis.
- Handle conflicting sources by annotation rather than silent arbitration, including the role of dates.
- Separate well-established findings from contested ones, and match report format to content type.
- Design synthesis output that a reader can audit claim by claim.

## Attribution dies first

A research agent gathers findings from a dozen documents. A synthesis step compresses them into a clean report. Somewhere in that compression, the link between each claim and its source is dropped — not out of malice, but because clean prose does not naturally carry footnotes for every sentence, and summarizers optimize for readability.

The result reads authoritatively and cannot be verified. If a number is wrong, nobody can find where it came from. If a claim is challenged, nobody can check whether the source actually said that, or said it about a different year, a different population, a different product. The report has the *form* of knowledge with the *auditability* of a rumor.

This is the same precision loss as lesson 5.1, one level up: there, summarization dropped amounts and dates; here, it drops the connection between statements and evidence. And the defense is the same shape: take what must not be lost out of the prose and carry it as structure.

## Claim-to-source mappings as data

Require every subagent that gathers evidence to emit its findings as structured claim-to-source mappings:

```json
{
  "claim": "Barite saturation index falls as temperature rises in the test brine",
  "source": "internal-run-2026-12-27",
  "excerpt": "SI moved 2.43 -> 1.67 from 25C to 200C at 100 bar",
  "published": "2026-12-27",
  "confidence": "well-supported"
}
```

Each field does work:

- **`claim`** — the finding, stated once, precisely, in the subagent's own words.
- **`source`** — a stable identifier the reader (or a later process) can resolve: document ID, URL, dataset name.
- **`excerpt`** — the supporting passage or values. This is the anti-hallucination field: a claim whose excerpt does not support it is detectable, by a checker agent or a human, in seconds.
- **`published`** — the date of the source, without which conflicts cannot be interpreted (more below).
- **`confidence`** — the subagent's assessment of support strength, in a small controlled vocabulary rather than free prose.

Then — the step systems most often skip — require the synthesis step to *preserve and merge* these mappings, not merely to write prose near them. The final report's claims should each trace to mapping entries. Provenance has to be data the system carries end to end, not a hope the prompt expresses ("please cite your sources" produces citation-shaped text; structured mappings produce checkable citations).

A practical enforcement trick: make synthesis output itself structured — sections containing claims, each claim carrying its source IDs — and render the human-readable report from that structure. If a claim cannot name its sources, it cannot render. The format makes the discipline mechanical instead of aspirational.

## Conflicts: annotate, don't arbitrate

Sooner or later two credible sources report different figures for the same quantity. The worst possible behavior — and the default behavior of an unguarded synthesis — is to silently choose one and present it as settled fact. The reader never learns there was a disagreement, and whichever figure was discarded might have been the right one.

The reliable behavior is annotation:

> "Estimates of the market size differ by source: $4.1B (Industry Report A, 2026) versus $5.6B (Consultancy B, 2025). The gap appears to come from whether adjacent services are included."

Both figures, both sources, both dates, and — where discernible — the reason for the difference. The coordinator or reader reconciles; the agent's job is to make the disagreement visible and intelligible, not to make it disappear.

**Dates are load-bearing here.** A figure from three years ago and a figure from last quarter are not necessarily contradicting each other; the world may simply have changed. Without publication or collection dates in the structured output, synthesis misreads change over time as disagreement — or, just as badly, treats a stale figure as current. This is why `published` is a required field in the mapping, not metadata to add if convenient. The same applies to versions: a claim about "the API" sourced from documentation for v2 and another from v3 are not in conflict; they are about different things, and only provenance data lets synthesis tell.

When sources conflict and neither date nor scope explains it, say so plainly and mark the finding contested. A contested label is information; a coin flip dressed as certainty is a liability.

## Organizing the report for audit

Structure is how a reader checks your agent's work. Three organizing principles:

**Separate the established from the contested.** Well-supported findings — multiple independent sources, recent dates, excerpts that clearly back the claim — belong in the main body. Contested or thinly supported findings belong in a clearly marked section, not interleaved at the same visual weight. Mixing them forces the reader to re-derive trust levels sentence by sentence, which means in practice they will not, and will trust everything equally.

**Match format to content.** Financial and quantitative data belong in tables, where figures can be compared and sources attached per row. Narrative and reasoning belong in prose. Technical findings — configurations, measurements, procedures — belong in structured lists. These are not cosmetic choices: a table makes a missing source visible as an empty cell, while prose hides it mid-paragraph.

**Annotate coverage.** Following lesson 5.3, the report states its own limits: which sources were unavailable, which questions the evidence does not answer, where the mappings are thin. A synthesis that knows its gaps lets a decision-maker price the risk of acting on it.

## A worked miniature

Subagents return mappings; synthesis produces:

```markdown
## Established findings

| Claim | Source | Date |
|---|---|---|
| Anhydrite SI crosses zero near 165C in test brine | internal-run-2026-12-27 | 2026-12-27 |
| Pressure effect on barite SI is modest vs temperature | internal-run-2026-12-27 | 2026-12-27 |

## Contested / incomplete

- Long-term scale inhibitor effectiveness at 200C: vendor note (2024)
  reports strong performance; no independent source found, and the
  patents source was unavailable during this run. Treat as unverified.
```

Every row can be checked. The contested item announces its own weakness. Nothing in the report asks to be trusted on vibes.

## Failure modes

- **Citation-shaped prose.** Bracketed numbers or source names sprinkled for appearance, with no mapping a checker could verify.
- **Excerpt-free claims.** Sources named but no supporting passage, so misattribution is undetectable.
- **Silent arbitration.** One of two conflicting figures presented as fact; the disagreement erased.
- **Dateless synthesis.** Old and new figures blended; change over time misread as contradiction, or staleness presented as currency.
- **Uniform confidence.** Established and speculative findings at the same visual weight, in the same sections.
- **Provenance dropped at the last step.** Subagents emit mappings; synthesis writes free prose and discards them — the most common failure, because it happens after everyone thinks the hard part is done.

## Key takeaways

- Attribution is summarization's first casualty; carry claim-to-source mappings as structured data, excerpts and dates included.
- Synthesis must preserve and merge mappings — ideally by rendering the report from structured claims that cannot exist without sources.
- Conflicting sources are annotated with figures, sources, and dates, never silently arbitrated; dates distinguish change from disagreement.
- Separate established from contested findings, match format to content, and annotate coverage gaps.
- Auditability is what turns agent output into something an organization can rely on — and it is a data-design property, not a writing style.

---

**Previous:** [5.5 Human review and confidence calibration](../05-5-5-human-review-and-confidence-calibration/README.md) · **Next:** [Module overview](../../README.md)
