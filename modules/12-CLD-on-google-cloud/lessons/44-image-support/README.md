# Lesson 44: Image Support

> **Source:** [Image support — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/image-support)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text. The lesson provides sample satellite images; any images of your own work for the exercises.

## Objectives

By the end of this lesson you should be able to:

- Attach images to a message as base64 image blocks.
- State the count, size, dimension, and token-cost rules for images.
- Apply structured prompting techniques to visual tasks.
- Design a multi-step visual analysis prompt for a real application.

## Vision as another content block

CLD can analyze images included in your messages: describe them, compare several, count objects, read charts, assess scenes. Mechanically, an image is just another content block in a user message, sitting alongside text blocks. The conversation flow is unchanged — you send blocks, CLD replies with text about what it saw.

On Vertex Al, images travel as **base64-encoded data** inside the block. Read the file bytes, encode them, declare the media type:

```python
import base64

def image_block(path, media_type="image/png"):
    with open(path, "rb") as f:
        encoded = base64.standard_b64encode(f.read()).decode("utf-8")
    return {
        "type": "image",
        "source": {
            "type": "base64",
            "media_type": media_type,
            "data": encoded,
        },
    }

messages = [{
    "role": "user",
    "content": [
        image_block("property.png"),
        {"type": "text", "text": "Describe the vegetation around the house."},
    ],
}]
```

Order matters for readability of the prompt: image first, then the question about it, reads naturally and matches how you would brief a person.

## Limits and token cost

Know the envelope before building on it:

- Up to **100 images** across all messages in one request.
- At most **10 MB per image**, measured after base64 encoding (encoding inflates size by roughly a third, so the raw file must be smaller).
- Maximum dimensions of **8000 px** per side for a single image, **2000 px** when sending multiple.
- Images are billed as input tokens by area: approximately `ceil(width / 28) × ceil(height / 28)` tokens. A 1000×1000 image costs roughly 36 × 36 ≈ 1,300 tokens; a full-resolution photo costs far more.

The token formula makes resizing an economic decision. Downscale images to the smallest size that preserves the detail your task needs — legible text, countable objects, distinguishable features — and you cut cost and latency with no quality loss. Sending camera-original resolution "just in case" is paying for pixels the task never uses.

## Prompting is the whole game

The central lesson of vision work: **capability is not the bottleneck, prompting is.** Ask a bare question about a photo of twelve marbles — "How many marbles are in this image?" — and you may get thirteen. The image is clear; the method is missing. Every technique from the prompt-engineering section applies, and visual tasks need them more, not less, because counting, comparing, and judging are exactly where unaided perception slips.

**Give a methodology.** Replace the bare question with a procedure: identify each marble one at a time, number them as you go, then verify by recounting in a different pattern — row by row from a corner — and only then state the total. The structured pass fixes the count.

**Show an example.** Include a first image with its known answer stated in text ("the image above contains 11 marbles"), then the target image and the question. One-shot examples calibrate what counts as an instance and what answer format you expect, in vision just as in text.

**Decompose the judgment.** For anything resembling an assessment, break it into named steps with explicit criteria, and ask for a short finding per step before the final verdict. Decomposition forces attention onto each factor and makes the output auditable — you can see *why* the rating came out as it did.

## Worked example: satellite fire-risk assessment

Insurers care whether trees overhang a home's roof, because overhanging canopy is a wildfire path to the structure. Sending inspectors to every property is slow; satellite imagery plus CLD can triage. A naive prompt — "rate this property's fire risk" — produces an ungrounded number. A structured prompt produces an assessment:

1. **Locate the residence:** the largest roofed structure, with residential cues like a driveway; distinguish it from garages and sheds.
2. **Measure overhang:** identify trees whose canopy extends over the roof; estimate coverage in bands (0–25%, 25–50%, 50–75%, 75%+).
3. **Assess vulnerability:** ember catch points, continuous fuel paths to the walls, branches near chimneys or vents.
4. **Check defensible space:** whether canopies connect into continuous cover, and whether fuel ladders let ground fire climb.
5. **Rate 1–4** against explicit definitions, from low risk (no overhang, clear space) to severe (majority of roof covered, vegetation against the structure), with one sentence of findings per step and the numeric rating last.

Run against a heavily tree-covered property, this framework yields a defensible "3 — high risk" with reasoning an underwriter can inspect. The pattern generalizes: identify the subject, measure the relevant features against bands, evaluate consequences, then score against written criteria. Any visual-inspection task — damage assessment, shelf compliance, document verification — fits the same skeleton.

## Practical cautions

Validate media types against actual file content, not extensions. Strip or handle metadata deliberately; images can carry location data your application should not casually forward or log. And evaluate vision prompts like any other prompt: a labeled set of images with known answers, run before and after each prompt change. Visual accuracy feels obvious right up until you measure it.

## Key takeaways

- Images are base64 content blocks in user messages; image-then-question ordering reads best.
- Limits: 100 images per request, 10 MB each after encoding, 8000 px single / 2000 px multiple.
- Token cost scales with image area — resize down to the detail the task actually needs.
- Bare visual questions underperform; methodology, one-shot examples, and decomposition fix counting and judgment tasks.
- Structure assessments as identify → measure → evaluate → score against written criteria, with per-step findings.
- Evaluate vision prompts on labeled image sets; do not trust unmeasured visual accuracy.

---

**Previous:** [Lesson 43: Extended Thinking](../43-extended-thinking/README.md) · **Next:** [Lesson 45: Citations](../45-citations/README.md) · [Back to Module 12 index](../../README.md)
