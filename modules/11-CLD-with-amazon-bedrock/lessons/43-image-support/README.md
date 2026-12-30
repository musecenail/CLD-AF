# Lesson 43: Image support

**Source:** [Image support — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/image-support)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson provides downloadable sample images (`images.zip`, seven satellite photos of houses); the course notebooks are not included on the Academy page.

## Objectives

- Send one or more images to CLD on Bedrock as message content parts.
- State the request limits and how image token cost is calculated.
- Apply text prompt-engineering techniques — process steps, one-shot examples — to visual tasks.
- Structure a real visual-analysis application, using fire-risk assessment as the model.

## Vision as just another content part

CLD can analyze images included directly in a message: describe them, compare them, count objects in them, read documents and screenshots, assess scenes. On Bedrock's Converse API an image is simply another content part in a user message, alongside text parts. Read the file as bytes, declare its format, and put your question in a text part in the same message.

The limits to design around:

- **Up to 20 images** across all messages in a single request.
- **Maximum 3.75 MB** per image.
- **Maximum 8000 px** in either dimension.
- **Token cost** scales with pixel dimensions: `tokens = ceil(width / 28) × ceil(height / 28)`. A 1024×1024 image costs about 37 × 37 ≈ 1,369 tokens; a 4000×3000 photo costs roughly 143 × 108 ≈ 15,444 tokens — as much as a long document. Downscaling images to the resolution the task actually needs is the single easiest vision cost optimization, and it usually costs no accuracy.

Supported formats include PNG and JPEG; the `format` field must match the actual bytes you send.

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

## Multiple images in one request

Add more image parts to the same message and CLD can reason across them: find the common theme, spot differences between two screenshots, compare a before/after pair, or judge which of several candidates matches a description. Ordering matters for reference — label images in your text ("the first image… the second image…") or interleave short text parts between image parts so CLD can anchor its analysis. Remember the 20-image cap counts every image in the whole conversation history you resend, not just the latest message, and each resent image re-bills its tokens unless prompt caching covers it.

## Prompt engineering applies to vision

The lesson's central point: everything you learned about prompting text works on images, and naive prompts waste the capability. Counting is the demonstration. Asked plainly "How many marbles are in this image?", CLD may answer 13 when there are 12 — a quick holistic estimate. Give it a *process* instead and accuracy jumps:

1. Identify each marble one at a time, assigning numbers as you go.
2. Verify with an independent second pass — for example bottom-left corner, row by row.
3. Report the exact, verified count.

With that structure CLD counts 12. The technique is identical to process-step prompting for text: decompose, force systematic coverage, require self-verification before the final answer.

**One-shot prompting** works too: show an example image with its correct analysis first ("this image contains 11 marbles, counted as follows…"), then present the target image. The example calibrates what counts as one object, how to handle partially occluded items, and what output format you expect — the same calibration examples provide for text classification. For recurring visual tasks, a small set of labeled examples in the prompt is often worth more than paragraphs of instruction.

Other transfers from text prompting: be specific about the output structure (a table of findings, a JSON verdict), define quality guidelines (what to ignore, what counts as evidence), and ask CLD to describe before it judges — an inventory of what is visible, then the assessment built on it.

## Real-world pattern: fire risk assessment

The lesson's application example is automated fire-risk assessment for insurers. Sending inspectors to every property is slow and expensive; high-resolution satellite imagery of each property already exists. CLD evaluates the imagery for risk factors such as:

- Dense, close-packed trees near the residence
- Branches overhanging the roof
- Overall tree density and spacing around the property
- Access routes for emergency vehicles — narrow, winding, or blocked approaches

The implementation is the same image-part pattern, with the craft in the prompt: a structured rubric that walks CLD through each factor, asks for observations before conclusions, and produces a consistent assessment format across properties. The downloadable sample set contains seven satellite images of houses to practice on. The generalizable lesson is that vision applications succeed on prompt structure — rubric, process steps, output schema — far more than on the mere ability to attach an image. A prompt that asks "assess the fire risk" gets an impression; a prompt that enumerates factors, demands evidence for each, and fixes the output shape gets an assessment an underwriter can use.

Practical cautions for production vision: validate image size and format before sending (fail fast on your side, not with an API error); downscale to task-appropriate resolution; be careful with text-heavy images, where small fonts may need crops at full resolution rather than one downscaled whole; and evaluate accuracy on labeled examples from your own domain before trusting counts or assessments — vision errors are confident and plausible.

## Key takeaways

- Images are content parts: bytes plus format, beside your text question, up to 20 per request, 3.75 MB and 8000 px limits.
- Image tokens = ceil(w/28) × ceil(h/28); downscale to the resolution the task needs.
- Multiple images enable comparison; label them so CLD can refer to each unambiguously.
- Process steps and one-shot examples transform visual accuracy, exactly as with text.
- Real applications (e.g. fire-risk assessment) are won on rubric-structured prompts, not bare "what do you see?" questions.

---

[← Previous: Lesson 42 — Extended thinking](../42-extended-thinking/README.md) · [Module index](../../README.md) · [Next: Lesson 44 — PDF support →](../44-pdf-support/README.md)
