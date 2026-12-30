# Image Support

> **Source:** [Image support on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/image-support) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson: download `notebooks.zip` and `images.zip` from the Downloads section at the end of the lesson, unzip them, and put `002_images.ipynb` and the `images` folder (seven satellite images of houses) in the same folder as your `.env` file. The notebook needs an older version of the Anthropic Python SDK — run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel. To try this lesson's Python code, paste it into the notebook's last cell, then replace `image.png` with the path to a sample image, such as `images/prop7.png`.

## Objectives

- Send images to CLD as content blocks, via base64 data or URL.
- State the practical limits: image count, file size, dimensions, and token cost by size.
- Apply text prompt-engineering techniques to vision: methodology prompts, step decomposition, one-shot examples.
- Design a structured visual-analysis prompt for a real task (property fire-risk assessment from satellite imagery).

CLD's vision capabilities let you include images in your messages and ask CLD to analyze them in countless ways. You can ask CLD to describe what's in an image, compare multiple images, count objects, or perform complex visual analysis tasks.

Mechanically, nothing new is introduced: a user message is a list of content blocks, and an `image` block sits alongside `text` blocks in that list. The conversation flow, multi-turn handling, and tool use all work exactly as they did for text-only exchanges — the image simply becomes part of what CLD can see when it composes its reply.

## Image Handling Basics

There are several important limitations to keep in mind when working with images:

- Up to 600 images across all messages in a single request (100 for models with a 200k-token context window)
- Max size of 10MB per image, measured after base64 encoding — remember that encoding inflates bytes by roughly a third, so your raw file must be smaller
- When sending one image: max height/width of 8000px
- When sending multiple images: max height/width of 2000px
- Images can be included as base64 encoding or a URL to the image
- Each image counts as tokens based on its dimensions: `tokens = ⌈width / 28⌉ × ⌈height / 28⌉`

That token formula is worth internalizing. A 1000×1000 image costs roughly 36 × 36 ≈ 1,300 tokens. Resizing an oversized image down before sending is often free accuracy-wise and directly reduces cost — but if you resize too aggressively, fine detail like small text or distant objects becomes unreadable. Let the task decide: OCR-like work wants resolution; scene classification usually doesn't.

To send an image to CLD, you include an image block in your user message alongside text blocks. Here's the structure:

```python
import base64

with open("images/property.png", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

messages = []
add_user_message(messages, [
    # Image block
    {
        "type": "image",
        "source": {
            "type": "base64",
            "media_type": "image/png",
            "data": image_data,
        },
    },
    # Text block
    {
        "type": "text",
        "text": "What do you see in this image?",
    },
])
response = chat(messages)
```

An image block carries a `source`, and two source types cover most needs. **Base64** embeds the encoded image bytes directly in your request, which suits private or locally generated images. **URL** points at a hosted image, which suits images already on the web and keeps your request payloads small.

Ordering matters mildly: placing the image before the question that refers to it reads naturally and matches how the examples here are structured. With multiple images, interleave labels — a text block naming each image before its block — so CLD (and your logs) can tell which is which.

## Message Flow

The conversation works just like text-only interactions. Your server sends a user message containing both image and text blocks to CLD, and CLD responds with a text block containing its analysis — "I see a tall tree," say. Nothing about your message handling changes; you've just given CLD something to look at.

## Prompting Techniques

The key to getting good results with images is applying the same prompt engineering techniques you'd use with text. Simple prompts often lead to poor results. For example, asking "How many marbles are in this image?" might return an incorrect count — CLD guesses 13 when there are 12.

You can dramatically improve CLD's accuracy by:

- Providing detailed guidelines and analysis steps
- Using one-shot or multi-shot examples
- Breaking down complex tasks into smaller steps

The central lesson is that vision quality is mostly prompt quality. A bare question invites a bare, error-prone answer; the techniques from the prompt engineering section convert a one-shot perceptual guess into a systematic procedure.

### Step-by-Step Analysis

Instead of a simple question, provide CLD with a methodology:

```text
Count the marbles in this image using this method:
1. Identify each marble one at a time, numbering them as you go.
2. Recount using a different route: start at the bottom-left and
   sweep row by row, left to right.
3. If the two counts disagree, reconcile them before answering.

Report the verified total.
```

Numbering forces individuation — each marble must be distinctly located to receive a number — and the second sweep with a different traversal catches both misses and double-counts. With a methodology like this, CLD gets the count right. The same pattern generalizes: any visual task with a checkable procedure — counting, comparing, inspecting against a checklist — benefits from you spelling the procedure out.

### One-Shot Examples

You can also improve accuracy by providing examples within your message. Include an image with a known count, state the correct answer, then ask about your target image. This gives CLD a reference point for the type of analysis you want.

The example calibrates what counts as one object, how to handle partially occluded items, and what output format you expect — the same calibration role text examples play, now grounded in a picture.

For multi-factor judgments, you can also decompose the analysis into named steps with explicit criteria per step, and define the final scale before asking for a rating. The real-world example below does exactly this.

## Real-World Example: Fire Risk Assessment

Here's a practical application: automating fire risk assessments for home insurance. Instead of sending inspectors to every property, insurance companies can use satellite imagery and CLD's analysis to triage much of that work.

The system analyzes satellite images to identify:

- Dense, close-packed trees near the residence
- Difficult access routes for emergency services
- Branches overhanging the residence

Rather than a simple prompt like "provide a fire risk score," a well-structured prompt breaks down the analysis into specific steps. Here's the shape of it:

```text
Analyze the attached satellite image of a property in these steps:

1. Residence identification: Locate the primary residence by looking for:
   - The largest roofed structure
   - Typical residential features (driveway connection, regular geometry)
   - Distinction from other structures (garages, sheds, pools)

2. Tree overhang analysis: Examine all trees near the primary residence:
   - Identify any trees whose canopy extends directly over the roof
   - Estimate the share of roof covered, in bands
     (0-25%, 25-50%, 50-75%, 75%+)
   - Note particularly dense areas of overhang

3. Fire risk assessment: For any overhanging trees, evaluate:
   - Wildfire vulnerability (ember catch points, continuous fuel
     paths to the structure)
   - Proximity to chimneys, vents, or other roof openings if visible
   - Branches that bridge wildland vegetation and the structure

4. Defensible space identification: Assess the property's vegetation:
   - Do trees form a continuous canopy over or near the home?
   - Note fuel ladders (vegetation carrying fire from ground
     to tree to roof)

5. Fire risk rating: Assign a rating from 1-4:
   - Rating 1 (Low): No overhang, good defensible space
   - Rating 2 (Moderate): Minimal overhang (<25% of roof),
     some separation between canopies
   - Rating 3 (High): Significant overhang (25-50%), connected
     canopies, multiple vulnerability points
   - Rating 4 (Severe): Extensive overhang (>50%), dense
     vegetation against the structure

For each step (1-5), write one sentence summarizing your findings,
and make your final response the numerical rating.
```

Notice the transferable pattern. You anchor on a reference object — the residence — and measure everything relative to it. You examine specific features with estimation bands instead of exact figures, because CLD can judge "about a third" far more reliably than an exact percentage. You reason about mechanisms before mapping findings onto a pre-defined scale whose levels are anchored in observable conditions. And you fix the output format: one summary sentence per stage, ending with the numeric rating. That format does quiet work — it forces the analysis to happen before the verdict, makes each stage auditable by a human reviewer, and leaves a parseable rating at the end for downstream systems.

Swap satellite photos for product images, document screenshots, or factory-floor cameras and the skeleton holds.

This detailed prompt guides CLD through a systematic analysis, resulting in much more accurate and useful assessments than a simple request would provide.

Remember: the same prompting techniques that work for text apply to images. Invest time in crafting detailed, structured prompts rather than relying on simple questions if you want reliable results.

## Key takeaways

- Images are content blocks alongside text; send them base64-encoded or by URL, labelled when there are several.
- Mind the limits — image count, 10 MB post-encoding size, dimension caps — and the dimension-based token cost; resize deliberately.
- Vision accuracy is prompt engineering: prescribe a methodology, decompose into steps, and use one-shot image examples.
- For judgment tasks, define the rating scale with observable anchors and fix the output format so analysis precedes the verdict.
- Estimation bands beat false precision for visual quantities CLD cannot measure exactly.

---

**Previous:** [Lesson 39: Extended thinking](../39-extended-thinking/README.md) · **Next:** [Lesson 41: PDF support](../41-pdf-support/README.md) · [Back to module overview](../../README.md)
