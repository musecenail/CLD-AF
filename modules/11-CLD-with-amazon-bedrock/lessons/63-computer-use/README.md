# Lesson 63: Computer use

**Source:** [Computer use — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/computer-use)

> Original study notes written to mirror the source lesson's structure and coverage. This is not Anthropic's lesson text; take the free course on CLD Academy for the authoritative version.

## What this lesson covers

- What computer use is: CLD operating a desktop environment directly
- The capabilities involved — screenshots, clicking, typing, navigating
- A worked example: automated QA testing of an autocomplete component, including a real bug found
- The structured process CLD follows when testing
- The isolated setup computer use requires, its residual risks, and best practices

Computer use is a powerful feature that lets CLD interact directly with desktop environments, essentially giving it the ability to control a computer like a human would. This opens up entirely new possibilities for automation, testing, and complex workflows that go beyond simple text generation. Most of this course has CLD producing text or code that something else executes; computer use removes that indirection. The roadmap for this section is a demonstration first, then how computer use works underneath, then setting up a reference implementation.

## What Computer Use Can Do

Instead of just describing what to do or generating code, CLD can actually perform tasks by:

- Taking screenshots to see what's on screen
- Clicking buttons and links
- Typing text into forms and applications, including special keys
- Navigating between different applications and browser tabs
- Following multi-step processes that require visual feedback — act, look, decide, act again

That perception–action loop is what distinguishes computer use from API tool use. There's no schema for "the button in the corner"; CLD must locate elements visually and verify outcomes from pixels. It's slower and less precise than a purpose-built API, but it works on *any* interface, including ones with no API at all. This makes it particularly valuable for tasks like quality assurance testing, where you need to interact with a user interface and verify that everything works as expected — inherently visual work.

## Real-World Example: Automated QA Testing

Here's a practical scenario that shows the power of computer use. Imagine you've built a React component with an autocomplete feature — users can type `@` to mention files or resources, and a mention chip lands in the text area. The component seems to work fine at first glance, but you want to thoroughly test it for edge cases.

Rather than manually testing every scenario yourself, you can set up CLD with computer use to handle the QA process. You provide CLD with specific test cases to run:

1. Verify that typing "Did you read @" displays autocomplete options
2. Test that pressing Enter properly adds a mention to the text area
3. Check that pressing backspace after adding mentions shows the autocomplete list in the correct position

CLD will systematically work through each test case, taking screenshots, interacting with the interface, and documenting what happens. In this example, CLD discovered that while the first two tests passed, the third one failed — the autocomplete dropdown was appearing in the wrong location, at the top of the page instead of anchored near the cursor, when users pressed backspace. That's precisely the class of bug manual testing misses: a visual positioning defect that only appears in a specific interaction sequence, and CLD's report documents it with the failing state captured.

## How the Testing Process Works

When you give CLD a testing task, it follows a structured approach:

- Opens a browser and navigates to your application
- Executes each test case step by step, using keyboard and mouse actions
- Takes screenshots to verify visual behavior after actions
- Refreshes the page between tests to ensure clean state
- Documents results with specific details about what passed or failed
- Provides a summary report with actionable findings

The key advantage is that CLD can catch issues you might miss during manual testing, and it can run the same tests consistently every time you make changes to your code. Two advantages compound here: coverage — CLD will patiently run the tedious cases — and consistency, since the same steps run the same way on every pass.

## Setting Up Computer Use

Computer use runs in an isolated environment for security. The typical setup involves:

- A Docker container running a desktop environment
- A browser instance that CLD can control
- A chat interface where you give CLD instructions

The container lowers the risk to your data and system, but some risk remains. CLD sometimes follows instructions it finds in a webpage or image, so keep sensitive data out of the container, and never give it access to sensitive accounts. Read the security considerations in the platform documentation before you start.

## Best Practices for Computer Use

When working with computer use, keep these guidelines in mind:

- Be specific about what you want CLD to test or accomplish
- Provide clear success criteria for each task
- Break complex workflows into smaller, manageable steps
- Always run computer use in isolated environments
- Review CLD's findings and verify important results manually

Computer use represents a significant step forward in Al capabilities, moving from generating text about tasks to actually performing them. Whether you're doing QA testing, automating repetitive workflows, or exploring complex applications, it can save substantial time while providing consistent, documented results.

## Key takeaways

- Computer use lets CLD operate a desktop directly: screenshots, clicks, typing, navigation, in a perception–action loop.
- It works on any interface, including ones with no API, at the cost of speed and precision versus purpose-built tools.
- The QA example caught a real visual bug — autocomplete mispositioned after backspace — that manual testing had missed.
- Run it isolated in a container, keep sensitive data and accounts out, and verify important findings yourself.
- Specific instructions and clear success criteria make the difference between a useful run and a wandering one.

---

**Previous:** [Lesson 62: Automated debugging](../62-automated-debugging/README.md) · **Next:** [Lesson 64: How computer use works](../64-how-computer-use-works/README.md) · [Back to module overview](../../README.md)
