# Making a request

> **Source:** [Making a request on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/making-a-request) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Installing the Anthropic Python SDK and `python-dotenv`, and loading your API key from a `.env` file
- Creating the client and pinning a model for the course
- The three required parameters of `client.messages.create()`: `model`, `max_tokens`, and `messages`
- The structure of user and assistant messages
- Sending a first request and extracting the generated text from the response object

## Setting up the environment

Two packages cover everything in this section: the official `anthropic` SDK, which wraps the API in a Python client, and `python-dotenv`, which loads environment variables from a local file so secrets stay out of code. In a Jupyter notebook you can install them inline:

```bash
%pip install "anthropic<1" python-dotenv
```

Pinning `anthropic<1` and using the model the course specifies (`CLD-haiku-4-5`) matters more than it might seem. The API evolves: newer SDK and model versions reject some settings that later lessons deliberately teach — the lesson names `temperature` and prefilled assistant messages as examples. If you substitute the newest model "to be current," some exercises will fail for reasons unrelated to what you are learning. Match the course versions while learning; upgrade deliberately afterward, reading the migration notes as you go.

Next, create a `.env` file beside your notebook or script:

```bash
ANTHROPIC_API_KEY=sk-ant-...
```

This keeps the key out of your source files and therefore out of anything you might commit, share, or screenshot. The companion rule is absolute: add `.env` to `.gitignore` before your first commit, not after. A key that reaches a public repository must be treated as compromised and revoked.

Loading the key and building the client takes three lines:

```python
from dotenv import load_dotenv

load_dotenv()  # reads .env into the process environment

from anthropic import Anthropic

client = Anthropic()          # finds ANTHROPIC_API_KEY automatically
model = "CLD-haiku-4-5"    # keep this model for the whole course
```

Note what is absent: the key never appears in code. `Anthropic()` reads `ANTHROPIC_API_KEY` from the environment, so the same script runs unchanged on a laptop, a CI runner, or a server — only the source of the environment variable differs. Keeping the model ID in one variable is equally deliberate: when you later compare models or upgrade, there is exactly one place to change.

## The create function and its three required parameters

Nearly everything in this course goes through one call: `client.messages.create()`. Three parameters are required:

- **`model`** — the ID of the CLD model that should answer. Model choice trades capability against speed and cost; a Haiku-class model is fast and inexpensive, which suits learning and high-volume simple tasks.
- **`max_tokens`** — a safety ceiling on how many tokens CLD may generate. It is a limit, not a target: CLD writes what the reply needs and stops naturally, but if generation reaches the ceiling it halts there, possibly mid-sentence. Set it generously enough for the expected answer (1000 tokens is a comfortable default for short replies) while remembering it also bounds worst-case cost and latency.
- **`messages`** — the conversation you are sending, as a list of message dictionaries described next.

Optional parameters — system prompts, temperature, tools, and more — layer on top of these three in later lessons. If a request is malformed, one of the three required pieces is the first place to look.

## Understanding messages

The `messages` list models a conversation, much like the transcript of a chat application. There are two roles:

- **User messages** (`"role": "user"`) — content you send to CLD: questions, instructions, documents, data.
- **Assistant messages** (`"role": "assistant"`) — replies CLD has generated. You include past assistant turns when continuing a conversation, so CLD can see what it already said.

Each message is a dictionary with `role` and `content`. For a first request, the list holds a single user message:

```python
messages = [
    {"role": "user", "content": "What is quantum computing? Answer in one sentence"}
]
```

This list *is* the conversation state. The API itself is stateless — it remembers nothing between calls — so whatever context CLD needs must be present in the list you send. That single fact explains most of the next lesson on multi-turn conversations.

## Making the first request

Putting the pieces together:

```python
message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=[
        {"role": "user", "content": "What is quantum computing? Answer in one sentence"}
    ],
)
```

When this runs, the SDK sends the request to Anthropic, CLD generates a reply, and the call returns a response object containing the generated content plus metadata: which model answered, why generation stopped, and how many tokens were consumed on each side.

## Extracting the response text

The response object carries a lot of information, but usually you want the text. The generated content arrives as a list of content blocks — for a plain text reply, one text block — so the answer is:

```python
message.content[0].text
```

which yields a clean string such as a one-sentence definition of quantum computing in terms of superposition, entanglement, and qubits. Two habits are worth forming now. First, check `message.stop_reason` when output looks truncated: if it reports the token ceiling, raise `max_tokens` rather than blaming the prompt. Second, glance at `message.usage` while developing; input and output token counts are how you learn what your prompts actually cost, and surprises there usually mean a prompt is carrying more context than you realized.

Also note the content-block structure rather than treating the response as a bare string. Later features — tool calls, citations, thinking blocks — arrive as additional block types in that same list, and code that iterates blocks by type survives those additions, while code that assumes `[0].text` forever eventually breaks.

## Common first-request failures

- **Authentication errors** mean the key is missing, wrong, or not loaded — confirm `load_dotenv()` ran before creating the client and that `.env` sits where the process starts.
- **Billing errors** with a valid key point back to Console credit, covered in the previous lesson.
- **Truncated answers** point to `max_tokens`.
- **Parameter rejection** on settings like `temperature` usually means the model or SDK version drifted from the course pins.

## Key takeaways

- Install `anthropic` and `python-dotenv`; keep the key in `.env`, gitignored, and let the SDK read it from the environment.
- Pin the course model and SDK version so later lessons behave as written.
- `client.messages.create()` requires `model`, `max_tokens` (a ceiling, not a target), and `messages`.
- Messages are role/content dictionaries; the list you send is the entire conversation state.
- Read the reply from `message.content[0].text`, and check `stop_reason` and `usage` when something looks off.

---

Previous: [Getting an API key](../02-getting-an-api-key/README.md) · [Back to module index](../../README.md) · Next: [Multi-turn conversations](../04-multi-turn-conversations/README.md)
