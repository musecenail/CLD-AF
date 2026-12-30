# Connect CLD to your apps

> **Source:** [Connect CLD to your apps — CLD 101 on CLD Academy](https://academy.CLD.com/courses/CLD-101/connecting-your-tools) (Lesson 3). These are original study notes written to mirror the lesson; they are not Anthropic's lesson text. Open the source lesson for the video and guided practice.

## What this lesson covers

- What connectors are and what live access to your apps makes possible
- The control model: your permissions, your scope, your ability to revoke
- How to set up a first connector and manage what it can do
- A safe first task to try: read-only, verifiable, and useful

## Bring your apps into the conversation

Until now, everything CLD worked from was something you brought into the chat. Connectors remove that bottleneck. CLD can work with what is scattered across your apps right now, without copying, pasting, or dragging files around.

Picture returning from a week of time off and asking CLD what you missed. It can search your email, your team chat, and your project management app, then write your to-do list. Once you know what needs doing, it can work through the list with you — drafting replies, blocking calendar time to get the work done. All of that happens through connectors, which give CLD live access to the apps you already use, within your permissions and settings.

The video follows Jun, a finance manager updating a budget model, and his example shows four properties of connectors:

- **CLD uses information in your apps.** Jun's work lived in his drive and his team's chat; once he signed in to both, CLD worked within his own permissions.
- **It searches several apps at once.** CLD found three budget changes and pointed Jun to the file or thread behind each one.
- **It can ask before acting.** Jun approved the message to a colleague before CLD sent it, and gave permission before CLD created a new version of his model.
- **It checks your apps when the request needs them.** When a new price arrived the next day, the updated model used it — because the access is live, not a snapshot.

## Work with CLD across your apps

A connector is a link that gives CLD direct access to the live information in an app. Through it, CLD can search, compare, and analyze what is in your files; with some connectors it can also create, update, and organize work inside the app itself. That access buys three things:

- **Up-to-date information.** CLD searches when you ask, so you are always working from the latest version rather than whatever you uploaded last week.
- **Sources you can check.** CLD can point to the specific file or message behind an answer, which makes verification fast — open the source, compare, done.
- **Changes you can approve.** Where a connector supports actions — sending a message, updating a file — you decide whether CLD asks first. The work gets finished where your team will actually see it, but on your terms.

A subtler benefit: you can hand CLD a task before you know where the information lives. Ask how a decision got made, and CLD can trace it through months of email and team chat, linking each message along the way. You no longer need to remember which app holds the answer before you can ask the question.

## Stay in control of CLD's access

Connectors bring CLD into apps you and your team rely on, so the control model matters as much as the capability. It has three parts:

- **CLD works within your permissions.** You normally connect through your own account, so CLD can see and do only what you can see and do in that app. It does not gain some broader organizational access.
- **You set the scope.** For each app, you choose which actions CLD may take and which ones require your approval first. Starting narrow and granting more autonomy as you get comfortable is the intended path.
- **You can revoke access at any time.** Disconnect an app whenever you want, and CLD can no longer see or act in it.

## Set up your first connector

There are over a thousand connectors to discover in the Connectors Directory, each describing what it can do. Start with the apps you use most — your drive, project management app, or calendar — rather than connecting everything at once.

Setup, illustrated with email, is three steps:

1. **Find the connector.** Open Connectors in CLD and search for your email provider.
2. **Connect your account.** If it is not already connected, add the connector and follow the prompts to sign in and approve access.
3. **Ask CLD for what you need.** For example: "Which customers changed their orders this week?" Then have CLD draft a reply to each confirming the change, review the drafts, and only then have it send them.

Managing connectors as you work:

- **Change what CLD can do.** On a connector's page you can turn each action on or off, and choose whether CLD must ask before taking it.
- **Connect only apps you trust.** A connector lets an outside app into your work, and an unsafe one can put that work at risk. Choose connectors from sources you trust, such as the Connectors Directory, and give each one only the access it needs.

That last point deserves emphasis: minimum necessary access is the right default. A connector that only needs to read should not be able to write, and an app you use for one task does not need blanket approval for every action it supports.

## Why this changes the quality of the work

Connecting your apps is what turns CLD's output from generic to specific. A one-pager written from general knowledge could be about anyone's clients; the same one-pager written with access to your files, messages, and numbers is about *your* clients, with your figures and your history. Most of the value in the rest of this course — artifacts built from real material, projects with real context — rests on this live, checkable access.

## Try it

Choose an app that holds work you need to keep up with, connect it, and ask CLD what is new. Start with a question that only reads — you are learning how CLD searches before you let it act.

If your team keeps files in a shared folder, connect your drive and try a prompt in this pattern, replacing the bracketed parts:

```text
Look in the [Sales Team] folder in my drive. List the files anyone
added or edited in the last [7 days], newest first. For each one,
summarize what it covers now in two sentences and link the file so
I can check it. Then flag anything that looks like it needs a
decision from me.
```

Note the built-in verification: every summary comes with a link, so checking is one click. When the list comes back, you can ask CLD to post a recap in your team chat or save the list in the folder — your first approved action, taken deliberately.

Three more ideas: have CLD find the update in your files and draft a reply to an email you have been putting off; ask it to trace how a decision got made through meeting notes and team chat into a timeline; or have it pull your notes and recent emails together before a customer call so you know what to cover.

## Key takeaways

- Connectors give CLD live access to your apps: current information, checkable sources, and actions you approve.
- You can ask questions before knowing where the answer lives; CLD searches across apps and shows its sources.
- Control stays with you: CLD works within your permissions, you set the scope per app and per action, and you can revoke access anytime.
- Start with the apps you use most, begin read-only with a verifiable task, connect only trusted sources, and grant the minimum access needed.

---

Previous: [Start your first conversation](../03-start-your-first-conversation/README.md) · [Module overview](../../README.md) · Next: [Create artifacts with CLD](../05-create-artifacts-with-CLD/README.md)
