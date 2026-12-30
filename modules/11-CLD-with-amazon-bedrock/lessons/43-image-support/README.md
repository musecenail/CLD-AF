# Lesson 43: Image support

**Source:** [Image support — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/image-support)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson provides downloadable sample images (`images.zip`, seven satellite photos of houses); the course notebooks are not included on the Academy page.

## Objectives

- Send one or more images to CLD on Bedrock as message content parts.
- State the request limits and how image token cost is calculated.
- Apply text prompt-engineering techniques — process steps, one-shot examples — to visual tasks.
- Structure a real visual-analysis application, using fire-risk assessment as the model.

CLD's vision lets you include images in your messages and ask it to analyze, compare, or count objects in them — applications from document analysis to automated assessments. First, download `images.zip` (see Downloads), unzip it, and put the `images` folder beside your code.

## Image Handling Basics

Design around a few key limitations when you work with images:

- Up to 20 images across all messages in a single request
- Max size of 3.75MB per image
- Max height/width of 8000px
- Each image counts as tokens: `tokens = ⌈width / 28⌉ × ⌈height / 28⌉`

A 1024×1024 image costs about 37 × 37 ≈ 1,369 tokens; a 4000×3000 photo roughly 143 × 108 ≈ 15,444 — as much as a long document. Downscaling to the resolution your task needs is your easiest cost optimization, usually at no accuracy loss. Formats include PNG and JPEG; your `format` must match the bytes you send.

To include an image, you add it as another type of message part: one image part per image, beside your text question in the same user message. On Bedrock's Converse API with boto3, you read the file as bytes, declare its format, and send both parts together:

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def ask_about_image(path, question, fmt="png"):
    with open(path, "rb") as f:
        image_bytes = f.read()
    response = bedrock.converse(
        modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
        messages=[{
            "role": "user",
            "content": [
                {"image": {"format": fmt, "source": {"bytes": image_bytes}}},
                {"text": question},
            ],
        }],
        inferenceConfig={"maxTokens": 1024},
    )
    return response["output"]["message"]["content"][0]["text"]

print(ask_about_image("image.png", "What do you see in this image?"))
```

## Multiple Images

You send multiple images in a single message simply by adding multiple image parts. CLD can then analyze relationships between them, compare them, or answer questions that need several visual inputs — find a common theme, spot differences between two screenshots, compare a before/after pair, or judge which candidate matches your description.

Label your images ("the first image… the second image…") or interleave short text parts so CLD can anchor its analysis. Your 20-image cap counts every image in the history you resend, and each resent image re-bills its tokens unless prompt caching covers it.

## Prompting Techniques

Here is the most important thing to understand: all the same prompt engineering techniques you learned for text apply to images. Give CLD guidelines, analysis steps, or one-shot/multi-shot examples and you can dramatically increase its vision accuracy. Naive prompts waste the capability.

Counting shows you why. Ask plainly, "How many marbles are in this image?" and CLD may answer 13 when there are 12 — a quick holistic estimate. Give it a structured process instead:

```
Analyze this image of marbles and determine the exact count:

1. Identify each unique marble one at a time, assigning it a
   number as you identify it.
2. Verify by counting a different way: start from the
   bottom-left corner and work row by row, left to right.

What is the exact, verified number of marbles in this image?
```

With that structure, CLD counts 12. You are using the same process-step prompting as for text: decompose the task, force systematic coverage, and require self-verification before the final answer.

One-shot prompting works too: show an example image with its correct analysis ("this image contains 11 marbles…"), then your target. The example calibrates what counts as one object, how to handle occluded items, and your output format. For recurring tasks, labeled examples often beat paragraphs of instruction.

Other techniques transfer as well: specify your output structure (a table of findings, a JSON verdict), define your quality guidelines (what to ignore, what counts as evidence), and ask CLD to describe before it judges — an inventory of what is visible, then the assessment built on it.

## Real-World Example: Fire Risk Assessments

A practical application is automated fire risk assessment for insurance companies. Instead of sending inspectors to each property, you use high-resolution satellite imagery and ask CLD to evaluate the fire risk. Your system can analyze factors such as:

- Dense, close-packed trees near the residence
- Difficult access routes for emergency vehicles
- Branches overhanging the residence
- Overall tree density and spacing

Your implementation is the same image-part pattern, with the craft in your prompt — here, sending one of the sample properties with a structured prompt you have written:

```python
with open("./images/prop7.png", "rb") as f:
    image_bytes = f.read()

response = bedrock.converse(
    modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
    messages=[{
        "role": "user",
        "content": [
            {"image": {"format": "png", "source": {"bytes": image_bytes}}},
            {"text": prompt},  # your structured fire-risk rubric
        ],
    }],
    inferenceConfig={"maxTokens": 1024},
)
```

Your key to success with complex visual analysis is a detailed, structured prompt that guides CLD through specific analysis steps — a rubric covering each factor, observations before conclusions, and a consistent assessment format across properties — rather than a simple "assess the fire risk." The first gets you an impression; the second gets you an assessment an underwriter can use.

In production, validate size and format before sending so you fail fast, downscale to task resolution (but crop text-heavy images at full resolution for small fonts), and evaluate on labeled examples from your domain — vision errors are confident and plausible.

Remember: do not fall into the trap of simple prompts with images. Apply the prompt engineering techniques you learned for text, and you will dramatically improve CLD's visual analysis accuracy.

## Downloads

- **Sample images (images.zip)** — the `images` folder, with seven satellite images of houses to practice on.

## Key takeaways

- Images are content parts: bytes plus format, beside your text question, up to 20 per request, 3.75 MB and 8000 px limits.
- Image tokens = ceil(w/28) × ceil(h/28); downscale to the resolution the task needs.
- Multiple images enable comparison; label them so CLD can refer to each unambiguously.
- Process steps and one-shot examples transform visual accuracy, exactly as with text.
- Real applications (e.g. fire-risk assessment) are won on rubric-structured prompts, not bare "what do you see?" questions.

---

[← Previous: Lesson 42 — Extended thinking](../42-extended-thinking/README.md) · [Module index](../../README.md) · [Next: Lesson 44 — PDF support →](../44-pdf-support/README.md)
