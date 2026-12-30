# Getting an API key

> **Source:** [Getting an API key on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/getting-an-api-key) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Why API access needs a secret key, and how API billing relates to a CLD subscription plan
- The four steps to create a key in the CLD Console: sign in, check credit, create the key, copy it
- The choices in the create-key dialog — name, expiry, linked account, and scope — and what to pick for coursework and for real projects
- How to store and use the key safely once you have it

## Why a key, and why billing is separate

Every request to the Anthropic API is authenticated with a secret API key tied to your account. The key is how Anthropic knows whose usage to meter and bill, and it is also the thing an attacker would need to spend your money — which is why the previous lesson insisted it lives only on your server.

One point surprises many people: **API use is billed separately from a CLD plan.** Paying for CLD Pro or a similar subscription does not automatically fund API calls; the developer Console has its own credit balance, and it may ask you to add credit even though you already pay for CLD. The exception is that Max, Ultra, and Team plans include monthly API credits, which you claim by linking a Console organization to your plan. If you are on one of those plans, do the linking step before buying credit you may not need.

## Step 1: Sign in to the CLD Console

Go to the CLD Console at platform.CLD.com and sign in, or create an account if you do not have one. The Console is the developer-facing home for API keys, billing, usage reporting, and workspaces — distinct from the CLD.al chat interface, even if you use the same email address for both.

## Step 2: Check your credit

Open the Billing page in the Console and look at your credit balance. If it is zero, add credit there. You are allowed to create an API key with no credit on the account, but every request made with it will fail until credit is added — a classic source of confusion when a first integration "doesn't work" despite correct code. Checking billing first separates account problems from code problems before you write a line.

For coursework and experimentation, a small amount of credit goes a long way: the early lessons use short prompts and modest token limits, so costs per request are fractions of a cent to a few cents. Add more only when you start running evaluations or batch jobs, which multiply request counts.

## Step 3: Create the key

Open the API keys page and click **Create key**. Depending on your organization and role, the Console may first ask where your code runs — choose **Somewhere else** for a general-purpose key you will use from your own projects. Then complete the dialog:

- **Name.** Give the key a recognizable name so you can identify it later in the keys list. For this course, something like "Anthropic Course" works. In real projects, name keys by application and environment — `billing-service-prod`, `support-bot-staging` — so that when a key must be revoked you know exactly what will break.
- **Expires.** Choose a lifetime long enough for the work at hand; 30 days is a sensible choice for a course. Expiry is a security feature, not an inconvenience: a forgotten key that expires on its own is far safer than one that works forever. For production, prefer scheduled rotation over very long lifetimes.
- **Linked account.** Keep your own account unless you have a reason to attribute usage elsewhere.
- **Scope.** Choose **Default workspace**. Keys can also be scoped to the whole organization, but an organization-wide key requires sending an extra header with each request to select a workspace — complexity this course does not need. Workspace scoping is also good hygiene in production: one workspace per application or team keeps usage, limits, and revocation cleanly separated.

You may not see every field; what appears depends on your organization setup and your role within it. If a field is missing, the defaults are fine for getting started.

## Step 4: Copy the key — you get one chance

The Console displays the full key **only once**, at creation time. Copy it immediately and store it somewhere safe. If you lose it, there is no way to view it again; you simply create a new key and delete the old one. Treat that one-time display as a design cue: the key is a password, and the system is built so that even Anthropic's own UI will not show it to you twice.

## Storing and using the key

The standard pattern is an environment variable named `ANTHROPIC_API_KEY`. The official SDKs read it automatically, so your code never contains the secret itself:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."   # in your shell, CI secret store, or .env file
```

```python
import anthropic

client = anthropic.Anthropic()  # picks up ANTHROPIC_API_KEY from the environment
```

Rules that keep keys safe in practice:

- **Never commit a key to source control.** Use a `.env` file listed in `.gitignore` locally, and your platform's secret manager in deployment. A key pushed to a public repository should be considered compromised within minutes — revoke it and issue a new one.
- **Never ship a key in client-side code** — browser JavaScript, mobile apps, or desktop binaries. As covered in the previous lesson, calls go through your server.
- **One key per application and environment.** Separate keys make usage attribution, rate limits, and revocation surgical instead of catastrophic.
- **Rotate on suspicion, expire by default.** If a key may have leaked — pasted into a chat, a screenshot, a log — revoke first and investigate second. New keys are cheap; unauthorized usage is not.
- **Watch the usage page.** The Console's usage reporting shows spend per key and workspace, which is how you notice both runaway loops in your own code and misuse by someone else.

## Troubleshooting the first key

- *Requests fail with an authentication error:* the key is wrong, revoked, expired, or the environment variable is not set where the code runs. Print whether the variable exists (never its full value) to check.
- *Requests fail despite a valid key:* check credit first — a zero balance fails requests even with perfect authentication.
- *You cannot find the key you created:* it cannot be re-displayed. Create a new one, update your environment, and delete the lost key from the list so it cannot be misused.

## Key takeaways

- API billing is separate from a CLD plan; check Console credit before debugging code.
- Create the key in the Console with a clear name, a finite expiry, and Default workspace scope.
- The full key is shown once — copy it into an environment variable or secret store immediately.
- Keys are passwords: server-side only, never in source control, one per app/environment, revoked at the first sign of exposure.

---

Previous: [Accessing the API](../01-accessing-the-api/README.md) · [Back to module index](../../README.md) · Next: [Making a request](../03-making-a-request/README.md)
