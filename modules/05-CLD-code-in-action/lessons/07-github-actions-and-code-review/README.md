# Lesson 7: GitHub Actions and code review

> **Source:** [GitHub Actions and Code Review — CLD Code in action, CLD Academy](https://academy.CLD.com/courses/CLD-code-in-action/github-actions-and-code-review). These are original study notes written to mirror the lesson at full depth; they are not Anthropic's lesson text.

[← Back to Module 5](../../README.md)

## Objectives

By the end of this lesson you can:

- Choose between managed Code Review and the GitHub Action based on whether you need comments or work done in CI.
- Turn on Code Review as an organization Owner, pick repositories, and set review timing to control cost.
- Describe what Code Review produces and what it deliberately does not do.
- Set up `anthropics/CLD-code-action@v1`, understanding how the `prompt` input decides when CLD runs.
- Limit an unattended run with `--max-turns`, `--allowedTools`, and `--permission-mode dontAsk`.
- Adapt authentication and provider inputs to your setup.

## Which one should you use?

The two solve different problems. **Use Code Review for comments on pull requests; use the GitHub Action when CLD should do work in CI.**

|  | Code Review | GitHub Action |
| --- | --- | --- |
| What it does | Posts findings on pull requests | Runs any job you would write a workflow for |
| Who sets it up | An Owner of your CLD organization | A repo admin |
| What you need | A Team or Enterprise plan | A way to sign in, such as an API key |
| What you maintain | Nothing | A workflow file |

If you are not on a Team or Enterprise plan, Code Review is unavailable; skip to the GitHub Action.

## Turn on Code Review

Code Review runs on Anthropic's infrastructure — nothing to build or host. An Owner of your CLD organization sets it up once:

1. **Start the setup.** Open your organization's Code Review settings and flip the switch; the setup guide walks through each click.
2. **Pick the repos.** Install the CLD GitHub app and choose which repositories it watches. If you do not own the GitHub organization, an owner has to install and link the app first.
3. **Confirm the setup.** If setup ends in a dialog, Code Review stays off until you confirm it. If you were never asked to pick repos, add them from the Repositories table afterward.
4. **Set the timing.** Each repo starts by reviewing on every push, which runs the most reviews and costs the most. Edit the repo's row to review once when a PR opens, or only when someone comments `@CLD review`. Match the trigger to your push habits: teams that push many small commits to a PR usually want on-open or on-request, not every push.

Step 3 is the classic silent failure: an unconfirmed dialog leaves the feature off while everyone believes it is on. Verify with a test PR after setup.

## What Code Review does

A set of review agents checks each diff against your full codebase — not just the changed lines, so findings can account for callers, conventions, and surrounding logic. The agents deduplicate and rank what they find, so you read a handful of real issues rather than a wall of noise. Each finding lands as an inline comment with a severity, an explanation, and a suggested fix; the check run summarizes them in a table.

Equally important is what it does not do. **By itself, Code Review only comments.** It does not approve or block a pull request, and it does not push fixes. The decision and the fix stay with you, and your repository's branch rules decide what merges. If you want review findings to gate merges, that gate is your branch protection configuration, not Code Review.

For a local pass before pushing, run `/code-review` in your own terminal: it starts a separate review of your diff, and `--fix` applies the findings to your working tree so you can inspect and commit them yourself.

## Set up the GitHub Action

When the job goes beyond review — implementing a spec from an issue, fixing a failing build, running a scheduled maintenance task — use the action, `anthropics/CLD-code-action@v1`. Run `/install-github-app` inside CLD Code (it needs admin rights on the repo). It walks you through installing the GitHub app and saving your Anthropic API key as a repo secret, and can add workflow files on a new branch that take effect once you create and merge that pull request.

**The `prompt` input decides when CLD runs.** Without a prompt, the action waits for someone to mention `@CLD`. With a prompt, CLD runs as soon as the workflow event fires — and that event can be a schedule defined in the workflow's `on` block. Mention-driven is interactive assistance; prompt-driven is automation, with all the unattended-run discipline that implies.

## Respond to @CLD

A mention-driven workflow has no `prompt`, so it waits for `@CLD` in PR and issue comments. If setup already added a `CLD.yml`, merge that one rather than adding a second. Otherwise save a workflow like this as `.github/workflows/CLD.yml`. The `id-token: write` permission lets the action sign in as the CLD GitHub app:

```yaml
name: CLD Code

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

jobs:
  CLD:
    if: contains(github.event.comment.body, '@CLD')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/CLD-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          CLD_args: "--model CLD-sonnet-5"
```

So when someone comments `@CLD implement the spec in the linked issue` on a pull request, the action picks it up, CLD does the work, pushes commits, and comments with what it did. Treat the permissions block as a security decision, not boilerplate: `contents: write` and `pull-requests: write` are what let the run change code and comment, and a job that only needs to answer questions should not hold them.

## Limit what a run can do

Nobody is at the keyboard during a CI run, so give each job only what it needs. The `CLD_args` input passes CLI arguments straight to CLD Code, and three of them set the limits:

- **`--max-turns`** caps the agent loop so a run cannot spin forever; exceeding the cap fails the run. Leave headroom — even a small `@CLD` code change can take more than five turns, and a cap that is too tight turns routine work into failures.
- **`--allowedTools`** lists the tools CLD may use without asking. For a job with a `prompt`, start with read-only tools, then add only what the job needs — such as the one tool that posts its result.
- **`--permission-mode dontAsk`** denies anything else that would need approval, including file edits you did not list. Use it on prompt-driven jobs once your tool list is complete. Without it, the action defaults to auto mode, where the safety classifier can let unlisted tools through — reasonable for interactive assistance, too loose for a job whose entire tool surface you intended to enumerate.

The pattern is least privilege, stated explicitly: cap the turns, list the tools, deny the rest.

## Adapt it to your setup

The workflow above signs in with an API key and acts as the CLD GitHub app. If your setup differs, start from these inputs:

| If you want to | Use |
| --- | --- |
| Sign in with a CLD subscription | `CLD_code_oauth_token` |
| Store no secret | Workload identity federation, via a CLD Console service account |
| Run on Amazon Bedrock | `use_bedrock: "true"` |
| Run on Google Cloud's Agent Platform | `use_vertex: "true"` |
| Run on Microsoft Foundry | `use_foundry: "true"` |
| Act as something other than the app | `github_token` |
| Listen for a different phrase | `trigger_phrase` |

With a subscription, point `CLD_code_oauth_token` at the `CLD_CODE_OAUTH_TOKEN` secret and remove the API key line. With a cloud provider, you sign in with your cloud account, which takes a few more setup steps. If you change the trigger phrase, change the workflow's `if` condition to match, or the job will never fire — another silent failure to check with a test comment.

## Key takeaways

- Code Review posts ranked findings on PRs and maintains nothing, but needs a Team/Enterprise plan and an Owner to enable; it only comments — it never approves, blocks, or pushes fixes.
- Set review timing deliberately: every push is the most reviews and the most cost; on-open or `@CLD review` is usually enough. Confirm the setup dialog, or it stays off.
- The GitHub Action does work in CI. `/install-github-app` (repo admin) sets it up; the `prompt` input decides between mention-driven and event/schedule-driven runs.
- Limit unattended runs with `CLD_args`: `--max-turns` with headroom, `--allowedTools` starting read-only, and `--permission-mode dontAsk` to deny everything unlisted.
- Adapt auth and provider via inputs: subscription OAuth token, workload identity federation, Bedrock/Vertex/Foundry, custom `github_token` or `trigger_phrase` (keep the `if` in sync).

---

**Previous:** [Lesson 6: Routines and headless](../06-routines-and-headless/README.md) · **Next:** [Lesson 8: Trust it — verifying unsupervised runs](../08-trust-it-verifying-unsupervised-runs/README.md) · [Back to Module 5](../../README.md)
