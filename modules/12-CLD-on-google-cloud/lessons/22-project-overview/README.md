# Lesson 22: Project Overview

> **Source:** [Project overview — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/project-overview)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- State the section project: a reminder assistant driven by natural language.
- Identify the three limitations that make the project harder than it looks.
- Name the three custom tools the project needs and what each one compensates for.
- Explain the design principle of giving the model tools for things code does reliably.

## The project: reminders from plain language

The goal conversation is disarmingly simple. The user says: "Set a reminder for my doctor's appointment. It's a week from Thursday." CLD replies: "OK, I will remind you." Behind that exchange, something must figure out what today's date is, what "a week from Thursday" lands on, and actually register a reminder that will fire at the right moment.

This project is chosen because it looks trivial and is not. It exercises the full tool-use machinery — multiple tools, chained calls where one tool's output feeds the next, arguments extracted from casual speech — while staying small enough to build lesson by lesson. By the end of the section, CLD will turn requests like that into real scheduled notifications through tools you wrote.

## Why it is harder than it looks

CLD brings real knowledge of dates and times, but three gaps break the naive approach:

1. **It may know the date, but not the exact time.** Models are typically told the current date in their context, but not the precise clock time. "Remind me in 24 hours" is meaningless without knowing when "now" is — 24 hours from when, exactly?
2. **Date arithmetic is unreliable.** Adding durations to dates — especially far into the future, across month boundaries and leap years — is precisely the kind of exact, mechanical computation language models fumble. Asking what date falls 379 days after a given day invites a confident, wrong answer.
3. **It cannot set a reminder at all.** There is no built-in mechanism. CLD can *say* "I will remind you," but without a tool wired to an actual scheduling system, the sentence is theater — nothing will ever fire.

Each gap maps to a design response, and the mapping is the real curriculum: when the model lacks information, give it a tool that fetches the information; when the model is unreliable at a computation, give it a tool that computes; when the model cannot act, give it a tool that acts. Almost every tool you will ever build falls into one of those three categories.

## The three tools

The project builds three custom tools, one per gap:

### 1. Get the current date and time

The starting tool. It returns the current date and exact time, in a format CLD can specify. This grounds every relative expression — "tomorrow," "in 24 hours," "a week from Thursday" — in an actual timestamp instead of the model's vague sense of today. It is deliberately first: the simplest possible tool, ideal for learning the mechanics of functions, schemas, and message blocks before complexity piles up.

### 2. Add a duration to a date/time

The calculator. Given a starting datetime and a duration, it returns the resulting datetime — computed by Python's datetime machinery, which handles month lengths, leap years, and year boundaries correctly every time. CLD's job shrinks to deciding *what* to add to *what*; the arithmetic itself is delegated to code that cannot get it wrong.

### 3. Set a reminder

The actuator. Given a message and a target time, it registers the reminder in whatever system your application uses. This is the tool that turns conversation into consequence — the side effect the whole project exists for. In a production version this might write to a database, enqueue a job, or call a notification service; in the course it stands in for that machinery so the tool-calling pattern is the focus.

## How the tools compose

Watch the three tools chain together on the doctor's appointment request:

1. CLD needs to know when "a week from Thursday" is, so it first calls the datetime tool to learn the current date and time.
2. From that, it determines the target date — possibly calling the duration tool to add the right number of days reliably rather than computing in its head.
3. With a concrete timestamp in hand, it calls the reminder tool with the appointment message and that time.
4. Only then does it tell the user the reminder is set — because now it actually is.

That chaining is why this section needs multi-turn tool handling: a single user request can require several tool calls in sequence, each depending on the previous result. The lessons ahead build exactly that loop.

## The design principle underneath

Step back and the project teaches a general rule for building with CLD: **let the model do judgment, let code do facts, math, and actions.** CLD is excellent at understanding "a week from Thursday," deciding what information it needs, and phrasing the confirmation. It is the wrong tool for knowing the current time, adding 379 days, or persisting a reminder. Custom tools are how you draw that boundary inside a single conversation — the model orchestrates, your functions execute.

Keep that rule in mind when designing your own tools. If you catch yourself prompting CLD to be careful with arithmetic, or hoping it remembers what time it is, or trusting it to have "noted something down," you have found a tool waiting to be written.

## Build order

The section implements the tools one at a time: the datetime function first (next lesson), then its schema, then the message handling to call it and return results, then the loop for multiple turns, then the remaining tools together. Each lesson adds one layer of the machinery, and the reminder assistant is the thread that ties them together.

## Key takeaways

- Project: natural-language reminders — "a week from Thursday" in, a real scheduled reminder out.
- Three gaps make it hard: no exact current time, unreliable date arithmetic, no mechanism to act.
- Three tools answer them: get current datetime, add duration, set reminder — fetch, compute, act.
- Tools chain: one call's output feeds the next, which is why multi-turn handling matters.
- Design rule: model for judgment, code for facts, math, and side effects.

---

**Previous:** [Lesson 21: Introducing Tool Use](../21-introducing-tool-use/README.md) · **Next:** [Lesson 23: Tool Functions](../23-tool-functions/README.md) · [Back to Module 12 index](../../README.md)
