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

Download the lesson's `images.zip`, unzip it, and keep the `images` folder beside your code; the course notebooks aren't included.

CLD can analyze images in your messages in fairly rich ways: describe them, compare several, count objects, or run a more involved visual assessment.

## Image Handling Basics

Before you build anything, get clear on the limits:

- One request can carry up to **100 images**, counted across every message.
- Each image can be at most **10 MB** once base64 encoding has been applied.
- A lone image can measure up to **8000 px** on a side.
- When several images travel together, each side is capped at **2000 px**.
- On Vertex Al, base64 is the way images are sent.
- Token cost follows the dimensions: `tokens = ceil(width / 28) × ceil(height / 28)`.

That last rule makes resizing a budget decision: a 1000×1000 image costs roughly 36 × 36 ≈ 1,300 tokens, and encoding inflates file size by about a third, so raw files need headroom under 10 MB. Shrink images to the smallest size preserving what your task needs — readable text, countable objects — rather than paying for unused pixels.

To attach an image, place an image block in your user message next to your text blocks:

```python
import base64

with open("photo.png", "rb") as f:
    encoded = base64.standard_b64encode(f.read()).decode("utf-8")

messages.append({
    "role": "user",
    "content": [
        {
            "type": "image",
            "source": {
                "type": "base64",
                "media_type": "image/png",
                "data": encoded,
            },
        },
        {"type": "text", "text": "What is visible in this photo?"},
    ],
})
```

Image first, question after reads the way you'd brief a person, so keep that ordering.

## Message Flow

Nothing about the conversation shape changes: your application sends image and text blocks together, and CLD answers with text about what it saw.

## Prompting Techniques

Here is the point to internalize: with vision, your prompt quality decides your results. A short, casual question can return a poor answer even when the image itself is perfectly clear.

Take a photo holding 12 marbles and ask, "How many marbles are in this image?" You may well get 13 back. Nothing is wrong with the picture; the method is missing. The fixes are the same prompt-engineering moves you use for text, and visual work needs them even more, because counting, comparing, and judging are exactly where unaided perception slips:

- Spell out guidelines and the steps of the analysis.
- Show one-shot or multi-shot examples.
- Split a complex task into smaller pieces.

### Step-by-Step Analysis

Instead of firing off the bare question, hand CLD a procedure to follow:

```text
Work through this marble photo and pin down the exact count:

1. Pick out each marble individually, numbering them as you go.
2. Check yourself a second way: start at the bottom-left and
   sweep row by row, left to right.

What total do both passes agree on?
```

That structure gets you the correct 12. Decomposition serves any judgment call the same way: named steps, explicit criteria, a brief finding per step before the verdict — forcing attention onto each factor and leaving an auditable trail.

### One-Shot Examples

You can also teach by example, pairing images with text inside a single message:

```text
[Photo showing 11 marbles]

There are 11 marbles in the photo above.

[Photo showing 12 marbles]

How many marbles does this one contain?
```

One worked example calibrates what counts as an instance and what answer shape you expect, and accuracy on the target image improves noticeably.

## Real-World Example: Fire Risk Assessment

Consider a practical use: automating wildfire risk checks for home insurance. Insurers often want trees trimmed back from a house, and visiting every property in person is slow. Satellite photos plus CLD can handle the triage.

Your analysis looks for three warning signs: tightly packed trees crowding the home, access routes that would slow emergency crews, and branches reaching out over the roof itself.

A vague request for a risk score gives you an ungrounded number. Instead, write a framework that walks through the property step by step:

```text
Assess the property in this satellite photo using these steps:

1. Find the residence: the biggest roofed building, with
   residential cues such as a driveway and regular shape,
   set apart from garages, sheds, and pools.
2. Check tree overhang: note any canopy extending over the
   roof, estimate coverage in bands (0-25%, 25-50%,
   50-75%, 75%+), and flag the densest areas.
3. Judge fire exposure: look for ember catch points,
   unbroken fuel paths to the walls, and branches near
   chimneys, vents, or other roof openings; note anywhere
   vegetation bridges wildland growth to the structure.
4. Assess defensible space: see whether canopies merge
   into continuous cover, and whether fuel ladders would
   let ground fire climb into the trees and onto the roof.
5. Assign a rating from 1 to 4:
   1 (low) — no overhang, clear space around the home
   2 (moderate) — under 25% overhang, canopies separated
   3 (high) — 25-50% overhang, connected canopy, several
      points of vulnerability
   4 (severe) — over 50% overhang, dense growth against
      the structure

Write one sentence of findings for each step, and finish
with the numeric rating.
```

On a property buried in trees, that framework yields a defensible "3 — high risk" with reasoning an underwriter can inspect. The skeleton generalizes — identify, measure against bands, evaluate, score against written criteria — to damage assessment, shelf compliance, and document verification alike.

Before you ship: validate media types against file content, not extensions; handle metadata deliberately, since images can carry location data; and evaluate vision prompts on a labeled image set before and after each change. Visual accuracy feels obvious until you measure it.

The takeaway: CLD's vision is genuinely capable, but it rewards the same careful prompt design as any complex task. Spend your effort on detailed, structured prompts instead of hoping simple questions will do.

## Downloads

The lesson's sample images archive holds an `images` folder with seven satellite photos of houses, ready for the fire-risk exercise.

## Key takeaways

- Images are base64 content blocks in user messages; image-then-question ordering reads best.
- Limits: 100 images per request, 10 MB each after encoding, 8000 px single / 2000 px multiple.
- Token cost scales with image area — resize down to the detail the task actually needs.
- Bare visual questions underperform; methodology, one-shot examples, and decomposition fix counting and judgment tasks.
- Structure assessments as identify → measure → evaluate → score against written criteria, with per-step findings.
- Evaluate vision prompts on labeled image sets; do not trust unmeasured visual accuracy.

---

**Previous:** [Lesson 43: Extended Thinking](../43-extended-thinking/README.md) · **Next:** [Lesson 45: Citations](../45-citations/README.md) · [Back to Module 12 index](../../README.md)
