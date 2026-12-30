# Getting an API key

> **Source:** [Getting an API key on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/getting-an-api-key) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Why API access needs a secret key, and how API billing relates to a CLD subscription plan
- The four steps to create a key in the CLD Console: sign in, check credit, create the key, copy it
- The choices in the create-key dialog — name, expiry, linked account, and scope — and what to pick for coursework and for real projects
- How to store and use the key safely once you have it

In the next lesson you'll send your first request to the Anthropic API, and for that you need a secret API key.

This lesson walks you through creating one. The key is how Anthropic knows whose usage to meter and bill — and it's exactly what an attacker would need to spend your money, which is why the previous lesson insisted it lives only on your server.

One thing catches people out: **API use is billed separately from a CLD plan.** Paying for CLD Pro or a similar subscription doesn't automatically fund API calls, so the Console may ask you to add credit even though you already pay for CLD.

There is an exception worth checking first. Max, Ultra, and Team plans include monthly API credits, which you claim by linking a Console organization to your plan. If you're on one of those, do the linking before you buy credit you may not need.

### Step One: Sign in to the CLD Console

Head to the CLD Console at platform.CLD.com and sign in, or create an account if you don't have one yet.

Think of the Console as the developer-facing home for API keys, billing, usage reporting, and workspaces. It's distinct from the CLD.al chat interface, even if you use the same email address for both.

### Step Two: Check your credit

Open the Billing page and look at your credit balance. If it's at zero, add some credit there.

You can create a key with no credit on the account, but every request made with it will fail until credit is added. That's a classic trap: a first integration that "doesn't work" despite perfectly correct code.

Checking billing first separates account problems from code problems before you write a line.

For coursework and experimentation, a small amount goes a long way. The early lessons use short prompts and modest token limits, so each request costs fractions of a cent to a few cents. Add more only when you reach evaluations or batch jobs, where request counts multiply.

### Step Three: Create a key

Open the API keys page and click **Create key**.

Depending on your organization and role, the Console may first ask where your code runs. Choose **Somewhere else** to get a general-purpose key you can use from your own projects. Then work through the dialog:

- **Name:** Pick something you'll recognize later in the keys list. "Anthropic Course" works well here. In real projects, name keys by application and environment — `billing-service-prod`, `support-bot-staging` — so that when a key must be revoked, you know exactly what will break.
- **Expires:** Choose a lifetime long enough for the work at hand; 30 days is a sensible choice for a course. Expiry is a security feature, not an inconvenience: a forgotten key that dies on its own is far safer than one that works forever. In production, prefer scheduled rotation over very long lifetimes.
- **Linked account:** Keep your own account, unless you have a reason to attribute usage elsewhere.
- **Scope:** Choose **Default workspace**. A key scoped to the whole organization needs an extra header on each request to select a workspace — complexity this course doesn't send. Workspace scoping is good hygiene in production, too: one workspace per application or team keeps usage, limits, and revocation cleanly separated.

You might not see every field; what appears depends on your organization setup and your role in it. If a field is missing, the defaults are fine for getting started.

### Step Four: Copy the key

The Console shows you the full key **only once**, at creation time. Copy it now and put it somewhere safe, because you'll use it in the next lesson.

If you lose it, there's no way to view it again — you simply create a new key and delete the old one. Treat that one-time display as a design cue: the key is a password, and the system is built so that even Anthropic's own interface won't show it to you twice.

## Storing and using the key

The standard pattern is an environment variable named `ANTHROPIC_API_KEY`. The official SDKs read it automatically, so the secret never appears in your code:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."   # in your shell, CI secret store, or .env file
```

```python
import anthropic

client = anthropic.Anthropic()  # picks up ANTHROPIC_API_KEY from the environment
```

A few rules keep keys safe in practice:

- **Never commit a key to source control.** Locally, use a `.env` file listed in `.gitignore`; in deployment, use your platform's secret manager. A key pushed to a public repository should be considered compromised within minutes — revoke it and issue a new one.
- **Never ship a key in client-side code** — browser JavaScript, mobile apps, or desktop binaries. As you saw in the previous lesson, calls go through your server.
- **Use one key per application and environment.** Separate keys make usage attribution, rate limits, and revocation surgical instead of catastrophic.
- **Rotate on suspicion, expire by default.** If a key may have leaked — pasted into a chat, a screenshot, a log — revoke first and investigate second. New keys are cheap; unauthorized usage is not.
- **Watch the usage page.** The Console's usage reporting shows spend per key and workspace, which is how you spot both runaway loops in your own code and misuse by someone else.

## Troubleshooting the first key

- *Requests fail with an authentication error:* the key is wrong, revoked, or expired, or the environment variable isn't set where your code runs. Print whether the variable exists — never its full value — to check.
- *Requests fail despite a valid key:* check your credit first. A zero balance fails requests even with perfect authentication.
- *You can't find the key you created:* it can't be re-displayed. Create a new one, update your environment, and delete the lost key from the list so it can't be misused.

## Key takeaways

- API billing is separate from a CLD plan; check Console credit before debugging code.
- Create the key in the Console with a clear name, a finite expiry, and Default workspace scope.
- The full key is shown once — copy it into an environment variable or secret store immediately.
- Keys are passwords: server-side only, never in source control, one per app/environment, revoked at the first sign of exposure.

---

Previous: [Accessing the API](../01-accessing-the-api/README.md) · [Back to module index](../../README.md) · Next: [Making a request](../03-making-a-request/README.md)
