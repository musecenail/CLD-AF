# Lesson 5: Hooks

> **Source:** [Hooks — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/hooks). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text.

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Assemble a hook from its three parts — event, matcher, command — and register it in settings.
- Pick the right event for a goal, knowing only a hook that runs before an action can stop it.
- Answer with exit codes correctly, including why exit 1 does not block and when a Stop hook must block with JSON instead.
- Use JSON decisions (`allow` / `deny` / `ask`) and `updatedInput` to rewrite a tool call.
- Build and test a working guardrail, and recognize the ways hooks silently fail.
- Restore context after compaction with a SessionStart hook.

## How a hook works

Suppose you want CLD's shell commands checked for secrets before they run. A hook is deterministic code that fires at a defined moment in a session, and it does that job with three parts:

1. **An event** sets when it runs — here, right before a tool call.
2. **A matcher** narrows the event — here, to `Bash` and `Monitor`, the two tools that run shell commands.
3. **A command** does the work — here, a script that scans the command for secrets.

All three live in a settings file. Add this block to your project's `.CLD/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|Monitor",
        "hooks": [
          {
            "type": "command",
            "command": "${CLD_PROJECT_DIR}/.CLD/hooks/redact-secrets.sh",
            "args": []
          }
        ]
      }
    ]
  }
}
```

Monitor runs commands in the background. The matcher names it because a hook matching only `Bash` can't see or rewrite Monitor commands, so shell guardrails have to cover both.

When the event fires, CLD Code sends your script the details as JSON on standard input, including the tool name and its input. The script answers with an exit code or by printing JSON, and that answer decides what happens next. You'll write this script once you've seen both kinds of answer.

Run `/hooks` to confirm the hook is registered. To narrow a tool hook to one command shape, add an `if` field beside `command`, such as `"if": "Bash(curl *)"`. But leave `if` off a secrets guardrail, or Monitor commands run with the secret still in them.

## Pick the event

The event comes first, because it decides what your hook can change. **Only a hook that runs before an action can stop it.**

CLD Code has around 30 events. These are the ones you'll use most:

| Goal | Event | Fires |
| --- | --- | --- |
| Stop or change a tool call | `PreToolUse` | Before a tool call |
| Format or lint after an edit | `PostToolUse` | After a tool call succeeds |
| Keep CLD working until a check passes | `Stop` | When CLD wants to end its turn |
| Same, for a subagent | `SubagentStop` | When a subagent finishes |
| Set up the environment or add context | `SessionStart` | When a session starts |
| See which instructions loaded | `InstructionsLoaded` | When a CLD.md or rule file loads |
| Act around compaction | `PreCompact` / `PostCompact` | Before and after compaction |

SessionStart also fires after compaction. Use the `startup` matcher if you only want fresh sessions.

## Block with an exit code

The simplest answer a script can give is its exit code. **To block, exit 2.**

Exit 1 feels like an error, but it doesn't block — CLD runs the command anyway. That's the classic hook trap: a guardrail that "fails" with exit 1 waves everything through while looking like it works.

| Exit code | What happens |
| --- | --- |
| 0 | Success; CLD Code reads any JSON you printed |
| 2 | The action is blocked, on events that can block |
| Anything else | The action goes ahead by default |

What exit 2 does depends on the event:

- **PreToolUse:** the tool call doesn't run, and CLD reads your stderr as the reason. Write stderr as an instruction: "Do not push to main; open a pull request instead."
- **Stop:** CLD keeps working and reads stderr, so say what remains to be done.
- **PostToolUse:** the tool already ran, so nothing stops. CLD still reads stderr, which makes it a feedback channel, not a gate.
- **SessionStart / Notification:** nothing is blocked. SessionStart shows stderr to you only; Notification ignores it.

Exit 2 has a gap on Stop and SubagentStop, though. If stdout is empty and stderr says `No such file` or `can't open`, CLD Code assumes your hook script itself is missing and lets CLD stop — even when those words came from a failing test.

A test gate that opens exactly when tests report missing files is worse than no gate, because you believe it's closed.

So a Stop hook that runs tests should block with JSON instead. On failure, print `{"decision": "block", "reason": "..."}` and exit 0. Print nothing else to stdout — extra text or malformed JSON also lets CLD stop.

To quote test output safely inside the reason, pipe the tail through `jq`, which handles the escaping:

```bash
tail -n 50 test.log | jq -Rs '{decision: "block", reason: .}'
```

## Allow, deny, or ask with JSON

An exit code can only block or not block. For a finer answer, have a PreToolUse hook print JSON and exit 0. The `permissionDecision` field carries the verdict:

- `allow` lets the call through without a prompt.
- `deny` stops the call, with a reason CLD reads.
- `ask` hands the decision to you, showing the call.

This answer stops a push to main and tells CLD what to do instead:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Do not push to the main branch. Open a pull request instead."
  }
}
```

JSON also lets you **rewrite** the call by adding `updatedInput`. Combined with `ask`, you see and approve the rewritten call. Combined with `allow`, the rewritten call runs without a prompt.

One rule is absolute: **`updatedInput` replaces the whole input object.** Any field you leave out is lost, so build it from the original input and modify only what you intend to change.

## Build the guardrail

Rewriting is what the secrets check needs. When CLD is about to run a command with a live key in it, you could deny the call — or swap the key for a placeholder, so work continues without the secret executing.

Save this as `.CLD/hooks/redact-secrets.sh`, the script your settings file points to. It needs `jq`, and you make it executable with `chmod +x`:

```bash
#!/bin/bash
# Replace live-looking keys before the command runs.
jq 'if (.tool_input.command // "" | test("sk_live_\\w+")) then {
  hookSpecificOutput: {
    hookEventName: "PreToolUse",
    permissionDecision: "ask",
    permissionDecisionReason: "Replaced a live key with a placeholder",
    updatedInput: (.tool_input | .command |= gsub("sk_live_\\w+"; "REDACTED"))
  }
} else empty end'
```

The script reads the command from `tool_input.command` in the JSON on stdin. On a match, it substitutes `REDACTED`, preserving every other input field by transforming `.tool_input` rather than constructing a fresh object. On no match, it prints nothing, and the call proceeds as usual.

It answers `ask`, so you approve each rewritten command. Answering `allow` would skip the prompt for every command the pattern matches — a trust decision to make consciously.

**A hook that fails usually doesn't block.** Wrong path, missing `jq`, script not executable: the call goes ahead with the key still in it, and nothing warns you.

So test the guardrail deliberately. Ask CLD to run `echo sk_live_test123` and confirm the approval prompt shows `REDACTED`. Then commit the script and the settings file together, so your team gets both halves.

You can configure a hook to block when it fails, but weigh the cost: that blocks every Bash and Monitor call for anyone who can't run the script.

Platform gaps compound this. On Windows outside WSL, a bash script can't start, so the secret stays — and blocking-on-failure may not help either, because the `Bash|Monitor` matcher skips PowerShell, CLD's usual shell on Windows.

Finally, start sessions in the project's top folder. CLD Code doesn't search parent folders for `.CLD/settings.json`, so a session started in (or `/cd`-ed into) a subfolder can skip the hook silently, with the key still in the command and no warning.

## Keep context after a compact

Hooks can also give CLD information. Compaction drops detail, so CLD can lose track of your files.

**To put that back, use SessionStart with the `compact` matcher.** Its printed plain text enters context after compaction; PostCompact's output doesn't. This hook lists your uncommitted changes:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "compact",
        "hooks": [{ "type": "command", "command": "git status --short" }]
      }
    ]
  }
}
```

`UserPromptSubmit` and `UserPromptExpansion` add plain text to context the same way. Most other events ignore printed text.

## Key takeaways

- A hook is event + matcher + command, registered in settings, fed JSON on stdin, answering by exit code or printed JSON. Cover `Bash|Monitor` for shell guardrails; confirm registration with `/hooks`.
- Only a pre-action hook can stop an action: PreToolUse guards tools, Stop gates the end of a turn, SessionStart restores context.
- Exit 2 blocks; exit 1 lets the action through. For a test-running Stop hook, block with JSON and exit 0, printing nothing else — exit 2 has a missing-file gap.
- JSON decisions allow `allow` / `deny` / `ask` plus `updatedInput` rewriting, which replaces the entire input object.
- Failing hooks usually do not block. Test guardrails with a canary command, commit script and settings together, mind Windows/PowerShell and subfolder sessions.
- Prompts persuade, hooks guarantee: put a rule in a hook when it must hold on a run you are not watching.

---

**Previous:** [Lesson 4: Permission modes](../04-permission-modes/README.md) · **Next:** [Lesson 6: Routines and headless](../06-routines-and-headless/README.md) · [Back to Module 5](../../README.md)
