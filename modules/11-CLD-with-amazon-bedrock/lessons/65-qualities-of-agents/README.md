# Lesson 65: Qualities of agents

**Source:** [Qualities of agents — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/qualities-of-agents)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- The behavioral pattern shared by CLD Code and computer use: observe first, then act
- A comparison of the two systems across tools, context, task value, and error cost
- The four qualities of effective agents: focused toolsets in loops, context gathering, high-value/low-risk tasks, and continuous evaluation
- How to apply these qualities when designing your own agents

## Observe first, then act

The course closes by stepping back from two very different systems — CLD Code editing a codebase, computer use driving a desktop — and asking what makes both work. The answer starts with a small observation. Asked to add a test for a specific corner case, CLD Code made four tool calls: two to read existing files, one to update a file, and one to run the tests. Three of the four were purely information gathering. Only one modified anything.

That ratio is the signature of effective agent behavior: **observe first, then act**. The agent spends most of its effort building an accurate picture of the environment — the existing code, the current state, the success criteria — and acts only once it understands what it is changing. Computer use shows the same pattern in visual form: nearly every action returns a screenshot, so the agent constantly re-observes the interface and adjusts. The feedback loop is not overhead; it is the mechanism by which the agent stays oriented in an environment it cannot see except through its tools.

## Comparing the two systems

CLD Code and computer use look different on the surface but share their deep structure:

- **Tool-based execution in loops.** Both act exclusively through tools, iterating until success criteria are met, an error intervenes, or a limit is reached.
- **Environmental context, gathered live.** Neither relies on an exhaustive prompt or a retrieval pipeline prepared in advance. They pull context from the environment through tool interactions, as needed, in the form the environment actually presents it.
- **Focused toolsets.** Each has a small number of well-defined tools with clear purposes — file operations and shell for one, mouse/keyboard/screenshot for the other.
- **High-value tasks.** Both take on complex, knowledge-intensive work that would otherwise consume skilled human time.
- **Low error costs.** Computer use in an isolated container has very low error costs — a wrong click harms nothing. CLD Code's are low but not negligible: a bad edit is caught by tests and version control, yet it can waste time or, unreviewed, ship. The difference in error cost explains the difference in guardrails each system needs.

## The four qualities of effective agents

### 1. Focused tool sets running in loops

Agents work best with a small number of simple, well-defined tools, executed in a loop until success criteria are met, an error occurs, or an iteration limit stops the run. Simplicity compounds: each tool is easy for the model to choose correctly, and the loop provides course correction — a failed test or an unexpected screenshot becomes input to the next iteration rather than a terminal failure. When designing your own agent, resist the urge to expose fifty tools; a handful of composable primitives, clearly described, outperforms a sprawling API surface. Always include the stopping conditions: an agent without an iteration limit or success criteria is a loop looking for somewhere to go wrong.

### 2. Context is everything

CLD has no inherent knowledge of your environment — your codebase, your documents, your desktop, your data. Everything it knows about the task's specifics arrives through tools that read the environment's current state. Agent performance is therefore bounded by context-gathering quality: if the tools cannot surface the relevant state, or the agent does not think to look, no amount of model capability compensates. Design tools that make observation cheap and informative (read the file, list the directory, screenshot the screen), and expect — even encourage — the agent to spend most of its calls looking before it acts.

### 3. High-value tasks with low error costs

Agents excel where the work is complex and knowledge-intensive but mistakes are survivable. Writing code is the archetype: it demands real expertise, yet errors are caught by tests, review, and version control before they can do damage. QA testing in a disposable container is similar. The inverse — high-stakes decisions where an error carries serious economic or safety consequences — is where agents should not operate autonomously, however capable they seem. Before deploying an agent, price its errors honestly: what happens when it is wrong, who notices, and how expensive is recovery? If those answers are uncomfortable, add human gates or choose a different task.

### 4. Continuous evaluation

The only reliable way to build an effective agent is to test it rigorously and repeatedly. Define evaluation criteria that reflect real scenarios, run the agent against them, and treat failures as design feedback about prompts, tool descriptions, and toolsets — the three levers you actually control. Evaluation is not a pre-launch checkbox; models, tools, and environments all change, and an agent that was reliable last quarter can drift. The feedback loop of measure, diagnose, adjust, and re-measure is what separates a demo from a dependable system.

## Putting it together

CLD Code and computer use work well not because of any single trick, but because they are built around these principles: few and focused tools, relentless context gathering, tasks chosen for high value and low error cost, and — behind the scenes — continuous evaluation of exactly the behaviors this course demonstrated. When you build agents of your own, whether on Bedrock with hand-written tools, MCP servers, or a computer-use environment, designing for those four qualities is the difference between an agent that impresses in a demo and one you can trust in production.

## Key takeaways

- Effective agents observe first and act second; most tool calls gather context.
- CLD Code and computer use share tool-loop execution, live context gathering, focused toolsets, and low error costs.
- Keep toolsets small and loops bounded by success criteria, errors, and iteration limits.
- Context quality bounds agent performance; make observation cheap.
- Choose high-value tasks where errors are survivable; gate or avoid high-stakes autonomy.
- Evaluate continuously against real scenarios, and iterate on prompts and tool descriptions.

---

**Module complete.** You have finished Module 11: CLD with Amazon Bedrock — from accessing the API through tool use, RAG, MCP, CLD Code, and computer use, to the design qualities of effective agents.

**Previous:** [Lesson 64: How computer use works](../64-how-computer-use-works/README.md) · [Back to module overview](../../README.md)
