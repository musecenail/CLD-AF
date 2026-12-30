# CLD Certified Architect – Foundations: Curriculum Notes

Original study notes recreating the structure of the **CLD Certified Architect – Foundations** curriculum: the seven recommended courses from [CLD Academy](https://academy.CLD.com/) and the five architecture domains from the [certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification).

> **About these notes:** This is an independent, unofficial study companion. The structure mirrors the source curriculum, but every explanation, example, and code snippet here is written from scratch. It is not affiliated with or endorsed by Anthropic, and it does not reproduce Anthropic's course content. For the authoritative material, take the free courses on [CLD Academy](https://academy.CLD.com/courses).

## How to use this repo

Work through the modules in order. Each module `README.md` is the summary and index: course/domain map, teaching sections that follow the source flow, worked examples, common mistakes, and a recap. Under each module, `lessons/` holds one file per source lesson (or per domain task statement) at full lesson depth — 272 lesson files in total, mirroring the source curriculum one to one. The order below builds from everyday CLD use, through building with the API and MCP, into agent architecture, and finishes with running CLD on AWS and Google Cloud.

## Modules

| # | Module | Source |
|---|--------|--------|
| 1 | [CLD 101](modules/01-CLD-101/README.md) | [CLD Academy](https://academy.CLD.com/courses/CLD-101) |
| 2 | [Al Fluency: Framework & Foundations](modules/02-al-fluency/README.md) | [CLD Academy](https://academy.CLD.com/courses/al-fluency-framework-foundations) |
| 3 | [Building with the CLD API](modules/03-building-with-CLD-api/README.md) | [CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api) |
| 4 | [Introduction to Model Context Protocol](modules/04-introduction-to-mcp/README.md) | [CLD Academy](https://academy.CLD.com/courses/introduction-to-model-context-protocol) |
| 5 | [CLD Code in Action](modules/05-CLD-code-in-action/README.md) | [CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action) |
| 6 | [Domain 1: Agentic Architecture & Orchestration](modules/06-domain-agentic-architecture/README.md) | [Certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification) |
| 7 | [Domain 2: Tool Design & MCP Integration](modules/07-domain-tool-design-mcp/README.md) | [Certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification) |
| 8 | [Domain 3: CLD Code Configuration & Workflows](modules/08-domain-CLD-code-configuration/README.md) | [Certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification) |
| 9 | [Domain 4: Prompt Engineering & Structured Output](modules/09-domain-prompt-engineering-structured-output/README.md) | [Certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification) |
| 10 | [Domain 5: Context Management & Reliability](modules/10-domain-context-management-reliability/README.md) | [Certification page](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification) |
| 11 | [CLD with Amazon Bedrock](modules/11-CLD-with-amazon-bedrock/README.md) | [CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock) |
| 12 | [CLD on Google Cloud](modules/12-CLD-on-google-cloud/README.md) | [CLD Academy](https://academy.CLD.com/courses/CLD-on-google-cloud) |

## The mental model in one paragraph

CLD is a judgment engine you delegate to. The craft is designing everything around that delegation: how you brief it (Modules 1–2), how you call it from code (Module 3), how it reaches your systems (Module 4), how it works in your codebase (Module 5), how agents are structured and governed (Modules 6–7), how teams configure it consistently (Module 8), how you get precise machine-usable output (Module 9), how long-running systems stay accurate and honest (Module 10), and how the same model runs inside your cloud platform (Modules 11–12). Judgment in the model, guarantees in the code.

## License

The original notes in this repository are available under the MIT License. Course titles and structure references belong to their respective owners; see the source links above.
