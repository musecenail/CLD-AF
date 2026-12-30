# Lesson 3: Making a request

**Source:** [Making a request — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/making-a-request)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Set up AWS credentials and a boto3 Bedrock Runtime client.
- Explain model IDs, regional availability, and why inference profiles exist.
- Build a user message, call `converse`, and extract the reply text.
- Distinguish user messages from assistant messages.

In this lesson, you will make your first request to CLD on Amazon Bedrock. You will set up your credentials and client, choose a model identifier, and build a user message. You will then call the API and read the reply.

You need exactly three things for a first request: a **client** that can talk to the Bedrock Runtime service, a **model identifier** that says which CLD model should answer, and a **user message** that carries your input. Everything else in this course refines those three pieces.

## Setting Up the Bedrock Client

Your client signs every request with your AWS credentials, so you set up credentials first. Install the AWS CLI and configure credentials with `aws configure`. You can also use any other credential source AWS supports: environment variables, shared config files, or an IAM role when you run on AWS infrastructure.

If you skip this step, your first call fails with `NoCredentialsError`. That is boto3 telling you it found nothing to sign with. Configure the CLI or your environment before you debug anything else.

Next, install the SDK and create the client:

```bash
pip install boto3
```

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-west-2")
```

Two details in that one line matter. First, the service name is `bedrock-runtime`. That is the data-plane service that runs inference. It is different from `bedrock`, the control plane you use for management operations like listing models.

Second, your client is bound to a region. That leads directly to the next topic.

## Understanding Model IDs and Regional Availability

Not every model is hosted in every AWS region. If you request a model that does not exist in the region your client points at, Bedrock returns an error saying the model does not exist. That message is confusing, because the model plainly exists in the catalog.

Here is what is happening. The catalog shows what Bedrock offers overall. Your region determines what you can actually invoke.

So a request that works from `us-west-2` can fail from `us-east-1` only because of where the model is hosted. Your code does not change at all. Debugging that from the error text alone is painful, which is why you need the fix in the next section.

## Using Inference Profiles

An **inference profile** is an identifier that stands in front of a model across several regions. When you invoke an inference profile, Bedrock routes your request to a region where the model is actually hosted, even if your client connected somewhere else. You stop tracking per-region model availability. The profile handles it for you.

Here are the practical points to remember:

- Find profile IDs in the Bedrock console under **Cross-region inference**, not on the model catalog page. The catalog gives you model IDs. The cross-region page gives you the profile IDs you should invoke. Grabbing the ID from the model catalog instead is a common mistake.
- Profile IDs carry a geographic prefix, for example `us.`, which shows the region group they route within.
- This course standardizes on CLD Haiku 4.5 through the profile ID `us.anthropic.CLD-haiku-4-5-20251001-v1:0`. Keep using that model for the whole course. Some newer models reject settings that later lessons rely on, such as `temperature` and prefilled assistant messages. If you swap models mid-course, exercises can break for reasons that have nothing to do with your code.

```python
MODEL_ID = "us.anthropic.CLD-haiku-4-5-20251001-v1:0"
```

## Creating User Messages

Messages are dictionaries with a `role` and a `content` list of blocks. Here is how you build one:

```python
user_message = {
    "role": "user",
    "content": [
        {"text": "What is 1 + 1?"}
    ],
}
```

You might wonder why `content` is a *list* when you only have plain text. The list is what makes multimodal input possible. One message can carry an image block and a text block side by side, for example: "here is a screenshot — what is wrong with this UI?"

Text blocks use a `text` key. Image blocks carry a format and source bytes. You accept a little extra verbosity now, and you get one uniform structure for every input type the course adds later.

## Making the Request

This course uses the **Converse API**, Bedrock's unified conversation interface. Here is how you make the call and read the reply:

```python
response = bedrock.converse(
    modelId=MODEL_ID,
    messages=[user_message],
)

answer = response["output"]["message"]["content"][0]["text"]
print(answer)
```

The response is a rich envelope. It includes the output message, the stop reason, token usage, and latency metrics. But the generated text lives at a fixed address: `output → message → content[0] → text`.

Content is again a list of blocks, just like on the request side. That is because a reply can contain more than text. Tool-use requests, for example, arrive as their own block type later in the course.

Indexing `[0]` is fine for a plain text reply. In production code, iterate over the blocks and handle each type you expect. Do not treat the response as a string — always walk the envelope to the content blocks.

## Understanding Message Types

Only two roles appear in the `messages` list:

- **User messages** (`"role": "user"`) — input you feed the model.
- **Assistant messages** (`"role": "assistant"`) — output the model produced.

Both use the same role-plus-content-blocks structure. That symmetry is the key to conversations. You can append the assistant message Bedrock returns to your list as-is, add the next user message after it, and the model sees a coherent dialogue. You will build exactly that in Lesson 4.

## Key takeaways

- A request needs a signed `bedrock-runtime` client, a model/profile ID, and a user message.
- Models are region-scoped; inference profiles route across regions so you do not have to track availability.
- Messages are role + list of content blocks, enabling multimodal input and uniform history handling.
- `converse` returns an envelope; reply text is at `response["output"]["message"]["content"][0]["text"]`.

---

[Module index](../../README.md) · Previous: [Lesson 2: Accessing the API](../02-accessing-the-api/README.md) · Next: [Lesson 4: Multi-turn conversations](../04-multi-turn-conversations/README.md)
