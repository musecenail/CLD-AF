# Lesson 65: Qualities of agents

**Source:** [Qualities of agents — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/qualities-of-agents)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The behavioral pattern shared by CLD Code and computer use: observe first, then act
- A comparison of the two systems across tools, context, task value, and error cost
- The four qualities of effective agents: focused toolsets in loops, context gathering, high-value/low-risk tasks, and continuous evaluation
- How to apply these qualities when designing your own agents

After exploring CLD Code and Computer Use, we can identify key patterns that reveal what makes agents successful. Both tools demonstrate a systematic approach to problem-solving that relies on focused tool usage, environmental awareness, and iterative execution. The course closes by stepping back from two very different systems — one editing a codebase, one driving a desktop — and asking what makes both work.

## How Agents Work in Practice

When CLD was asked to add a test for a specific corner case, it followed a clear pattern of tool usage. The agent made four distinct tool calls: two to read existing files, one to update a file, and one to run tests. This breakdown reveals something important about agent behavior.

Three of these calls were purely about gathering information from the environment — understanding the existing codebase before making changes. Only one call actually modified the environment. This pattern of "observe first, then act" appears consistently across both CLD Code and Computer Use. That ratio is the signature of effective agent behavior: the agent spends most of its effort building an accurate picture of the environment — the existing code, the current state, the success criteria — and acts only once it understands what it's changing.

Computer Use follows the same approach when testing web applications. Each tool call returns a screenshot, giving CLD immediate visual feedback about the current state of the interface. This constant feedback loop allows the agent to understand what's happening and adjust its next actions accordingly. The feedback loop is not overhead; it's the mechanism by which the agent stays oriented in an environment it cannot see except through its tools.

## Comparing Agent Approaches

Both CLD Code and Computer Use share several fundamental characteristics that make them effective:

- **Tool-based execution:** Both systems use tools extensively and run them in loops until reaching success criteria or hitting an error
- **Environmental context:** Rather than relying on detailed prompts or RAG processes, they gather context directly through tool interactions — pulling it live, as needed, in the form the environment actually presents it
- **Focused toolsets:** Each agent has a small, well-defined set of tools with clear purposes — file operations and shell for one, mouse, keyboard, and screenshot for the other
- **High-value, low-risk tasks:** Both tackle complex problems where mistakes are manageable — knowledge-intensive work that would otherwise consume skilled human time
- **Low error costs:** Computer Use has very low error costs, since a wrong click in an isolated container harms nothing, while CLD Code has low but not negligible costs — a bad edit is caught by tests and version control, yet it can waste time or, unreviewed, ship. The difference in error cost explains the difference in guardrails each system needs.

## Key Qualities of Effective Agents

Based on these observations, successful agents share four critical qualities:

### Focused Tool Sets Running in Loops

Agents work best with a small number of simple, well-defined tools. They keep executing these tools until reaching an iteration limit, encountering an error, or meeting success criteria. This iterative approach allows for course correction and refinement — simplicity compounds, because each tool is easy for the model to choose correctly, and a failed test or an unexpected screenshot becomes input to the next iteration rather than a terminal failure.

### Context is Everything

CLD has no inherent knowledge of your specific environment. It needs tools to read from and understand the current state of whatever system it's working with. The quality of context gathering directly impacts agent performance. When you design your own agents, treat the context-gathering tools — read, search, screenshot, inspect — as first-class parts of the toolset, not afterthoughts, and let the agent pull context as needed instead of trying to front-load everything into the prompt.

### High Value Tasks with Low Error Costs

Agents excel at complex, knowledge-intensive work where mistakes won't cause major damage. Writing code is a perfect example — it requires significant expertise, but errors can be caught and fixed without catastrophic consequences. Avoid using agents for high-stakes decisions where errors could have serious economic or safety impacts. Before you point an agent at a task, ask what a mistake costs and how you'll catch it; if the answer is "a lot" and "maybe we won't," add guardrails, human review, or a different approach entirely.

### Continuous Evaluation

The only reliable way to build effective agents is through rigorous testing. Create evaluation criteria and continuously test your agent's performance against real scenarios. This feedback loop is essential for identifying weaknesses and improving reliability — and it extends to testing your prompts and tool descriptions themselves, since those are part of the agent's behavior too. An agent you aren't evaluating is an agent whose quality you're guessing at.

Understanding these patterns helps explain why CLD Code and Computer Use work so well — they're designed around these fundamental principles of effective agent architecture. When building your own agents, keep these qualities in mind to create systems that are both powerful and reliable: give the agent a small, focused toolset and a loop to run it in, tools to gather context before acting, tasks where the value is high and the cost of error is low, and an evaluation loop that tells you whether any of it is actually working.

## Key takeaways

- Effective agents observe first, then act: most tool calls gather context, few modify the environment.
- CLD Code and computer use share the same deep structure — tools in loops, live environmental context, focused toolsets, high-value tasks, low error costs.
- Quality one and two: small, well-defined toolsets run iteratively, and context gathering that determines performance.
- Quality three: aim agents at high-value work where mistakes are cheap to catch and fix; keep them away from high-stakes decisions.
- Quality four: continuous evaluation against real scenarios, including your prompts and tool descriptions.

---

**Previous:** [Lesson 64: How computer use works](../64-how-computer-use-works/README.md) · [Back to module overview](../../README.md)
