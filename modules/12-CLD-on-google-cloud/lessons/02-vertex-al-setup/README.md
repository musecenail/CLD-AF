# Lesson 2: Vertex Al Setup

> **Source:** [Vertex Al Setup — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/vertex-al-setup)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Enable an Anthropic CLD model for your Google Cloud project in Vertex Al Model Garden.
- Install and authenticate the `gcloud` CLI.
- Set your active project and create Application Default Credentials (ADC) that SDKs pick up automatically.
- Explain the difference between `gcloud auth login` and `gcloud auth application-default login`, and why both appear in setup.
- Recognize the common setup failures — model not enabled, wrong project, missing credentials — from their symptoms.

## What "setup" means on Vertex

Calling CLD through Vertex Al is not like calling the Anthropic API with an API key. There is no key to paste into your code. Instead, three things must be true before your first request succeeds:

1. **The model is enabled** for your Google Cloud project. CLD models are partner models in Vertex Al Model Garden, and access is granted per project (and effectively per region, since availability and quota are regional).
2. **Your environment has credentials** that Google Cloud accepts — locally, these come from the `gcloud` CLI; in production, from a service account attached to your workload.
3. **Your code names the project and region** where the model is enabled, so Vertex knows where to route the request and bill it.

The lesson walks through the first two; the third shows up in the next lesson's code.

## Step 1: Find the model in Model Garden

Open the Vertex Al console at `console.cloud.google.com/vertex-al/dashboard`, and in the left-hand navigation choose **Model Garden**. Model Garden is Google's catalog of first-party and partner models available on Vertex. Use the "Search models" box to search for **Anthropic**, then click the specific CLD model you intend to use.

Two practical notes. First, make sure you are in the correct Google Cloud project before you start — the project selector at the top of the console determines where access is granted, and enabling a model in the wrong project is a classic cause of "it worked in the console but my code gets permission errors." Second, model availability varies by region; if you plan to call from a particular region (for latency or data-residency reasons), confirm the model is offered there.

## Step 2: Enable the model

On the model's information page, click **Enable** if the button is present. Enabling accepts the partner model's terms for your project and makes the model callable. If there is no Enable button, access is already in place for that project — either someone enabled it earlier, or the model does not require an explicit enable step.

Enabling is a one-time, per-project action. It does not deploy anything or start billing; you pay per token when you actually make requests, through your project's billing account. If your organization restricts who can enable partner models, you may need a project owner or an admin with the relevant IAM permissions to do this step — a permission error here is an IAM issue, not a model issue.

## Step 3: Install the gcloud CLI

If the `gcloud` command-line tool is not already on your machine, install it following Google's instructions at `cloud.google.com/sdk/docs/install`. The CLI is how you authenticate locally, set your default project, and create the credential file that SDKs look for. Verify the install with:

```bash
gcloud --version
```

## Step 4: Log in, set the project, and create application-default credentials

Initialize and log in:

```bash
gcloud init
gcloud auth login
```

`gcloud init` walks through initial configuration (account and project selection); `gcloud auth login` authenticates the CLI itself as your Google account, so `gcloud` commands run with your identity.

Then set the project and — the step people most often miss — log in for Application Default Credentials:

```bash
gcloud config set project YOUR_PROJECT_ID
gcloud auth application-default login
```

These two logins do different jobs:

- `gcloud auth login` credentials are for the **CLI**. They authorize `gcloud` commands.
- `gcloud auth application-default login` writes a credential file (under your user config directory) that **client libraries and SDKs** discover automatically through the ADC lookup chain. The Anthropic SDK's Vertex client uses exactly this mechanism: when your code creates the client without explicit credentials, the SDK finds the ADC file, exchanges it for an access token, and signs requests as you.

That is the whole trick of the lesson's final line: once ADC exists, the Anthropic SDK authenticates to Vertex with no credential code in your application. Your code supplies only the project ID and region.

## Local development vs. production credentials

ADC from your personal login is right for development. In production, the same ADC lookup chain resolves differently: a workload running on Google Cloud (Cloud Run, GKE, Compute Engine) uses the **service account** attached to it, and the SDK picks those credentials up from the environment with no code change. The design principle carries over from Lesson 1: credentials live in the server environment, never in client code and never hard-coded in source. Give the production service account only the permissions it needs to call Vertex models — least privilege matters because those credentials can spend money.

## Troubleshooting the usual failures

- **Permission denied / model not found when calling:** the model may not be enabled in the project your code names, or you enabled it in a different project than the one set in `gcloud config` and your code. Check all three places agree.
- **"Could not automatically determine credentials":** ADC is missing — run `gcloud auth application-default login` (the CLI login alone is not enough).
- **Region errors:** the model is not available in the region your client specifies, or quota there is zero. Pick a region where the model is offered and where your project has quota.
- **Billing errors:** Vertex requires an active billing account on the project, even though enabling the model itself is free.

## Key takeaways

- Three prerequisites: model enabled in Model Garden for your project, credentials in the environment, and project + region named in code.
- Enable is per project; no Enable button means access already exists.
- `gcloud auth login` authenticates the CLI; `gcloud auth application-default login` creates the credentials SDKs actually use.
- The Anthropic SDK finds ADC automatically — no API key, no credential code.
- In production, ADC resolves to the workload's service account; keep its permissions minimal.

---

**Previous:** [Lesson 1: Accessing the API](../01-accessing-the-api/README.md) · **Next:** [Lesson 3: Making a request](../03-making-a-request/README.md) · [Back to Module 12 index](../../README.md)
