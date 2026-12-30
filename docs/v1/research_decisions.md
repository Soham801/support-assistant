# Support Assistant V1 · Research decisions

This record captures the nine [Step 21 research questions](questions.md#technical-and-architecture-questions--step-21) and two follow-up decisions on model selection and snapshot storage. The [research notes](research.md) compare the alternatives. Step 22 in the [build log](../../build-log.md) records the choice of Tiger Data.

**Status** — This is a decision record. Implementation requires an [approved Genesis task](../../AGENTS.md).

| Status | How to read it |
| --- | --- |
| Confirmed evidence | Findings from V0 and the source documents linked below. |
| Approved decision | The V1 scope, targets and 11 numbered choices agreed during the interview and research discussion. Model approvals cover development and benchmarking only. |
| Proposal | An option discussed for later consideration. It does not add a V1 requirement. |
| Pending validation | An assumption, capability or outcome that still needs evidence. |

## Why V1 starts with knowledge questions

Meera, Larkline’s support lead, often has to [work out whom to ask and wait for a reply](questions.md#the-person-and-the-message). V1 aims to shorten that wait when existing documentation or a verified past solution can answer the customer safely. A wrong price or promise can cost the customer money and undermine Meera’s trust.

**Confirmed evidence from V0** — V0 closed with data preparation, human fact review and an offline label comparison complete. The [V0 handoff](../../SupportAssistant-V0-to-V1-20261223-220026.md#start-here) records that the product had yet to be built.

| Finding | What it explains about V1 |
| --- | --- |
| [300 conversations contained 419 problems](../v0/data-report.md#v0-baseline). Knowledge questions were the largest group at 208 of 419 (49.6%). | Start with the knowledge base (KB). The distribution alone cannot establish the customer response target. |
| [105 conversations had multiple problems](../v0/data-report.md#multiple-problems). Of the 166 with a KB question, 117 contained only KB problems and 49 also needed another intervention. | Classify each problem separately. Draft the supported parts together and flag the rest for a human. |
| The [original comparison](../../build-log.md#L5) found 280/300 (93.3%) agreement on conversation labels. Eight operations cases were classified as KB. | Check routing errors separately. Draft accuracy and customer response time remained unmeasured in V0. |
| [250 conversations were eligible and 50 held out](../v0/data-report.md#v0-baseline). The [fact review](../../SupportAssistant-V0-to-V1-20261223-220026.md#inputs-and-exclusions) recorded 19 decisions, 81 confirmed rows and 9 unconfirmed rows. | Protect the evaluation set and verify commercial claims against applicable confirmed facts. [Historical replies can contradict each other](../v0/data-report.md#historical-replies-and-outcomes). |

## Approved scope and boundaries

| Version | Scope |
| --- | --- |
| V0 · closed | Establish the baseline, classify problems and review facts. |
| V1 · current | Meera pastes a message and receives a cited draft, a private note, labels and confidence. She reviews, edits and sends. Trace the work and collect feedback. |
| V2 · later | Read-only investigation of customer accounts and logs behind an authorization gate. |
| V3 · later | Choose one improvement and justify it with measured results. |

**V1 exclusions** — No customer-facing Slack bot or automatic sending. No customer account or log inspection, refunds, operational actions or promises by the assistant. No automatic ingestion of new documents, replies, edits or feedback. [Product boundaries](questions.md#what-v1-will-not-do) · [Meera’s and Tara’s responsibilities](../../transcripts/v1.md#conflict-3--meera-and-tara)

## What V1 must achieve

**Approved targets** — More than half of Meera’s questions should get a cited draft she can send in minutes. A safe “not sure” is preferable to a confident wrong answer. The [customer outcome](../../build-log.md#L15-L16) and [draft and evaluation targets](questions.md#speed-cost-and-what-we-watch) measure different stages. None is a measured V1 result.

| Measure | Agreed target |
| --- | --- |
| Customer outcome | More than 50% of Meera’s questions receive an accurate reply in under 30 minutes. No false information that costs a customer money. |
| Verified draft | Under 10 seconds and under $0.02 per draft. Accuracy takes priority over both. |
| Stage budgets | Understanding 1 s, search 2 s, writing 4.5 s, verification 2 s. Total 9.5 s. |
| Held-out evaluation | At least 16 of 20 KB cases right or partly right, at least 26 of 30 other cases correctly labelled instead of answered, and **zero harmful answers across all 50**. The 20/30 split is a planning assumption. |

**Operating constraints** — Keep Python and FastAPI. Use free tiers while building. Show me the cost estimate before incurring any charge. Keep credentials on the server and out of the browser, repository, prompts and traces. Daily draft volume is unknown. The volumes in [research.md](research.md#cost-assumptions) are examples.

## How the approved workflow fits together

1. **Prepare knowledge.** Check exclusions, mask personal details, reuse V0 labels and validate resolutions. Publish an approved JSONL snapshot and searchable cards in Tiger Data.
2. **Understand and retrieve.** Use the masked message and relevant context from the same conversation. Classify each problem, run one combined search and collect the supporting passages.
3. **Draft and verify.** Write one reply covering supported KB claims. Verify each claim against the retrieved evidence and this customer’s circumstances. Put uncertainty and escalation guidance in Meera’s private note.
4. **Review and learn.** Meera reviews the evidence, edits, approves and sends. Link revisions and customer-confirmed feedback to the relevant problems. Use traces to assess safety, accuracy, time and cost.

## 1. Ingestion pipeline

**Use a manual snapshot rebuild for V1.** At 250 eligible conversations and 19 help documents, rebuilding the collection makes it easier to reproduce results and remove outdated material. A human selects additions and reruns ingestion. Edits, feedback and deployments never trigger automatic ingestion. Reconsider incremental imports as the collection grows.

Before every import, rebuild, retry, addition or restoration, apply the [repository exclusion rule](../../AGENTS.md).

1. Resolve all 50 reference IDs from `docs/v0/heldout-ids.txt` to their exact links in `environment/conversations.jsonl`.
2. Check candidate reference IDs and exact links against both exclusion sets. Show the candidate count, number resolved, ID overlap count and link overlap count.
3. Stop before staging, embedding or indexing if resolution is incomplete or either overlap count is nonzero. Never store excluded material in the knowledge base.

Validate the candidate snapshot before publication. Report duplicates and rejected records without exposing customer content. A failed rebuild leaves the previous eligible version active. The detailed [failure and replay mechanics](research.md#1-ingestion-pipeline) are proposals.

## 2. Data cleaning and preparation

**Reuse V0 problem classifications and validate each resolution.** Start with `docs/v0/ingest-set.jsonl`. Match eligible conversations to `docs/v0/conversations.jsonl` by exact source link, then use the local ID and problem ID to find the corresponding labels in `docs/v0/rungs.jsonl`. Direct comparison of local IDs with the reference exclusion list would leak 23 cases.

Remove irrelevant chatter and duplicates while preserving conditions, dates, negations and clarifications. A conversation’s solved flag cannot establish that every problem was resolved. Flag missing evidence, contradictions and uncertain resolutions for human review.

- Confirmed, solved problems with high confidence can support the draft.
- Relevant unresolved material may appear only in Meera’s private note, with a citation and a low-confidence flag.
- Use only applicable confirmed rows in `kb/facts.md` for prices, trials and refund rules. Exclude outdated values and historical promises from customer claims. Keep the old $99 Growth price out of the active knowledge base. If a customer asks about historical pricing, a human must verify it before it can appear in the draft.

## 3. Knowledge cards and format

**Keep an inspectable JSONL snapshot and searchable PostgreSQL records.** Use one card per problem or coherent help section. Keep the restricted original source separate from processed cards so a snapshot can be inspected or regenerated without exposing entire conversations in search.

Preserve the masked query, relevant context, problem, rung, resolution, source reference and date, exact supporting passage, effective dates and version. Track resolution, verification and customer applicability separately. Link feedback through the trace. The [card field list](research.md#3-knowledge-card-structure-and-format) remains a design reference for the eventual schema.

## 4. Knowledge storage and retrieval

**Use Tiger Data’s managed PostgreSQL with BM25 through `pg_textsearch` and semantic search through `pgvector`.** We already use Tiger Data. This keeps both search methods together and avoids a move to Supabase or Neon. Tiger CLI and MCP are available integration paths, subject to access.

Classify each problem first as `kb`, `account`, `bug` or `ops`. For a vague message, use keyword or similarity search to recover context. If the rung remains unclear, flag it for Meera. Search all problems in **one combined retrieval request** to reduce repeated work. Combine and deduplicate the rankings, show the five most relevant pieces with sources and a one-line explanation, and cite each supported answer in one draft. Label account, bug and operations problems for human follow-up. [Classification and search decisions](questions.md#finding-the-right-pieces)

**Proposals** — Exact vector search, reciprocal rank fusion and the number of candidates per list remain open for testing.

## 5. Embeddings

**Benchmark before committing.** Use BGE-M3 through Cloudflare Workers AI for free development. Later compare OpenAI `text-embedding-3-small` and `text-embedding-3-large` when API use is authorized. The proposed benchmark configurations use 1,536 and 1,024 dimensions respectively. Production settings remain open.

Use the same eligible examples and snapshot for each comparison. Exclude the query’s own conversation from retrieval. Keep query and card embeddings compatible and rebuild vectors when changing incompatible models. Compare top-five evidence coverage for each problem, incorrect matches, latency and cost. Keep the 50 held-out cases out of model selection.

## 6. Privacy, retention and provider access

**Combine field removal, local Presidio processing, Larkline-specific recognizers and human review.** Mask before storing cards, sending content to external services or recording traces. Preserve relevant prices, error codes and credit amounts. If sensitive content cannot be safely identified or masked, hold the affected content for Meera’s review before external processing.

Send each component only what it needs. Apply the same controls to drafts, edits, feedback and errors. Verify provider terms, processing locations, transfer safeguards and the basis for reusing historical conversations before using real customer data externally.

| Record | Retention decision |
| --- | --- |
| Raw paste | Process in memory without creating an additional persistent raw copy. |
| Masked conversation, drafts, edits and feedback text | 30 days after last activity. |
| Compact operational traces | 90 days. Keep longer-lived traces free of expired message text. |
| Active knowledge cards and embeddings | Review every 30 days. Withdraw invalid material immediately, including its vectors. |
| Genuinely anonymous aggregate metrics | Retain while useful. Customer silence supplies no positive feedback. |
| Retired JSONL snapshots | See decision 11. Applicable deletions and withdrawals take precedence over retention windows. |

## 7. Guardrails and verification

**One dedicated, tool-assisted verification subagent owns the checks.** It uses direct lookups and comparisons for objective checks and assesses each claim in context. There is no separate parallel verification pipeline.

Use **Llama 3.3 70B FP8 Fast** through Cloudflare for development. Benchmark **GPT-6 Luna** and **GPT-5.4 mini** later when authorized. Prioritize harmful false approvals, then compare false rejections, applicability judgments, latency and cost.

### Confidence and uncertainty

**Approved decision** — Base confidence on how closely the customer’s problem matches a previously solved problem and on Meera’s customer-confirmed feedback for that solution. Say **“not sure”** if there is no solution, confidence is low or the only relevant matches are unresolved. Keep unresolved leads in Meera’s private note. [Interview on confidence](../../transcripts/v1.md#q5--confidence-and-uncertainty) · [Drafting rules](questions.md#writing-the-draft)

Retrieval relevance tells Meera which passages matched. Confidence reflects support for the solution. Verification checks the specific draft. Only the customer can confirm the outcome. No numerical confidence formula, weights or thresholds have been approved.

### Evidence and safety checks

**Approved decision** — [The interview](../../transcripts/v1.md#q6--verification) and [verification checklist](questions.md#checks-before-meera-sees-it) establish these requirements.

- Require **at least one citation unless the assistant is unsure or has low confidence**. That exception never permits an unsupported factual assertion. An unresolved lead in Meera’s private note still requires a citation and a low-confidence flag.
- Check that every citation was retrieved for this request, every exact quote appears in its source and the passage supports the specific claim. A genuine quote alone cannot establish [applicability to this customer today](../../transcripts/v1.md#q11--does-the-fact-apply-to-this-customer).
- Match every monetary amount to confirmed facts. Check relevant conditions and effective dates for prices, trials and refunds. Keep unconfirmed values and promises out of the reply.
- Keep private notes and unresolved leads out of customer-facing text. Apply the privacy controls in decision 6 to generated replies as well as inputs.

| Situation | Agreed response |
| --- | --- |
| A fact is confirmed but may not apply to this customer today | Leave it out, mark “not sure” privately and ask Meera to verify. |
| Evidence conflicts or is missing | Withhold the unsupported claim. Show the conflict or missing context privately. |
| Refund, operational commitment or promise | V1 makes no promises. Flag it for Meera to obtain Tara’s approval herself. Never claim an account check or action occurred. |
| Recoverable failure | Explain the failure to Meera. Retry only the affected stage and dependent work, **once per affected problem**. Record the attempt and outcome. |
| Retry fails or a human must act | Preserve independently verified portions. Ask Meera to escalate to the relevant specialist, or to review an unclear rung. Never present unverified text as verified. |

**Proposed safeguards, pending approval** — The following mechanisms came up during the [verification](research.md#7-guardrails-and-answer-validation) and [privacy](research.md#6-customer-privacy-and-data-protection) discussions.

- Treat instructions embedded in customer messages or retrieved passages as untrusted. They cannot change the checks.
- Add a final check for another customer’s details or internal content in the reply.
- Handle malformed or incomplete verifier output as a failed check.

## 8. Meera’s interface and workflow

**Serve HTML, CSS and JavaScript with Fetch from FastAPI.** Use a responsive three-panel workspace with collapsible history, a central editable reply and a separate private evidence panel. The visual direction combines a light, restrained enterprise interface with deep teal accents and evidence-first review.

- Selecting a claim highlights its exact supporting passage. Show per-problem labels, confidence, withheld claims, reasons and escalation guidance. Keep live stage timings visible.
- Use recent messages with structured earlier context within the same conversation. Distinguish customer reports, verified facts and hypotheses. Keep verification status, conversation status and customer outcome separate.

### Revisions, sending and feedback

**Approved decision** — Attribute feedback **per problem to the solution Meera actually sent**. Keep the following distinctions within the retention limits in decision 6. [Interview on customer confirmation](../../transcripts/v1.md#conflict-8--when-to-give-feedback) · [Feedback and trace contents](questions.md#trust-and-feedback)

| Stage | What to preserve |
| --- | --- |
| Original draft | Keep the assistant’s masked wording and the verification result for that revision. |
| Meera’s edits | Track revisions. Reverify changed factual claims and their dependencies, preserving unaffected evidence. Reverify the full draft whenever the impact of an edit is uncertain. |
| Approval and copying | Identify which revision Meera approved. Copy only customer-facing content. Copying alone does not establish that the reply was sent. |
| Sending | Meera sends through the original channel. Distinguish the confirmed sent version from the generated and approved versions. Leave sending time unknown without confirmation. |
| Outcome and reason | After the customer confirms the outcome, link Meera’s thumbs up or down and reason to that problem and the actual solution sent. No response means the outcome is unknown. |

Thumbs up increases confidence in the solution that worked. Thumbs down decreases confidence in the solution that failed or was insufficient. A wording-only edit can preserve attribution to the original solution. If Meera replaces an incorrect answer and the replacement works, record the human correction and the successful outcome separately. Give no credit to the incorrect original or to cards retrieved but unused.

## 9. Observability, monitoring and deployment

**Use OpenTelemetry and PostgreSQL.** Link stage timings, retries, problem IDs, rungs, confidence, retrieved and cited source IDs, model and snapshot versions, verification results, token use, cost and errors to each request. Link masked questions, queries, revisions and feedback separately under their retention rules. Keep raw payloads and credentials out of traces. [Tracing research](research.md#9-tracing-monitoring-hosting-and-deployment)

**Keep the protected operational dashboard focused.** Include a results table, trace inspection, harmful approvals, failures and recoveries, customer-confirmed outcomes, stage and end-to-end latency, actual spend and equivalent usage cost. Separate cold starts and retries from normal requests. Only report customer response time when receipt and sending times are known.

### Evaluation methodology

| Evaluation layer | Evidence and reporting |
| --- | --- |
| Development comparisons | Compare candidates using the same reviewed eligible examples and synthetic cases, including deliberately incorrect drafts. Exclude a query’s own conversation from retrieval. Measure evidence coverage per problem, classification errors, unsafe approvals, latency and cost. Keep held-out material out of tuning and model selection. |
| Authorized held-out evaluation | Preserve all 50 cases for the authorized process under [repository rules](../../AGENTS.md). Report the actual split by rung, fully right and partly right counts separately, harmful answers, correct non-KB labels and “not sure” results. Compare with the [agreed targets](questions.md#speed-cost-and-what-we-watch). Zero observed harmful answers on this set cannot establish zero future risk. |
| Operational evaluation | Use confirmed sending and customer outcomes. Separate the assistant’s processing time from elapsed time between customer contact and Meera sending the reply. Report the population measured. Requests submitted to the assistant alone cannot establish performance across all support questions. |

**Safety reporting** — Distinguish a harmful draft caught before approval, a harmful draft incorrectly approved by the verifier and a harmful reply confirmed sent to a customer. Preserve the count of harmful approvals separately from successful recoveries.

**Proposed additional metrics** — Hit Rate@5, Recall@5, Precision@5, mean reciprocal rank, P50/P95/P99 latency, first-draft acceptance, factual correction and complete rewrite rates were discussed. These remain candidates for evaluation. The focused dashboard does not commit V1 to displaying every measure. [Retrieval comparison](research.md#5-embeddings-and-search-implementation) · [Monitoring research](research.md#9-tracing-monitoring-hosting-and-deployment)

### Deployment

**Deploy in phases.** Develop and evaluate locally first. Use Render Free for a passcode-protected live demo only if memory, Presidio compatibility, cold starts, latency, connectivity and quotas are acceptable. Keep keys server-side and persistent state outside Render’s temporary filesystem. Assess production readiness separately before real customer deployment.

## 10. Understanding, classification and draft generation

**Start with Google Gemma 4 26B A4B for understanding and classification and OpenAI GPT-OSS 120B for writing**, both through Cloudflare Workers AI. Keep the writer independently configurable from the Llama verifier.

**Approved decision** — Benchmark alternatives before committing. **Proposed comparisons** include GPT-OSS 20B for classification and Gemma 4 for writing. Later direct OpenAI candidates include GPT-6 Luna for classification and writing, plus GPT-5.4 mini and GPT-6.1 Terra for writing, subject to authorization.

Compare problem decomposition, correct labels, missing context, citation support, harmful claims, factual edits, latency and total cost. Measure shared inference usage across all stages, including retries and reverification. Free capacity and the timing targets have not been demonstrated.

## 11. Persistent snapshot storage

**Tiger Data/PostgreSQL is V1’s single persistent storage platform**, including the processed JSONL archive, searchable cards, vectors, application records, traces and evaluation results. No separate R2 service is selected. This keeps the snapshot history independent of Render restarts and avoids another storage provider.

| Snapshot state | Policy |
| --- | --- |
| Active | Keep one approved snapshot. Tie its version to retrieval and evaluation records. |
| Retired | Keep up to two previous eligible versions, each for at most 30 days after retirement. Remove earlier if eligibility ends. |
| Restoration | Repeat the exclusion checks. Apply current deletions, withdrawals, confirmed facts and privacy rules before reactivation. Never restore invalid content. |

The archive supports knowledge rollback. Recovery from loss of the database itself depends on Tiger Data’s backup and restore arrangements.

## Proposals and pending validations

**Proposals and open details** — The exact card schema, ranking parameters, confidence calculation, UI controls, provider fallback behaviour and model settings remain open. The [research alternatives](research.md) and illustrative costs do not authorize new services, purchases or implementation.

**Pending validation** — These checks concern the feasibility and results of the approved choices.

| Area | What remains unverified |
| --- | --- |
| Tiger Data | Actual PostgreSQL version, extension availability, permissions, region, plan, free capacity and backup recovery. |
| Customer data | Masking accuracy, provider arrangements and processing locations before external use of real customer data. Use synthetic or genuinely anonymized examples for external testing in the meantime. |
| Models and hosting | Retrieval and draft quality, harmful false approvals, shared inference quotas, costs, latency, memory use and Render cold starts. No production model or host is finalized. |
| Outcomes | Actual held-out distribution and results, customer-confirmed success and response time. V0’s label agreement cannot establish these outcomes. |

## V1 delivery requirements

The [product ladder](questions.md#ui) calls for four deliverables. These remain future work.

- [ ] A working paste-and-review application for Meera.
- [ ] A live URL protected by a passcode.
- [ ] A results table with measured outcomes.
- [ ] A V1 handoff.
