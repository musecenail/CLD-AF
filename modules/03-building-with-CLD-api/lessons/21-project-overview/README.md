# Project Overview

> **Source:** [Project overview on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/project-overview) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Understand the reminder-setting project that runs through this section and the user experience it aims for.
- Identify the three distinct limitations that make a seemingly simple reminder request hard for CLD on its own.
- Map each limitation to a dedicated tool: getting the current date and time, adding a duration to a date and time, and setting a reminder.
- Explain why the tools are built one at a time, starting with the simplest.
- State the general principle the project illustrates: extend the model with tools where it has limits, rather than trying to prompt around those limits.

You're going to build something practical in this section: an assistant that can set reminders for future dates.

It sounds like a small feature. That's exactly why it works so well as a project. A request that looks trivial on the surface turns out to need several custom tools working together, and building them teaches you the whole tool-use pattern.

Picture the experience you want. A user types a plain-English request, something like asking to be reminded about a doctor's visit that falls a week from Thursday.

CLD replies with a short confirmation that the reminder is set. No form. No date picker. No special syntax for the user to learn.

That is the goal. Getting there means facing a few real limits in how CLD handles time, dates, and actions in the outside world.

## Why This Is Challenging

Start with what CLD already has. It generally knows the current date, so you're not starting from zero.

But a date alone won't run a reminder system. You need to solve three separate problems, and each one is different in kind.

**Limited time awareness.** Knowing today's date is not the same as knowing the exact time right now.

A reminder has to fire at a precise moment. To work out that moment, you first need a precise starting point.

Think about requests like "in an hour" or "tomorrow morning." If your starting point is fuzzy, every answer you build on it is fuzzy too.

You don't want CLD guessing at "now." You want it to ask for the current date and time exactly, whenever it needs it.

**Date calculation issues.** Now give CLD an exact starting point. It still has to do the arithmetic, and date arithmetic is where language models get shaky.

Adding days, weeks, or months sounds easy until you hit the traps. Months have different lengths. Weeks roll over. "A week from Thursday" means you first find a particular Thursday, then offset from it.

The further into the future you go, the more chances there are to slip. CLD might land on the right day often enough to look convincing, and still be wrong when it matters.

A reminder that fires on the wrong day isn't mostly correct. It's broken. You need that calculation done exactly, every time, by code.

**No reminder capability.** The third gap is the deepest. CLD has no built-in way to create a reminder at all.

Suppose it knew the exact time and calculated the target moment perfectly. Where would that answer go? There's no scheduler it can write to and no system it can instruct.

A cheerful "I'll remind you" with nothing behind it is an empty promise. You need a real mechanism in your application that records the reminder.

Notice what you've got here. One problem is missing information. One is unreliable computation. One is a missing ability to act.

That variety is the point. Tools aren't only for fetching data, the way a weather lookup might suggest. You also use them to hand precise work to code, and to give CLD a way to affect your systems.

Each limitation is a gap between what CLD does naturally and what your reminder feature needs. Tools are how you close those gaps.

## Tools We Need

You'll build three tools, and you'll match each one to a single problem. Keeping them separate keeps each one small and easy to reason about.

**Get the current date time.** This tool reads the clock and returns the current date and time precisely.

It's the simplest of the three, so it's where you'll start. You can learn the mechanics of tool functions, schemas, and message handling here without extra complexity in the way.

**Add duration to date time.** This tool takes a starting moment and an offset, and returns the resulting moment.

CLD supplies the start point and the duration it pulled from the user's words. Your code handles month lengths, week boundaries, and the rest of the calendar rules, and returns an exact answer.

**Set a reminder.** This tool takes the computed moment and records the reminder in your system.

This is the tool that turns a conversation into a real-world effect. Once it runs, CLD's confirmation to the user reflects something that actually happened.

Now put the three together and walk through that doctor's appointment request again.

First, CLD asks for the current date and time so it can anchor itself. Next, it works out what offset the user's phrasing implies and asks the duration tool to compute the target moment. Finally, it calls the reminder tool with that moment, and only then confirms.

See the division of labour. CLD contributes the language understanding: it parses "a week from Thursday" into an intent and an offset.

Your tools contribute precision and action. Neither side could do the whole job alone, and that's the normal shape of a good tool-using application.

You'll implement these tools one at a time, starting with the simplest. That ordering is deliberate, and it's worth copying in your own work.

Your first tool forces you to learn the full loop end to end. You write a function, describe it with a schema, send it with a request, read CLD's tool request out of its reply, run the function, and return the result.

Once you understand that loop with a trivial function, the next tools are mostly a known pattern repeated. The new wrinkle is CLD choosing among several tools and feeding one tool's output into the next.

Starting small also keeps your debugging honest. If a single clock-reading tool misbehaves, the fault is in the mechanics, and you can find it.

If you began with all three tools and a chained conversation, a failure could live in several places at once. You wouldn't yet have the mental model to localise it.

By the end of the section, CLD will handle requests like "remind me in a week" by combining the tools itself. It will calculate the exact time and set the reminder without you hard-coding the sequence.

That last part matters more than it might seem. Real applications rarely need exactly one external capability.

They need a handful of small, well-defined capabilities that the model composes as the situation demands. Learning to split a user goal into those capabilities is the core design skill here.

As you build, keep asking which parts belong to the model and which belong to code. Language understanding usually belongs to CLD. Exact values, exact arithmetic, and real actions usually belong to your tools.

That brings you to the principle underneath the whole project. When the model has a limitation, extend what it can do with tools instead of trying to prompt your way around the limit.

Prompting can coax, remind, and instruct. It cannot hand CLD information it doesn't have. It cannot make its arithmetic exact. It cannot grant it access to your systems.

Each of those needs a real mechanism behind it. A tool is that mechanism.

You'll find this generalises well beyond reminders. Watch for the moment you start writing ever-longer prompts to compensate for something CLD can't reliably do.

Maybe it needs to look something up. Maybe it needs to compute something exactly, remember something, or change something in your application.

That's your signal to stop and consider a tool instead. Split the goal apart, name the gaps, and build a small tool for each one.

The rest of this section shows you how. You start, sensibly, with the clock.

## Key takeaways

- The project is a reminder assistant: the user asks in natural language, such as for a reminder a week from Thursday, and CLD confirms once it is genuinely set.
- Three limitations block CLD unaided: it may know the date but not the exact time, its date arithmetic is unreliable especially far into the future, and it has no built-in mechanism to set a reminder.
- Each limitation gets its own tool: get the current date and time, add a duration to a date and time, and set a reminder.
- The limitations are of different kinds — missing information, unreliable computation, and missing ability to act — and tools address all three, not just data fetching.
- Tools are built one at a time, simplest first, so the full tool-calling loop is learned before the complexity of chaining several tools.
- The guiding principle: extend the model through tools where it has limits, instead of trying to work around those limits with prompting alone.

---

[← Previous: Introducing tool use](../20-introducing-tool-use/README.md) · [Back to module index](../../README.md) · [Next: Tool functions](../22-tool-functions/README.md)
