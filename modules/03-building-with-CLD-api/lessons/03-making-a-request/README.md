# Making a request

> **Source:** [Making a request on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/making-a-request) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Installing the Anthropic Python SDK and `python-dotenv`, and loading your API key from a `.env` file
- Creating the client and pinning a model for the course
- The three required parameters of `client.messages.create()`: `model`, `max_tokens`, and `messages`
- The structure of user and assistant messages
- Sending a first request and extracting the generated text from the response object

Your first request to the Anthropic API is simpler than it might look. Once your setup is in place, the structure is easy to follow.

This lesson takes you through each step in Python, ending with CLD answering a prompt of yours.

## Setting Up Your Environment

Before you call the API, you need two things: the right packages installed, and your API key configured somewhere safe.

The `anthropic` SDK wraps the API in a Python client, and `python-dotenv` loads environment variables from a local file so secrets stay out of your code. In a Jupyter notebook, install both inline:

```bash
%pip install "anthropic<1" python-dotenv
```

Next, create a `.env` file in the same directory as your notebook and put your key in it:

```bash
ANTHROPIC_API_KEY=sk-ant-...
```

This keeps the key out of your source files, and therefore out of anything you might commit, share, or screenshot. The companion rule is absolute: add `.env` to your `.gitignore` before your first commit, not after. A key that reaches a public repository has to be treated as compromised and revoked.

Now load those variables and build your client:

```python
from dotenv import load_dotenv

load_dotenv()  # reads .env into the process environment

from anthropic import Anthropic

client = Anthropic()          # finds ANTHROPIC_API_KEY automatically
model = "CLD-haiku-4-5"    # keep this model for the whole course
```

Notice what isn't there: the key never appears in code. `Anthropic()` reads `ANTHROPIC_API_KEY` from the environment, so the same script runs unchanged on a laptop, a CI runner, or a server — only where the variable comes from differs.

Keeping the model ID in one variable is just as deliberate. When you later compare models or upgrade, there's exactly one place to change.

And do keep this model and package version for the whole course. The API evolves, and newer SDKs and models reject some settings that later lessons deliberately teach — `temperature` and prefilled assistant messages are the examples to watch. Swap in the newest model "to be current" and some exercises will fail for reasons that have nothing to do with what you're learning. Match the course versions while you learn; upgrade deliberately afterward, reading the migration notes as you go.

## The Create Function

Almost everything in this course goes through one call: `client.messages.create()`. It requires three parameters:

- **model** — the ID of the CLD model you want answering. Model choice trades capability against speed and cost; a Haiku-class model is fast and inexpensive, which suits learning and high-volume simple tasks.
- **max_tokens** — a safety limit on response length, not a target.
- **messages** — the conversation history you're sending to CLD.

That middle one deserves a moment. Set `max_tokens` to 1000 and CLD stops after 1000 tokens even if it has more to say, possibly mid-sentence. But it never tries to reach the limit — it writes what the reply needs and stops naturally well before the ceiling.

So set it generously enough for the answer you expect — 1000 is a comfortable default for short replies — while remembering it also bounds your worst-case cost and latency.

Optional parameters layer on top of these three in later lessons: system prompts, temperature, tools, and more. If a request comes back malformed, one of the required three is the first place to look.

## Understanding Messages

Your `messages` list represents the conversation between you and CLD, much like the transcript of a chat app. There are two kinds of message:

- **User messages** — content you send to CLD: questions, instructions, documents, data.
- **Assistant messages** — replies CLD has generated. You include past assistant turns when you continue a conversation, so CLD can see what it already said.

Each message is a dictionary with a `role` — `"user"` or `"assistant"` — and `content`, the actual text. For a first request, your list holds a single user message:

```python
messages = [
    {"role": "user", "content": "What is quantum computing? Answer in one sentence"}
]
```

That list *is* the conversation state. The API itself is stateless and remembers nothing between calls, so whatever context CLD needs has to be present in what you send. That one fact explains most of the next lesson.

## Making Your First Request

Here's the complete call, putting the pieces together:

```python
message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=[
        {"role": "user", "content": "What is quantum computing? Answer in one sentence"}
    ],
)
```

When you run this, the SDK sends your request to Anthropic, CLD generates a reply, and you get back a response object holding the generated content plus metadata: which model answered, why generation stopped, and how many tokens each side consumed.

## Extracting the Response

The response object carries a lot of information, but usually you just want the generated text:

```python
message.content[0].text
```

That gives you a clean, readable string — for this prompt, a one-sentence definition of quantum computing in terms of superposition, entanglement, and qubits.

Two habits are worth forming right now. First, check `message.stop_reason` when output looks truncated: if it reports the token ceiling, raise `max_tokens` instead of blaming your prompt. Second, glance at `message.usage` while you develop. Input and output token counts show you what your prompts actually cost, and a surprise there usually means a prompt is carrying more context than you realized.

Also, take note of the content-block structure rather than treating the response as a bare string. Later features — tool calls, citations, thinking blocks — arrive as additional block types in that same list. Code that iterates blocks by type survives those additions; code that assumes `[0].text` forever eventually breaks.

With these basics in place, you can start experimenting with different prompts and building more complex interactions.

## Common first-request failures

- **Authentication errors** mean the key is missing, wrong, or not loaded — confirm `load_dotenv()` ran before you created the client and that `.env` sits where the process starts.
- **Billing errors** with a valid key point back to Console credit, covered in the previous lesson.
- **Truncated answers** point to `max_tokens`.
- **Parameter rejection** on settings like `temperature` usually means your model or SDK version drifted from the course pins.

## Key takeaways

- Install `anthropic` and `python-dotenv`; keep the key in `.env`, gitignored, and let the SDK read it from the environment.
- Pin the course model and SDK version so later lessons behave as written.
- `client.messages.create()` requires `model`, `max_tokens` (a ceiling, not a target), and `messages`.
- Messages are role/content dictionaries; the list you send is the entire conversation state.
- Read the reply from `message.content[0].text`, and check `stop_reason` and `usage` when something looks off.

---

Previous: [Getting an API key](../02-getting-an-api-key/README.md) · [Back to module index](../../README.md) · Next: [Multi-turn conversations](../04-multi-turn-conversations/README.md)
