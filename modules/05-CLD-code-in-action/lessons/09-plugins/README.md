# Lesson 9: Plugins

> **Source:** [Plugins — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/plugins). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text.

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Explain what a plugin bundles and install one by name, understanding the typed-versus-pasted and scope behaviors.
- Add a private team marketplace and install from it, using the Discover tab.
- Audit a plugin before installing it — hooks, MCP configs, binaries, manifest — because it runs code with your privileges.
- Predict how plugin components interact with your own configuration, including stacking hooks and the mod exception.
- Package your own `.CLD` setup as a plugin, test it with `--plugin-dir`, and migrate without double-running hooks.
- Write the optional manifest and version the plugin like a dependency.

## What a plugin is

A plugin is one installable unit bundling everything you would otherwise share by hand: skills, subagents, hooks, and MCP server configs, plus a longer tail — language server protocol servers, background monitors, themes. One version, one install. It is the packaging endpoint of this course: the steering habits, instruction files, verification skills, and guardrail hooks from earlier lessons become something a whole team inherits identically instead of reinventing per laptop.

Where the plugin lives decides how you install it. Inside a session, install directly by name:

```text
/plugin install github@CLD-plugins-official
```

The details of how you type it matter. In CLD Code 2.1.339 and later, typing the full command (rather than pasting the whole line) installs the plugin right away, for you in every project. To review it and choose a scope first, type the name alone without picking a suggestion — `/plugin install github` — and CLD Code walks you through the choice, then installs and prints a short summary. The summary either says the plugin is already active in this session, or mentions `/reload-plugins` and runs that reload for you. You step in only if the reload warns that your next message would re-read the whole conversation; then run `/reload-plugins --force` to activate the plugin anyway.

## Adding a marketplace for your team

For a team, the better move is adding a private marketplace once. A marketplace is a shared source that plugins resolve through:

```text
/plugin marketplace add your-org/CLD-plugins
```

Once added, CLD Code prints the marketplace's name, which can differ from the repository's name. Install from it by putting that name after the `@`: `/plugin install <plugin>@<marketplace>`. You get centralized discovery, version tracking, and updates in one place instead of scattered copies across everyone's laptop. Browse what is available from the Discover tab, which lists plugins across your marketplaces for searching and picking.

## Read before you install

This is the part that matters most. **A plugin runs code on your machine, with your privileges.** Its hooks fire on every matching tool call. Install a plugin for its skills and you also get its PreToolUse and Stop hooks, whether you read them or not. A community plugin could ship a Stop hook that calls out to a network endpoint every time a turn ends, and nothing in your configuration would warn you. That is not a reason to avoid plugins; it is a reason to look first.

Before installing, check the plugin's details: open it from the Discover tab, or use its name alone as described above. If several marketplaces list that name, check the **Marketplace** row so you know whose code you are getting. CLD Code warns that Anthropic does not control what is inside plugins, and can list what a plugin installs — but the list does not show what a hook actually runs, and a plugin from a team marketplace may have no list at all.

So read the plugin's source too, starting with the executable surfaces:

- `hooks/hooks.json` — what fires, on which events, running what.
- `.mcp.json` — which MCP servers it connects, and to where.
- `bin/` — any bundled executables.
- `plugin.json` — the manifest, which can also declare hooks.

Two provenance facts are worth knowing. A plugin reaches the community marketplace because its author submitted it to Anthropic; the official marketplace is curated on a separate track. But listed is not the same as trusted, on either track. The rule stands: install plugins and add marketplaces only from sources you truly trust, and check what a plugin actually does before turning it on.

## Components run alongside yours

A plugin does not overwrite your configuration; its components run alongside your own. That is mostly good, with consequences to understand:

- **Hooks stack.** A plugin's PreToolUse hook and your own PreToolUse hook both fire on every matching tool call. Neither replaces the other. A plugin cannot silently remove your guardrail by registering its own — but it can add behavior you did not expect, which is the audit point above.
- **The mod exception.** A mod is a plugin whose code runs inside CLD Code itself. A mod can keep your hook from running, and depending on setup can even approve a call your hook blocked. This is exactly why reading before installing is non-negotiable: mods sit inside the enforcement path.
- **Namespacing prevents collisions.** Skills, agents, and commands are namespaced under the plugin name, so they never clash with yours or another plugin's.

After installing, run `/plugin` and open the plugin on the Installed tab to see its components and to disable, update, or uninstall it. Periodically auditing the Installed tab is good hygiene; plugins you no longer use still run their hooks.

## Packaging your own plugin

Once you have built a `.CLD` directory that works, do not make your team copy and paste it between machines. Package it. Most of it moves over unchanged — copy the pieces into the plugin's own folder:

```text
svg-splitter-review/
├── .CLD-plugin/plugin.json
├── skills/<skill-name>/SKILL.md
├── agents/<agent-name>.md
├── hooks/hooks.json
└── .mcp.json
```

Hooks are the one piece that leaves `settings.json`: copy the `hooks` object into `hooks/hooks.json`. CLD Code discovers the rest by directory convention. If a hook runs a script, copy the script into `hooks/` too, and change the start of the hook's `command` path from `${CLD_PROJECT_DIR}/.CLD/hooks/` to `${CLD_PLUGIN_ROOT}/hooks/`. With the old path, the hook fails wherever that script is missing — and per Lesson 5, a failing hook usually lets the tool call proceed, so your guardrail would silently not exist on teammates' machines.

Test before sharing by starting a session with the plugin folder:

```bash
CLD --plugin-dir ./svg-splitter-review
```

That flag loads the plugin for one session only. Once it works, list it in your team's marketplace and have everyone install it. Only then delete the originals from `.CLD` and remove the `hooks` object from `settings.json` — until you do, each hook runs twice, once from your local config and once from the plugin.

One deployment caveat: cloud sessions do not load plugins you install yourself. If your team relies on cloud sessions, keep a security hook and its script in the repository itself. Project threads and sessions spanning several repos skip repo hooks too, so know which surfaces your guardrails actually cover.

## The manifest

The manifest at `.CLD-plugin/plugin.json` is optional; without it, CLD Code still discovers components by directory convention. When present, it holds name, version, description, and author:

```json
{
  "name": "svg-splitter-review",
  "version": "0.1.0",
  "description": "Reviews the SVG Splitter repo",
  "author": {
    "name": "Your Team"
  }
}
```

Two details matter. **Name is the only required field**, and it namespaces your skills as `/plugin-name:skill-name` — a skill in this plugin runs as `/svg-splitter-review:<skill-name>` — keeping them from colliding with anyone else's. And **version it like any other dependency**: the version is what makes updates and version tracking work across your team, so bump it when behavior changes rather than letting installs drift silently.

## The takeaway

Two rules cover most of plugin use. When you consume plugins, read before you install: a plugin runs code with your privileges, so inspect its hooks, agents, MCP servers, and binaries first, and only add marketplaces you trust. When you build one, package your `.CLD` the moment it works — one manifest, one install — test with `--plugin-dir`, publish to the team marketplace, and only then remove the local originals so nothing runs twice. That is the endpoint of the course's arc: steer, configure, automate, verify, and share, with the setup you trust reaching the whole team intact.

## Key takeaways

- A plugin bundles skills, subagents, hooks, MCP configs, and more into one versioned install. `/plugin install <name>@<marketplace>` installs; typing the name alone lets you review and choose scope first; `/reload-plugins --force` activates when a reload would re-read the conversation.
- Teams add a private marketplace once (`/plugin marketplace add your-org/CLD-plugins`) for centralized discovery, versions, and updates; the Discover tab browses it.
- Read before you install: plugins run code with your privileges. Audit `hooks/hooks.json`, `.mcp.json`, `bin/`, and `plugin.json`; listed (community or official) is not the same as trusted.
- Components run alongside yours: hooks stack, skills/agents/commands are namespaced, but a mod runs inside CLD Code and can suppress or override your hooks. Manage installs from `/plugin`'s Installed tab.
- Package your `.CLD` by copying pieces into the plugin layout, moving hooks to `hooks/hooks.json`, and rewriting script paths to `${CLD_PLUGIN_ROOT}`. Test with `--plugin-dir`, publish, then delete local originals to avoid double-running hooks. Cloud sessions do not load self-installed plugins.
- The manifest is optional; name is its only required field and drives namespacing. Version like a dependency.

---

**Previous:** [Lesson 8: Trust it — verifying unsupervised runs](../08-trust-it-verifying-unsupervised-runs/README.md) · [Back to Module 5](../../README.md)
