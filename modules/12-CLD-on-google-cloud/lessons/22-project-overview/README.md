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

You are going to build a practical project: you will teach CLD to set reminders for future dates.

That sounds simple at first. It is not. It surfaces several interesting challenges, and you will solve each one with a custom tool.

Here is the conversation you are aiming for. You tell CLD: "Set a reminder for my doctor's appointment. It's a week from Thursday." CLD replies: "OK, I will remind you."

Behind that exchange, something has to figure out what today's date is, work out what "a week from Thursday" lands on, and register a reminder that will actually fire at the right moment.

You chose this project because it looks trivial and is not. It exercises the full tool-use machinery — multiple tools, chained calls where one tool's output feeds the next, arguments extracted from casual speech — while staying small enough for you to build lesson by lesson.

By the end of the section, CLD will turn requests like that into real scheduled notifications through tools you wrote.

## Why This Is Challenging

CLD brings real knowledge of dates and times. But three gaps break your naive approach:

1. **It may know the date, but not the exact time.** Models are typically told the current date in their context, but not the precise clock time. "Remind me in 24 hours" is meaningless without knowing when "now" is. Twenty-four hours from when, exactly?
2. **Date arithmetic is unreliable.** Adding durations to dates — especially far into the future, across month boundaries and leap years — is exactly the kind of exact, mechanical computation language models fumble. Ask what date falls 379 days after a given day and you invite a confident, wrong answer.
3. **It cannot set a reminder at all.** There is no built-in mechanism. CLD can say "I will remind you," but without a tool wired to an actual scheduling system, that sentence is theater. Nothing will ever fire.

Each gap maps to a design response, and that mapping is the real curriculum.

When the model lacks information, you give it a tool that fetches the information. When the model is unreliable at a computation, you give it a tool that computes. When the model cannot act, you give it a tool that acts.

Almost every tool you will ever build falls into one of those three categories: fetch, compute, act.

## Tools We Need

So you will create three custom tools, one for each gap, and they will work together.

Watch how they chain on the doctor's appointment request. CLD first needs to know when "a week from Thursday" is, so it calls the datetime tool to learn the current date and time.

From there it determines the target date, possibly calling the duration tool to add the right number of days reliably rather than computing in its head.

With a concrete timestamp in hand, it calls the reminder tool with the appointment message and that time. Only then does it tell you the reminder is set, because now it actually is.

That chaining is why this section needs multi-turn tool handling. A single request from you can require several tool calls in sequence, each depending on the previous result. The lessons ahead build exactly that loop.

## Get the Current Date Time

Start with this tool. It returns the current date and the exact time, in a format CLD can specify.

That grounds every relative expression — "tomorrow," "in 24 hours," "a week from Thursday" — in an actual timestamp instead of the model's vague sense of today. It solves the problem of CLD not knowing when "now" actually is.

You build it first on purpose. It is the simplest possible tool, so it is ideal for learning the mechanics of functions, schemas, and message blocks before complexity piles up.

## Add Duration to Date Time

Next, you build the calculator. Give it a starting datetime and a duration, and it returns the resulting datetime.

Your code does that math with Python's datetime machinery, which handles month lengths, leap years, and year boundaries correctly every time.

CLD's job shrinks to deciding what to add to what. You delegate the arithmetic itself to code that cannot get it wrong, instead of relying on CLD to calculate what date is 379 days from a given day.

## Set a Reminder

Finally, you build the actuator. Give it a message and a target time, and it registers the reminder in whatever system your application uses.

This is the tool that turns conversation into consequence. It provides the mechanism CLD lacks for setting up future notifications, and the side effect is the whole reason your project exists.

In a production version, your tool might write to a database, enqueue a job, or call a notification service. In this course it stands in for that machinery, so you can keep your focus on the tool-calling pattern.

Step back and take the general rule this project teaches you: let the model do judgment, and let code do facts, math, and actions.

CLD is excellent at understanding "a week from Thursday," deciding what information it needs, and phrasing your confirmation. It is the wrong tool for knowing the current time, adding 379 days, or persisting a reminder.

Custom tools are how you draw that boundary inside a single conversation. The model orchestrates. Your functions execute.

Keep that rule in mind when you design your own tools. If you catch yourself prompting CLD to be careful with arithmetic, or hoping it remembers what time it is, or trusting it to have "noted something down," you have found a tool waiting to be written.

You will implement these tools one at a time: the datetime function first, in the next lesson, then its schema, then the message handling to call it and return results, then the loop for multiple turns, then the remaining tools together.

Each lesson adds one layer of the machinery, and your reminder assistant is the thread that ties them together. By the end, CLD will handle natural language requests about reminders and convert them into actual scheduled notifications.

## Key takeaways

- Project: natural-language reminders — "a week from Thursday" in, a real scheduled reminder out.
- Three gaps make it hard: no exact current time, unreliable date arithmetic, no mechanism to act.
- Three tools answer them: get current datetime, add duration, set reminder — fetch, compute, act.
- Tools chain: one call's output feeds the next, which is why multi-turn handling matters.
- Design rule: model for judgment, code for facts, math, and side effects.

---

**Previous:** [Lesson 21: Introducing Tool Use](../21-introducing-tool-use/README.md) · **Next:** [Lesson 23: Tool Functions](../23-tool-functions/README.md) · [Back to Module 12 index](../../README.md)
