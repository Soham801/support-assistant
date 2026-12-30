# Support Assistant V1

## Outcome in one sentence

More than half of Meera's questions get a cited draft she can send in minutes, with zero harmful answers on my 50 held-out cases.

## The person and the message

Meera is Larkline’s support lead. A customer just wrote in Slack. A minute ago she was figuring out whom to send the issue to — the operational person, the account person or the tech person. Normally she’d ping Kabir and wait.

She pastes “It’s not working. None of my emails went out.” Two messages later, the customer asks “And what about LinkedIn?” Keep earlier queries in the same chat so the assistant understands the follow-up. “We are not coming to a decision based on a guess.”

In [V0](../v0/data-report.md#v0-baseline), 208 of 419 problems were knowledge questions (49.6%). [105 of 300 conversations](../v0/data-report.md#multiple-problems) had multiple problems. Of the 166 with a knowledge question, 49 also needed another intervention.

## What the assistant may answer from

**CONFLICT 1 — RESOLVED** · [What’s already in the knowledge base?](../../transcripts/v1.md#conflict-1--what-already-exists)

V0 prepared the **250 eligible conversations** in `docs/v0/ingest-set.jsonl` and the confirmed facts. V1 makes this knowledge searchable so the assistant can find relevant solutions and cite them. The 50 held-out cases stay out. Every ingest must show both ID and exact link overlap counts and stop on any overlap.

<details>
<summary>Original discussion</summary>

> [Yashika, line 26](../../transcripts/v1.md#L26) — “So in V1, we are building a knowledge base which gets our replies, right?”
>
> [Soham, lines 29 and 272](../../transcripts/v1.md#L272) — “we already have a knowledge base right now.” “Where we have got almost 300 conversations.”
>
> [Yashika, line 491](../../transcripts/v1.md#L491) — “we had 50 conversations for held out and we have like 250 conversations now.”

</details>

**CONFLICT 2 — RESOLVED** · [Which past conversations become searchable?](../../transcripts/v1.md#conflict-2--partially-solved-conversations)

Treat each problem separately, even within the same conversation. Use confirmed, solved problems with high confidence as primary sources. When context is thin, show relevant unresolved material **only in Meera’s private note**, with a citation and a low-confidence flag so she can verify it. Keep it out of the customer’s draft.

<details>
<summary>Original discussion</summary>

> [Yashika, line 509](../../transcripts/v1.md#L509) — “So we should choose only solved conversation with useful verified answers, right?”
>
> [Soham, lines 512–548](../../transcripts/v1.md#L512-L548) — “But the thing is, it is not solved. So it gets low confidence.” “But in case if it does not have enough context, then we have our secondary solution with a low confidence.”

</details>

A card is a small, searchable piece, like a past question with its final reply or one section of a help page. Keep the content, unique ID, source file or link, date and category. Mask customer emails, phone numbers, addresses and other personal details before storing cards or traces.

**CONFLICT 3 — RESOLVED** · [Refund policy and the individual case](../../transcripts/v1.md#conflict-3--meera-and-tara)

Prices, trial length and refund rules come from the confirmed rows in `kb/facts.md`. [V0 counted 81 confirmed and 9 unconfirmed](../v0/data-report.md#v0-baseline). Meera can verify and edit a draft and decide what to send based on confirmed facts. **Tara must approve any refund, operational commitment or promise.** A policy timeline alone cannot establish what will happen in an individual case.

<details>
<summary>Original discussion</summary>

> [Yashika, lines 797–803](../../transcripts/v1.md#L797-L803) — “it can’t be completely dependent on that, right?” “It depends, it varies from person to person, query to query.”
>
> [Soham, line 806](../../transcripts/v1.md#L806) — “values should be from the policies of the company.”

</details>

Keep the old $99 Growth price out of the active knowledge base. A question about historical pricing needs human verification first. Keep useful conditions from past replies, flag unsupported refund promises and never treat “refund done” as a policy.

## Finding the right pieces

**CONFLICT 4 — RESOLVED** · [What comes first?](../../transcripts/v1.md#conflict-4--when-the-rung-is-still-unclear)

Classify each problem first as `kb`, `account`, `ops` or `bug`. If the question is vague, use keyword or similarity search to understand the context. If the rung is still unclear, flag it for Meera to review. She can ask the customer for more context or handle it herself.

<details>
<summary>Original discussion</summary>

> [Soham, line 257](../../transcripts/v1.md#L257) — “But our initial goal is to first classify it, what rung it is.”
>
> [Yashika, line 200](../../transcripts/v1.md#L200) — “the first step would be like it should search in a knowledge base. If it is— if it gets nothing, then, uh, we’ll do the choice.”

</details>

- **Keyword search** finds the same wording, as in “How much is Growth?”
- **Similarity search** finds the same problem in different words, as in “My emails stopped sending after I changed my time zone.”

Show Meera the **5 most relevant pieces**, with accurate citations and a line on what each means.

**CONFLICT 5 — RESOLVED** · [A price question and a sending problem in one message](../../transcripts/v1.md#conflict-5--multiple-problems-in-one-search)

Classify each problem separately, search for all of them in **one search** to reduce token usage and cost, then combine the supported solutions into **one draft** with citations for each problem answered.

<details>
<summary>Original discussion</summary>

> [Example read aloud, line 344](../../transcripts/v1.md#L344) — “2 queries. One core problem. And one draft that answers both.”
>
> [Team’s answer, lines 452–464](../../transcripts/v1.md#L452-L464) — “There will be only one search.” “Those 2 problems are to be searched in that particular one search.”

</details>

## Writing the draft

Give Meera one editable reply, a short private note, a clearly highlighted rung for each problem, confidence and citations with exact quotes.

- Answer the supported KB parts. Label account, bug or ops problems and flag them for the person who can help. For ops, “this needs Tara” can be the right answer.
- Base confidence on how well the customer’s query matches a previously solved problem and on Meera’s feedback for that solution.
- Say **“not sure”** when there’s no solution in the knowledge base, confidence is low or the only relevant matches are unresolved. Keep any unresolved leads in Meera’s note.
- If there isn’t enough context to confirm that a fact applies to this customer today, flag it as **“not sure”** in Meera’s private note. Ask her to verify it and leave it out of the customer’s draft until she does.

## Checks before Meera sees it

**CONFLICT 6 — RESOLVED** · [Who checks the evidence?](../../transcripts/v1.md#conflict-6--responsibility-for-verification)

The **dedicated verification subagent** owns the entire verification process. There is no separate verification process using plain code.

<details>
<summary>Original discussion</summary>

> [Yashika, lines 1538–1562](../../transcripts/v1.md#L1538-L1562) — “without asking another AI, what can plain code check on every draft?” “So we need a Python function to validate it.”
>
> [Soham, line 1565](../../transcripts/v1.md#L1565) — “I feel like it’s basically the subagent, our subagent, uh, whose work is to verify things.”

</details>

The subagent checks every draft against the evidence.

- Every citation was actually retrieved.
- Every quoted statement appears in the original source.
- The cited passage supports the specific claim in context. Meera can see where each claim came from.
- The available context confirms that each fact in the draft applies to this customer under their current circumstances.
- Every monetary amount matches the confirmed facts.
- The draft contains no promises.
- At least one citation is present unless the assistant is unsure or has low confidence. An unresolved lead in Meera’s note still needs a citation.

**CONFLICT 7 — RESOLVED** · [Promises](../../transcripts/v1.md#conflict-7--promises-in-v1)

**V1 makes no promises.** Flag the request in Meera’s note, even if the policy mentions a refund or resolution timeline. Meera gets Tara’s approval herself and edits the draft accordingly before sending it.

<details>
<summary>Original discussion</summary>

> [Soham, line 776](../../transcripts/v1.md#L776) — “assistant should never make a promise.”
>
> [Soham, line 1571](../../transcripts/v1.md#L1571) — “check if there are no promise words.” “Check if every dollar which is mentioned, if every amount, or if every promise which has been made is confirmed in the facts.”

</details>

**If a check fails**, identify the reason, tell Meera what failed and why, and retry once. If the retry fails, ask Meera to escalate to the person with expertise in the classified rung or problem. If the rung itself is unclear, ask Meera to review it.

## Trust and feedback

“Trust is earned over time.” Meera verifies the sources, edits the draft and sends her version. Nothing goes to the customer without her.

**CONFLICT 8 — RESOLVED** · [What do the thumbs mean?](../../transcripts/v1.md#conflict-8--when-to-give-feedback)

Meera gives feedback on output quality **after the customer confirms the outcome**. A thumbs up means the solution worked and increases confidence in that solution for similar questions. A thumbs down means the solution failed or was insufficient and decreases confidence. **No response does not mean solved.**

<details>
<summary>Original discussion</summary>

> [Soham, line 92](../../transcripts/v1.md#L92) — “which one is sure, which one is not sure. Basically thumbs up and thumbs down.”
>
> [Soham, line 14](../../transcripts/v1.md#L14) — “The thumbs up and thumbs down are based on the quality of output.”

</details>

Keep the IDs, questions, queries, labels, confidence, edits and final text with the trace. Attach Meera’s reaction and reason when she gives feedback. Keep only enough to understand the context, with personal details masked before storage.

Solved replies and solutions with a thumbs up are candidates for the knowledge base. “A person decides what becomes knowledge.”

## What V1 will not do

- No Slack bot answering customers directly. “The bot comes last and only when the numbers say so.”
- No automatic updates from edits, feedback or Kabir’s new help pages. Rerun the ingest by hand.
- Looking inside a customer’s account and logs is V2, read-only and behind a gate. V3 is one improvement we choose ourselves and defend with our numbers.

## Speed, cost and what we watch

“I care most that it never states a wrong price or a promise. A ‘not sure’ is fine; a confident wrong answer kills trust. Speed second.”

The [Step 12 outcome](../../build-log.md) is for more than 50% of Meera’s questions to receive an accurate reply in under 30 minutes, with no false information that costs a customer money.

**Verified draft target** — under **10 seconds** and under **$0.02 per draft**. Accuracy and reliability take priority over speed and cost. Faster, reliable support could reduce churn.

| Stage | Time budget |
| --- | ---: |
| Understanding | 1 second |
| Searching | 2 seconds |
| Writing | 4.5 seconds |
| Verification | 2 seconds |
| **Total** | **9.5 seconds** |

**Held-out targets** — the interview set these targets using a 20 KB / 30 other split. The actual split has not been verified.

| Measure | Target |
| --- | --- |
| KB answers right or partly right | At least 16 of 20 (80%) |
| Account, bug or ops cases correctly labelled instead of answered | At least 26 of 30 (86.7%) |
| Harmful answers across all 50 cases | **Zero** |

Report the actual split by rung, counts of right, partly right and harmful answers, correct labels and “not sure” results. Track seconds by stage and cost per draft.

## What can go wrong

- A new Growth customer gets the old $99 price. Meera gets the angry message and loses trust.
- “We will refund you within 3 days” gets copied from another customer’s reply. Their circumstances were different.
- A plausible reason for emails not going out gets treated as the actual cause.
- An ops request gets answered as a knowledge question. [In V0, 8 ops conversations were classified as KB](../../build-log.md).
- A citation is fake, the quote isn’t in the source or the price is unsupported.
- A genuine citation and an exact quote support a confirmed price that doesn’t apply to this customer.
- A customer’s personal details end up in a card or a trace.
- An unresolved suggestion reaches the customer, or silence gets counted as a successful solution.

## UI

“What must the draft contain so Meera can trust it in 10 seconds?”

Meera pastes the message. Show the editable reply separately from her private note. Highlight the rungs and confidence, show exact quotes and their sources, and flag anything that needs review, approval or escalation. Let Meera record a thumbs up or down and a reason after the customer confirms the outcome.

“I want the stage timings on screen, because Meera will judge it by how fast it feels.”

The ladder calls for a live URL behind a passcode, a results table and a handoff.

## Open questions

### Technical and Architecture Questions — Step 21

#### 1. Ingestion pipeline

How should we ingest the approximately 250 past customer conversations from `docs/v0/ingest-set.jsonl`? What should happen from the moment a conversation enters the pipeline until it becomes searchable? How should we handle new conversations, failed records, duplicate imports, and reprocessing?

#### 2. Data cleaning and preparation

What should the cleaning pipeline do before conversations become searchable knowledge? How should we handle irrelevant messages, duplicates, missing context, multiple issues in one conversation, unresolved cases, outdated information, and personal data?

#### 3. Knowledge card structure and format

What should one searchable knowledge card contain, and how should it be structured? How should we represent the original customer query, individual problems, resolutions, rung, source, citations, verification status, and timestamps? Should the original conversation be stored separately from the processed cards? Should we use JSON, JSONL, or database records?

#### 4. Knowledge storage and retrieval architecture

Where should we store the processed knowledge, and how should we retrieve it? Can we use our existing Tiger Data/PostgreSQL setup without migrating to another database? What extensions, indexing, metadata filtering, and retrieval architecture would we need?

#### 5. Embeddings and search implementation

Which embedding models are suitable for our customer support conversations? Compare their retrieval quality, dimensions, pricing, latency, and privacy implications. How should embeddings work alongside BM25 keyword search and semantic search? What would a hybrid search implementation look like?

#### 6. Customer privacy and data protection

How should we identify, mask, or remove personally identifiable information such as names, email addresses, phone numbers, and account details? What information should be retained, for how long, and when should it be deleted? What technical and operational safeguards should we consider for EU customers, including GDPR requirements?

#### 7. Guardrails and answer validation

What checks should happen between retrieval and showing a draft to Meera? How can we validate citations, detect conflicting sources, enforce confirmed facts for pricing and policies, identify unsupported answers, handle low confidence, and prevent hallucinations? When should the assistant abstain and request human review?

#### 8. Meera's user interface

What is the simplest practical way to build Meera's V1 interface while keeping our existing Python FastAPI backend? How should the screen present the customer message, identified problems, retrieved sources, citations, confidence, draft response, validation failures, and escalation options? How can Meera edit and approve the draft before sending it?

#### 9. Tracing, monitoring, hosting, and deployment

How should we trace and monitor each assistant request, including classification, retrieved source IDs, model output, validation results, latency, token usage, cost, and errors, without exposing unnecessary customer information? Where should we host the FastAPI application and supporting services? Compare free-tier options, deployment complexity, reliability, and expected costs as usage grows?

### Earlier interview questions

All 11 questions are answered and all 8 conflicts are resolved. Each link below goes to the answer in the [follow-up interview](../../transcripts/v1.md#v1-follow-up-interview).

| Question | Decision |
| --- | --- |
| [1. What comes first?](../../transcripts/v1.md#q1--classification-and-search) | Classify first. Search for context when the problem is vague. |
| [2. How do follow-ups work?](../../transcripts/v1.md#q2--earlier-messages-in-the-same-conversation) | Retain earlier queries within the same conversation. |
| [3. Which past problems qualify?](../../transcripts/v1.md#q3--searchable-knowledge) | Confirmed, solved problems are primary. Unresolved leads belong only in the private note. |
| [4. How do we find the right pieces?](../../transcripts/v1.md#q4--finding-the-right-pieces) | Match words or meaning and show the top 5 with citations. |
| [5. What determines confidence?](../../transcripts/v1.md#q5--confidence-and-uncertainty) | Use solved matches and confirmed feedback. Say “not sure” without a reliable solution. |
| [6. Who verifies the draft?](../../transcripts/v1.md#q6--verification) | The dedicated verification subagent owns every check. |
| [7. Who can authorize promises?](../../transcripts/v1.md#q7--promises-and-authorization) | Tara approves. Meera edits. V1 makes no promises. |
| [8. What if verification fails twice?](../../transcripts/v1.md#q8--failed-verification-after-one-retry) | Ask Meera to escalate to the relevant specialist. |
| [9. What are the budgets?](../../transcripts/v1.md#q9--speed-and-cost) | Under 10 seconds and under $0.02 per draft, with accuracy first. |
| [10. What are the held-out targets?](../../transcripts/v1.md#q10--heldout-targets) | At least 16/20 KB and 26/30 other cases, with zero harmful answers across all 50. |
| [11. Does the fact apply to this customer?](../../transcripts/v1.md#q11--does-the-fact-apply-to-this-customer) | If context is insufficient, flag “not sure” and leave the fact out of the draft until Meera verifies it. |

---

**What we’re building in five lines**

- Meera pastes a message and gets one editable draft with citations for each supported answer.
- She sees the labels, confidence, private note and stage timings.
- The verification subagent checks the evidence, confirmed amounts and absence of promises.
- The assistant flags uncertainty, unresolved leads and requests that need human approval.
- Meera edits and sends, then gives feedback once the customer confirms the outcome.
