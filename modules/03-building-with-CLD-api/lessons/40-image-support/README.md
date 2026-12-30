# Image Support

> **Source:** [Image support on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/image-support) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson (`002_images.ipynb` plus a sample `images` folder of satellite photos); needs the older Anthropic Python SDK (`anthropic<1`).

## Objectives

- Send images to CLD as content blocks, via base64 data or URL.
- State the practical limits: image count, file size, dimensions, and token cost by size.
- Apply text prompt-engineering techniques to vision: methodology prompts, step decomposition, one-shot examples.
- Design a structured visual-analysis prompt for a real task (property fire-risk assessment from satellite imagery).

## Vision as just another content block

CLD can analyze images included in your messages: describe a scene, compare several images, count objects, read charts and diagrams, assess photographs against criteria. Mechanically, nothing new is introduced — a user message is a list of content blocks, and an `image` block sits alongside `text` blocks in that list. CLD replies with text as usual. The conversation flow, multi-turn handling, and tool use all work exactly as they did for text-only exchanges; the image simply becomes part of what CLD can see when composing its reply.

An image block carries a `source`. Two source types cover most needs: **base64**, where you embed the encoded image bytes directly in the request, and **URL**, where you point at a hosted image. Base64 suits private or locally generated images; URLs suit images already on the web and keep request payloads small.

```python
import base64

with open("images/property.png", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

messages = []
add_user_message(messages, [
    {
        "type": "image",
        "source": {
            "type": "base64",
            "media_type": "image/png",
            "data": image_data,
        },
    },
    {
        "type": "text",
        "text": "Describe what you see in this image.",
    },
])
response = chat(messages)
```

Ordering matters mildly: placing the image before the question that refers to it reads naturally and matches how the lesson structures examples. With multiple images, interleave labels — a text block naming each image before its block — so CLD (and your logs) can tell which is which.

## Limits and token cost

Current constraints to design around (check the docs for your model, as these evolve):

- **Count:** up to 600 images across all messages in one request; 100 for models with a 200k-token context window.
- **Size:** at most 10 MB per image, measured *after* base64 encoding — remember encoding inflates bytes by roughly a third, so the raw file must be smaller.
- **Dimensions:** a single image may be up to 8000 px on a side; when sending multiple images, each is capped at 2000 px per side.
- **Token cost:** images are billed as tokens based on dimensions, approximately `tokens = ceil(width / 28) × ceil(height / 28)`. A 1000×1000 image therefore costs roughly 36 × 36 ≈ 1,300 tokens. Resizing an oversized image down before sending is often free accuracy-wise and directly reduces cost — but resize too aggressively and fine detail (small text, distant objects) becomes unreadable. Let the task decide: OCR-like work wants resolution; scene classification usually does not.

## Prompting for vision: same craft, higher stakes

The central lesson is that vision quality is mostly prompt quality. A bare question invites a bare, error-prone answer. Ask "How many marbles are in this image?" and CLD may confidently return the wrong count. The techniques from Section 3 — explicit instructions, step decomposition, examples — fix this, because they convert a one-shot perceptual guess into a systematic procedure.

### Give a methodology, not just a question

For the marble count, prescribe the counting procedure and a verification pass:

```text
Count the marbles in this image using this method:
1. Identify each marble one at a time, numbering them as you go.
2. Recount using a different route: start at the bottom-left and
   sweep row by row, left to right.
3. If the two counts disagree, reconcile them before answering.

Report the verified total.
```

Numbering forces individuation — each marble must be distinctly located to receive a number — and the second sweep with a different traversal catches both misses and double-counts. The same pattern generalizes: any visual task with a checkable procedure (counting, comparing, inspecting against a checklist) benefits from spelling the procedure out.

### One-shot visual examples

Examples work with images too. Include a first image whose answer you know, state that answer, then present the target image and ask the same question. The example calibrates what counts as one object, how to handle partially occluded items, and what output format you expect — the same calibration role text examples play, now grounded in a picture.

### Decompose complex analysis

For multi-factor judgments, break the analysis into named steps with explicit criteria per step, and define the final scale before asking for a rating. The lesson's real-world example does exactly this.

## Worked example: fire-risk assessment from satellite imagery

Home insurers traditionally send inspectors to properties; satellite imagery plus vision analysis can triage much of that work. The signals that matter are visible from above: dense tree canopy crowding the house, branches overhanging the roof, vegetation forming a continuous fuel path to the structure, and poor access for emergency vehicles.

A lazy prompt — "rate this property's fire risk" — produces an ungrounded number. The lesson's structured prompt instead walks CLD through five stages:

1. **Locate the residence.** Find the largest roofed structure; distinguish it from garages, sheds, and pools using cues like driveway connection and regular geometry. Everything else is measured relative to this anchor.
2. **Assess tree overhang.** Examine trees near the residence; identify canopy extending over the roof and estimate the covered share in bands (0–25%, 25–50%, 50–75%, 75%+). Bands beat false precision — CLD can judge "about a third" far more reliably than an exact percentage.
3. **Evaluate the overhang's risk.** Look for ember catch points, fuel paths from wildland vegetation to the structure, and proximity to roof openings such as chimneys and vents.
4. **Judge defensible space.** Assess whether trees form a continuous canopy over or near the home and whether "fuel ladders" — vegetation stair-stepping from ground to canopy — are present.
5. **Assign a 1–4 rating against defined criteria.** Each level is anchored in observable conditions: 1 means no overhang and good separation; 2 minimal overhang under 25% with some canopy separation; 3 significant overhang (25–50%) with connected canopies; 4 extensive overhang over 50% with dense vegetation against the structure.

The output format is also specified: one summary sentence per stage, ending with the numeric rating. That format is doing quiet work — it forces the analysis to happen before the verdict, makes each stage auditable by a human reviewer, and leaves a parseable rating at the end for downstream systems.

Notice the transferable pattern: anchor on a reference object, examine specific features with estimation bands instead of exact figures, reason about mechanisms, then map findings onto a pre-defined scale, with a fixed output shape. Swap satellite photos for product images, medical scans (with appropriate care), document screenshots, or factory-floor cameras and the skeleton holds.

## Key takeaways

- Images are content blocks alongside text; send them base64-encoded or by URL, labelled when there are several.
- Mind the limits — image count, 10 MB post-encoding size, dimension caps — and the dimension-based token cost; resize deliberately.
- Vision accuracy is prompt-engineering: prescribe a methodology, decompose into steps, and use one-shot image examples.
- For judgment tasks, define the rating scale with observable anchors and fix the output format so analysis precedes the verdict.
- Estimation bands beat false precision for visual quantities CLD cannot measure exactly.

---

**Previous:** [Lesson 39: Extended thinking](../39-extended-thinking/README.md) · **Next:** [Lesson 41: PDF support](../41-pdf-support/README.md) · [Back to module overview](../../README.md)
