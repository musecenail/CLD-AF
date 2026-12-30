# 4.5 Design efficient batch processing strategies

> **Source:** Task statement 4.5 from the official exam guide for [CLD Certified Architect – Foundations](https://anthropic-partners.skilljar.com/CLD-certified-architect-foundations-certification). These are original study notes written to teach the material; they are not Anthropic's text.

[← Module overview](../../README.md)

## Objectives

By the end of this lesson you should be able to:

- Match workloads to the synchronous API or the Message Batches API based on whether anyone is blocked waiting.
- Plan submission frequency against a deadline using the worst-case processing window, not the typical one.
- Design self-contained batch requests, since no multi-turn tool calling happens inside a batch.
- Use `custom_id` to match results, resubmit failures individually, and chunk oversized inputs.
- Validate a prompt on a sample before committing volume, and handle partial failure without redoing the whole batch.

## The trade: patience for price

Not every workload needs an answer in seconds. Overnight reports, weekly code-quality audits, nightly test generation, bulk document extraction, backfilling metadata over an archive — nobody is staring at a spinner for these. The **Message Batches API** prices that patience: roughly **50% lower cost** than synchronous calls, in exchange for a processing window of **up to 24 hours** with no guaranteed latency inside it. Most batches finish far sooner, but "usually fast" is not a plan; the window is the contract.

The matching rule is correspondingly simple:

| Workload | Route | Why |
| --- | --- | --- |
| Pre-merge check a developer waits on | Synchronous | A human is blocked; latency is the product |
| Interactive assistant, live support drafting | Synchronous | Conversation cannot wait hours |
| Nightly audit over the whole codebase | Batch | Deadline is morning, volume is large |
| Extracting 50,000 archived invoices | Batch | Nobody waits per document; cost dominates |
| Weekly report generation | Batch | Fixed schedule, tolerant window |

At volume, the savings are not marginal. A nightly job that costs a meaningful line item synchronously costs half in batch, every night, forever — which is why batch design is an architecture decision, not a billing trick. The reverse error also exists: putting a blocking workflow on batch to save money, then discovering the "savings" were paid in developer idle time.

## Plan timing against the worst case

Submission frequency is arithmetic: your deadline minus the 24-hour worst case is the slack you can spend accumulating work. If results are due within 30 hours of the underlying events and a batch can take 24, you have 6 hours of slack — submitting every 4 hours keeps even the worst case inside the deadline, while submitting once a day guarantees eventual breaches. If your deadline is tighter than 24 hours from submission, batch cannot promise it at all; either renegotiate the deadline, split the workload (urgent slice synchronous, bulk in batch), or accept a probabilistic SLA with eyes open.

```python
def max_submission_interval_hours(deadline_hours, window_hours=24):
    """How often you must submit so the worst case still lands."""
    slack = deadline_hours - window_hours
    if slack <= 0:
        return None  # Batch cannot guarantee this deadline.
    return slack  # Submit at least this often; add margin in practice.

# Due in 30h -> submit at least every 6h (choose 4h for margin).
# Due in 20h -> None: use synchronous, or split urgent from bulk.
```

Build margin in. The calculation assumes submission itself is instant and results processing takes no time; neither is true, and the first breach will teach you that at the worst moment.

## Self-contained requests only

A batch request is a single, complete message exchange — there is no conversation inside it. That means **no multi-turn tool calling**: the model cannot call a tool, receive a result, and continue within one batch request. Every request must carry everything it needs up front: the document, the instructions, the schema, any reference data the synchronous version would have fetched mid-conversation.

This constraint reshapes design in a healthy way. Workflows that "look things up as needed" must be restructured into a fetch phase (your code gathers context) and a judgment phase (the batch request reasons over it). If a task genuinely needs iterative tool use — explore, then decide what to explore next — it does not belong in batch as-is; either keep it synchronous or decompose it into staged batches where each stage's outputs feed the next stage's requests.

Structured output still works: a batch request can include tools and a forced `tool_choice` exactly as a synchronous one does, so schema-enforced extraction (Lesson 4.3) batches cleanly. What you lose is iteration, not structure — which is another reason validation design matters: a failed extraction in batch cannot be retried conversationally, so failures get collected and resubmitted as a follow-up batch or routed to review (Lesson 4.4).

## `custom_id`: identity for every request

Every batch request carries a `custom_id` you choose. It is the thread connecting results back to inputs, and it enables the three operations that make batch operations sane:

- **Matching.** Results arrive as a set, not in submission order; `custom_id` maps each response to its document, ticket, or file.
- **Individual resubmission.** When some requests fail — an oversized document, a transient error — resubmit only those, identified by `custom_id`, instead of paying to redo thousands of successes.
- **Chunking.** A document too large for one request can be split, each chunk carrying a derived ID (`invoice-8841/part-2`), processed independently, and reassembled by your code.

```python
requests = [
    {
        "custom_id": f"invoice-{inv.id}",
        "params": {
            "model": "CLD-sonnet-4-5",
            "max_tokens": 1024,
            "tools": [extract_invoice_tool],
            "tool_choice": {"type": "tool", "name": "extract_invoice"},
            "messages": [{"role": "user",
                          "content": f"Extract this invoice:\n\n{inv.text}"}],
        },
    }
    for inv in invoices
]
batch = client.messages.batches.create(requests=requests)
# Later: iterate client.messages.batches.results(batch.id);
# each result carries custom_id and either a message or an error.
```

Make `custom_id` meaningful and stable — derived from your own record IDs, not counters — so a result file found weeks later still explains itself.

## Sample first, then volume

The expensive batch failure is not a crash; it is a systematic prompt flaw discovered after 10,000 documents: a field consistently misread, a category consistently misapplied. You pay for the batch, pay again to redo it, and lose a day. The defense is boring and total: run the exact prompt and schema over a representative sample first — fifty documents, synchronously or as a small batch — validate the outputs, fix what breaks, and only then commit volume. Maximize first-pass success before scale, because at scale every flaw is multiplied and every fix is a re-run.

The same discipline applies to changes. A prompt tweak that "obviously helps" gets the sample treatment too; batch workloads have no user in the loop to notice regressions, so your sample set is the only witness.

## Failure modes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Deadline breached despite "usually fast" batches | Planned on typical latency | Plan submission frequency against the 24-hour worst case, with margin |
| Blocking workflow crawling | Interactive work routed to batch for savings | Synchronous for anything a human waits on |
| Requests failing for missing context | Assumed mid-request tool lookups | Make each request self-contained; fetch context in your code first |
| Whole batch redone for a few failures | No per-request identity | `custom_id` on everything; resubmit failures individually |
| Systematic flaw found after 10,000 docs | No sample validation | Prove the prompt on a representative sample before volume |

## Key takeaways

- Batch trades latency for roughly half the cost: blocking work stays synchronous, patient work belongs in batch.
- Plan submission frequency from deadline minus the 24-hour worst-case window — never from typical speed.
- Batch requests are self-contained; there is no multi-turn tool calling inside a batch, though schema-enforced extraction works fine.
- `custom_id` enables result matching, individual resubmission, and chunking of oversized inputs.
- Validate prompts on a sample before volume; at scale, flaws multiply and fixes mean re-runs.

---

**Previous:** [4.4 Implement validation, retry, and feedback loops for extraction quality](../04-4-4-validation-retry-feedback/README.md) · **Next:** [4.6 Design multi-instance and multi-pass review architectures](../06-4-6-multi-pass-review/README.md) · [Module overview](../../README.md)
