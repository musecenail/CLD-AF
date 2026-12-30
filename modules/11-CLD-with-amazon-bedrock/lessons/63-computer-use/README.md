# Lesson 63: Computer use

**Source:** [Computer use — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/computer-use)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- What computer use is: CLD operating a desktop environment directly
- The capabilities involved — screenshots, clicking, typing, navigating
- A worked example: automated QA testing of an autocomplete component, including a real bug found
- The structured process CLD follows when testing
- The isolated setup computer use requires, its residual risks, and best practices

## From describing to doing

Most of this course has CLD producing text or code that something else executes. **Computer use** removes that indirection: CLD interacts with a desktop environment the way a person would. It can:

- take **screenshots** to see what is on screen;
- **click** buttons, links, and other elements;
- **type** into forms and applications, including special keys;
- **navigate** between applications and browser tabs;
- follow **multi-step processes** that require visual feedback at each stage — act, look, decide, act again.

That perception–action loop is what distinguishes computer use from API tool use. There is no schema for "the button in the corner"; CLD must locate elements visually and verify outcomes from pixels. It is slower and less precise than a purpose-built API, but it works on *any* interface, including ones with no API at all. Quality-assurance testing is the flagship use case: exercising a user interface and confirming it behaves as expected is inherently visual work.

## Worked example: QA-testing an autocomplete

Suppose you have built a React component with `@` mention autocomplete — type `@`, pick a file or resource, and a mention chip lands in the text area. It looks fine in a quick manual check, but edge cases lurk. Instead of clicking through scenarios yourself, you give CLD with computer use a set of explicit test cases:

1. Typing "Did you read @" should display the autocomplete options.
2. Pressing Enter should add the highlighted mention to the text area.
3. After adding mentions, pressing backspace should show the autocomplete list **in the correct position**.

CLD works through them systematically — typing, pressing keys, screenshotting the result of each step. In the lesson's run, the first two cases pass. The third fails: after backspacing, the autocomplete dropdown renders at the top of the page instead of anchored near the cursor. That is precisely the class of bug manual testing misses — a visual positioning defect that only appears in a specific interaction sequence — and CLD's report documents it with the failing state captured.

## How the testing process runs

Given a testing task, CLD follows a recognizable structure:

1. Opens a browser and navigates to the application.
2. Executes each test case step by step, using keyboard and mouse actions.
3. Takes screenshots to verify visual behavior after actions.
4. Refreshes the page between tests so each case starts from a clean state.
5. Documents results case by case — what passed, what failed, with specifics.
6. Produces a summary report with actionable findings.

Two advantages compound here. Coverage: CLD will patiently run the tedious permutations a human tester skips. Consistency: the same cases can be re-run after every change, turning an ad-hoc manual check into a repeatable regression pass — including for visual behavior that unit tests cannot see.

## Setup and safety

Computer use runs in an **isolated environment**, and that isolation is not optional decoration. The typical setup is a Docker container running a desktop environment, with a browser CLD controls and a chat interface through which you give instructions. The container bounds the blast radius: CLD's clicks and keystrokes land inside a disposable machine, not on your workstation.

Isolation lowers risk; it does not eliminate it. CLD can sometimes follow instructions embedded in a webpage or image it encounters — prompt injection through the visual channel — so sensitive data and credentials should stay out of the container entirely, and the environment should have no access you would not grant a stranger. Anthropic publishes security considerations for computer use; read them before deploying it against anything real.

## Best practices

- **Be specific** about what to test or accomplish; vague goals produce wandering behavior.
- **State success criteria** for each task so pass/fail is decidable from screenshots.
- **Break complex workflows into smaller steps**, each verifiable on its own.
- **Always isolate** — container or VM, no sensitive data inside.
- **Review findings and verify important results manually**; treat CLD's report as evidence to check, not ground truth.

Computer use marks a genuine capability shift: from generating text *about* tasks to performing them in real interfaces. Used for QA, repetitive workflow automation, and exploring unfamiliar applications, it saves substantial time while producing documented, repeatable results — provided the isolation and review disciplines above are respected.

## Key takeaways

- Computer use lets CLD operate a desktop: screenshots, clicks, typing, navigation, in a perception–action loop.
- It works on any interface, API or not; QA testing is the flagship application.
- The autocomplete example shows it catching a visual positioning bug manual testing missed.
- Testing runs are structured: navigate, execute cases, screenshot, reset state, report.
- Always run it isolated, keep sensitive data out, and verify important findings yourself.

---

**Previous:** [Lesson 62: Automated debugging](../62-automated-debugging/README.md) · **Next:** [Lesson 64: How computer use works](../64-how-computer-use-works/README.md) · [Back to module overview](../../README.md)
