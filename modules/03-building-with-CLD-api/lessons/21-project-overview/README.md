# Project Overview

> **Source:** [Project overview on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/project-overview) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Understand the reminder-setting project that runs through this section and the user experience it aims for.
- Identify the three distinct limitations that make a seemingly simple reminder request hard for CLD on its own.
- Map each limitation to a dedicated tool: getting the current date and time, adding a duration to a date and time, and setting a reminder.
- Explain why the tools are built one at a time, starting with the simplest.
- State the general principle the project illustrates: extend the model with tools where it has limits, rather than trying to prompt around those limits.

## A simple request that is not simple

The project for this section is a reminder assistant. The target experience is conversational and effortless: the user says something like asking to be reminded about a doctor's appointment that falls a week from Thursday, and CLD replies confirming that the reminder is set. No forms, no date pickers, no rigid syntax — just natural language in, confirmation out.

That ease at the surface hides a surprising amount of machinery underneath. A phrase like "a week from Thursday" is effortless for a human because we silently resolve it against the current date, work out which Thursday is meant, add seven days, and then actually record the reminder somewhere it will fire. Each of those silent steps is a place where CLD, unaided, is weak or entirely unequipped. The project is chosen precisely because it exposes those weaknesses in a small, understandable setting, and because fixing them requires not one tool but several, working in combination. By the end, a single natural-language request will trigger a short chain of tool calls that together accomplish what no single step could.

This makes the project a good teaching vehicle for tool use in general. Real applications rarely need exactly one external capability; they need a handful of small, well-defined capabilities that the model composes as the situation demands. Learning to decompose a user goal into those capabilities — and to see which parts belong to the model and which belong to code — is the core design skill this section develops.

## The three problems

CLD is not starting from zero: it generally knows the current date. But three specific gaps stand between that partial awareness and a working reminder system.

**Limited time awareness.** Knowing the date is not the same as knowing the exact current time. A reminder needs a precise target moment, and computing that moment starts from knowing precisely where "now" is. If the model only has a coarse sense of the date, any relative request — in an hour, tomorrow morning, a week from Thursday at the appointment time — is built on a fuzzy foundation. The fix is to let CLD ask for the current date and time exactly, on demand, rather than relying on whatever approximate awareness it was given.

**Unreliable date arithmetic.** Even with an exact starting point, adding durations to dates is error-prone for a language model, and the errors grow as the target moves further into the future. Date arithmetic is full of traps: months have different lengths, weeks roll over, a phrase like "a week from Thursday" involves first finding a particular weekday and then offsetting from it. Humans reach for a calendar; a model doing this in its head is doing pattern-matching where exact computation is required. Occasionally it will land on the right answer, but "occasionally" is not good enough for a reminder that must fire on the correct day. The fix is to move the arithmetic into code, where it is exact every time, and let CLD request the computation instead of performing it.

**No mechanism to set a reminder.** The deepest gap is that CLD has no built-in way to create a reminder at all. Even if it knew the exact current time and computed the target moment perfectly, there is nowhere for that knowledge to go — no system it can write to, no scheduler it can instruct. Confirming "I will remind you" without an underlying mechanism would be an empty promise. The fix is a tool that actually records the reminder in your system, so the confirmation reflects a real action that was taken.

Notice that these are three different *kinds* of limitation. The first is missing information, the second is unreliable computation, and the third is a missing ability to act. Tool use addresses all three kinds, which is part of the point: tools are not only for fetching data, as the weather example might suggest. They are equally for delegating precise work to code and for giving the model hands to affect the outside world through your application.

## Three tools, one per gap

The project therefore builds three separate tools, each matched to one problem.

The first tool **gets the current date and time**. It is the simplest of the three — essentially, read the clock and format the result — which makes it the right place to learn the mechanics of tool functions, schemas, and message handling without extra complexity getting in the way.

The second tool **adds a duration to a date and time**. Given a starting moment and an offset, it returns the resulting moment, computed by code that handles month lengths, week boundaries, and similar calendar rules correctly. CLD supplies the starting point and the duration it extracted from the user's words; the tool supplies the exact answer.

The third tool **sets a reminder**. Given the computed moment (and presumably what the reminder is for), it records the reminder in the system. This is the tool that turns the whole conversation into a real-world effect.

With all three available, a request like the doctor's appointment example unfolds as a small collaboration. CLD first asks for the current date and time to anchor itself. It then works out, from the user's phrasing, what offset is needed and asks the duration tool to compute the target moment. Finally it calls the reminder tool with that moment, and only then confirms to the user. The model contributes the language understanding — parsing "a week from Thursday" into an intent and an offset — while the tools contribute precision and action. Neither side could do the whole job alone.

## Building one tool at a time

The tools are implemented incrementally, simplest first. This ordering is deliberate pedagogy, but it is also good engineering practice worth copying. The first tool forces you to learn the full loop end to end: write a function, describe it with a schema, send it with a request, read CLD's tool request out of a multi-block reply, execute the function, and return the result. Once that loop is understood with a trivial function, adding the second and third tools is mostly a matter of repeating a known pattern and then handling the new wrinkle of multiple tools in one conversation — CLD choosing among them, calling them in sequence, and feeding one's output into the next.

Starting small also keeps debugging honest. If something goes wrong with a single clock-reading tool, the fault is in the mechanics. If you began with all three tools and a chained conversation, a failure could live in any of several places and you would not yet have the mental model to localise it.

## The principle underneath

The project demonstrates a general principle for working with Al models: when the model has a limitation, extend its capabilities with tools rather than trying to work around the limitation inside the prompt. Prompting can coax, remind, and instruct, but it cannot give the model information it does not have, make its arithmetic exact, or grant it the ability to act on your systems. Each of those needs a real mechanism behind it.

That principle generalises well beyond reminders. Whenever you find yourself writing ever-longer prompts to compensate for something the model cannot reliably do — look something up, compute something exactly, remember something, change something — that is a signal to stop and consider a tool instead. Decompose the goal, identify the gaps, and build a small tool for each gap. The rest of this section shows how, starting with the clock.

## Key takeaways

- The project is a reminder assistant: the user asks in natural language, such as for a reminder a week from Thursday, and CLD confirms once it is genuinely set.
- Three limitations block CLD unaided: it may know the date but not the exact time, its date arithmetic is unreliable especially far into the future, and it has no built-in mechanism to set a reminder.
- Each limitation gets its own tool: get the current date and time, add a duration to a date and time, and set a reminder.
- The limitations are of different kinds — missing information, unreliable computation, and missing ability to act — and tools address all three, not just data fetching.
- Tools are built one at a time, simplest first, so the full tool-calling loop is learned before the complexity of chaining several tools.
- The guiding principle: extend the model through tools where it has limits, instead of trying to work around those limits with prompting alone.

---

[← Previous: Introducing tool use](../20-introducing-tool-use/README.md) · [Back to module index](../../README.md) · [Next: Tool functions](../22-tool-functions/README.md)
