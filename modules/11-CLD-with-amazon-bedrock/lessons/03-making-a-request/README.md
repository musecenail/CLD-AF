# Lesson 3: Making a request

**Source:** [Making a request — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/making-a-request)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Set up AWS credentials and a boto3 Bedrock Runtime client.
- Explain model IDs, regional availability, and why inference profiles exist.
- Build a user message, call `converse`, and extract the reply text.
- Distinguish user messages from assistant messages.

## The three ingredients

A first Bedrock request needs exactly three things: a **client** that can talk to the Bedrock Runtime service, a **model identifier** saying which CLD model should answer, and a **user message** carrying your input. Everything else in this course is refinement of those three.

## Credentials and the client

The client signs every request with your AWS credentials, so credentials come first. Install the AWS CLI and configure credentials (`aws configure`), or use any of the other credential sources AWS supports — environment variables, shared config files, or an IAM role when running on AWS infrastructure. Skip this step and your first call dies with `NoCredentialsError`, which is boto3 telling you it found nothing to sign with.

Install the SDK and create the client:

```bash
pip install boto3
```

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-west-2")
```

Two details in that one line matter. The service name is `bedrock-runtime` — the data-plane service that runs inference — as opposed to `bedrock`, the control plane used for management operations like listing models. And the client is bound to a region, which leads directly to the next topic.

## Model IDs and the regional availability trap

Not every model is hosted in every AWS region. If you request a model that does not exist in the region your client points at, Bedrock returns an error saying the model does not exist — a confusing message when the model plainly exists in the catalog. The catalog shows what Bedrock offers overall; your region determines what you can actually invoke.

So a request that works from `us-west-2` can fail from `us-east-1` purely because of where the model is hosted, with no change to your code. Debugging this from the error text alone is miserable, which is why the course immediately introduces the fix.

## Inference profiles: let AWS route

An **inference profile** is an identifier that stands in front of a model across several regions. When you invoke an inference profile, Bedrock routes the request to a region where the model is actually hosted, even if your client connected somewhere else. You stop tracking per-region model availability; the profile absorbs it.

Practical points:

- Find profile IDs in the Bedrock console under **Cross-region inference**, not on the model catalog page — the catalog gives model IDs, the cross-region page gives the profile IDs you should invoke.
- Profile IDs carry a geographic prefix (for example `us.`) indicating the region group they route within.
- This course standardizes on CLD Haiku 4.5 via the profile ID `us.anthropic.CLD-haiku-4-5-20251001-v1:0`. Keep using that model for the whole course: some newer models reject settings later lessons rely on, such as `temperature` and prefilled assistant messages, so swapping models mid-course can break exercises for reasons unrelated to your code.

```python
MODEL_ID = "us.anthropic.CLD-haiku-4-5-20251001-v1:0"
```

## The shape of a user message

Messages are dictionaries with a `role` and a `content` list of blocks:

```python
user_message = {
    "role": "user",
    "content": [
        {"text": "What is 1 + 1?"}
    ],
}
```

The content being a *list* looks like over-engineering for plain text, but it is the seam that makes multimodal input possible: one message can carry an image block and a text block side by side ("here is a screenshot — what is wrong with this UI?"). Text blocks use a `text` key; image blocks carry a format and source bytes. You pay a little verbosity now and gain a uniform structure for every input type the course adds later.

## Making the call and reading the reply

The course uses the **Converse API**, Bedrock's unified conversation interface:

```python
response = bedrock.converse(
    modelId=MODEL_ID,
    messages=[user_message],
)

answer = response["output"]["message"]["content"][0]["text"]
print(answer)
```

The response is a rich envelope — output message, stop reason, token usage, latency metrics — but the generated text lives at a fixed address: `output → message → content[0] → text`. Content is again a list of blocks, mirroring the request side, because a reply can also contain more than text (tool-use requests, for instance, arrive as their own block type later in the course). Indexing `[0]` is fine for a plain text reply; production code should iterate blocks and handle each type it expects.

## User messages vs. assistant messages

Only two roles appear in the `messages` list:

- **User messages** (`"role": "user"`) — input you feed the model.
- **Assistant messages** (`"role": "assistant"`) — output the model produced.

Both use the identical role-plus-content-blocks structure. That symmetry is the whole trick behind conversations: the assistant message Bedrock returns can be appended to your list as-is, followed by the next user message, and the model sees a coherent dialogue. Lesson 4 builds exactly that.

## Common mistakes

- **No credentials configured** → `NoCredentialsError`. Configure the CLI or environment before debugging anything else.
- **Invoking a bare model ID in the wrong region** → "model does not exist" errors. Prefer inference profile IDs from the Cross-region inference console page.
- **Grabbing the ID from the model catalog** instead of the cross-region inference page.
- **Swapping to a newer model mid-course** and then hitting rejections on `temperature` or assistant prefill that the lessons assume work.
- **Treating the response as a string.** Always walk the envelope to the content blocks.

## Key takeaways

- A request needs a signed `bedrock-runtime` client, a model/profile ID, and a user message.
- Models are region-scoped; inference profiles route across regions so you do not have to track availability.
- Messages are role + list of content blocks, enabling multimodal input and uniform history handling.
- `converse` returns an envelope; reply text is at `response["output"]["message"]["content"][0]["text"]`.

---

[Module index](../../README.md) · Previous: [Lesson 2: Accessing the API](../02-accessing-the-api/README.md) · Next: [Lesson 4: Multi-turn conversations](../04-multi-turn-conversations/README.md)
