# V0 support conversations

## V0 baseline

| File | What it shows | Your number |
| --- | --- | --- |
| [docs/v0/conversations.jsonl](conversations.jsonl) | Conversations parsed from the raw exports | **300 conversations** across 150 Slack threads, 100 email chains and 50 calls |
| [docs/v0/data-report.md](#rungs-by-problem) | Rung split in order of `kb` / `account` / `bug` / `ops` | **419 problems** — 208 / 67 / 35 / 109 (49.6% / 16.0% / 8.4% / 26.0%)<br>**300 conversations** — 118 / 60 / 30 / 92 (39.3% / 20.0% / 10.0% / 30.7%) |
| [Step 11 score](../../build-log.md) | Agreement with the answer key using one rung per conversation | **93.3%** (280 of 300 conversations) |
| [heldout-ids.txt](heldout-ids.txt) and [ingest-set.jsonl](ingest-set.jsonl) | Conversations reserved for testing and those eligible for ingestion | **50 held out + 250 eligible** |
| [kb/facts.md](../../kb/facts.md) | Facts reviewed by the project owner | **81 confirmed** and 9 unconfirmed |

Across **300 conversations**, customers raised **419 individual problems**. Of these, **208 (49.6%)** were knowledge questions. **54** of those questions appeared alongside a problem that needed investigation, a code fix or staff action.

For example, in C-0137 support checked logs to explain why a campaign had sent nothing. The same customer also asked how to export results to Excel. Standard CSV instructions answered that question.

## Rungs by problem

| Rung | What the customer needed | Problems | Share of 419 |
| --- | --- | ---: | ---: |
| `kb` | Past cases or documentation can answer the question. | 208 | 49.6% |
| `account` | Support needs to inspect customer records or logs. | 67 | 16.0% |
| `bug` | A product defect needs a code fix. | 35 | 8.4% |
| `ops` | A person must approve or carry out an action. | 109 | 26.0% |
| **Total** | | **419** | **100.0%** |

The [source file](conversations.jsonl) contains 150 Slack threads, 100 email chains and 50 calls, totaling 2,283 messages. The [classification file](rungs.jsonl) contains one row per problem in the order the customer raised it. The pair `(id, problem_id)` identifies a row. In this report, C-0057 / 2 means the second problem in C-0057.

Each `problem` paraphrases the customer's request. Each `answer` contains the relevant support wording, with separate excerpts joined by line breaks. A single response can address multiple requests. The `reason` explains why the problem belongs to its rung. A handoff alone does not establish the rung.

## Multiple problems

**105 conversations (35.0%)** contained multiple problems across the full exchange. Of the 300 conversations, 195 had one problem, 93 had two, 10 had three and 2 had four. Repeated requests, clarifications and obstacles stayed with the original problem unless they required a separate resolution.

- **55 conversations** covered more than one rung. In C-0057 the customer upgraded independently (`kb`) and staff enabled annual billing (`ops`).
- **50 conversations** had multiple problems in the same rung. In C-0262 both editing a live step and the 12-step limit were `kb`.
- **166 conversations** included at least one `kb` problem. Of these, 117 contained only `kb` problems and 49 included other rungs. A knowledge question in a thread does not imply the whole thread could be resolved automatically.

The original V0 review counted **76 conversations (25.3%)** with two or more problems in **one customer message**. This narrower count includes C-0057. It excludes C-0090, where the customer requested an invoice amendment later in the call, after the download defect was fixed. All 76 appear among the 105 above.

## Answer coverage and uncertainty

**414 problems** have a recorded staff reply or follow-up, including partial answers, refusals and requests for clarification. **Five** have `answer: null` because the exchange contains no reply to that particular request.

| Problem | Request without a recorded answer |
| --- | --- |
| C-0028 / 2 | Why are some imported first names blank even though the CSV contains them? |
| C-0098 / 2 | Why does the campaign show 212 sends while the activity export has 209 rows? |
| C-0100 / 3 | Why does the team still show five seats after I bought three more? |
| C-0191 / 1 | Can you cancel our annual plan? |
| C-0248 / 2 | Can you send a reference for the refund missing from my statement? |

The original review found **2 conversations (0.7%)** too vague for a confident label. C-0270 lacked the actual CSV and C-0292 lacked an identifiable workspace and campaign. Both retain provisional `account` labels for those problems. The October invoice question in C-0292 has a separate `kb` answer.

Across the full problem review, **7 of 419 labels (1.7%)** are provisional, including those two. They count in the totals above. The other five involve incomplete evidence about which intervention was needed.

| Problem | Rung | Uncertainty |
| --- | --- | --- |
| C-0012 / 2 | `bug` | Support acknowledged a silent UI failure and offered to flag it. A code fix was not confirmed. |
| C-0028 / 2 | `account` | Support did not address this request and the affected import needs inspection. |
| C-0061 / 3 | `account` | Support deferred the treatment of existing credits for verification and did not confirm the balance. |
| C-0098 / 2 | `account` | Support did not reconcile the counts and the campaign records need comparison. |
| C-0270 / 1 | `account` | Support needs the original CSV to verify the reported encoding. |
| C-0273 / 1 | `kb` | Support suggested browser troubleshooting and offered a manual switch if that failed. No outcome was recorded. |
| C-0292 / 1 | `account` | Several workspaces had November campaigns and the exact target remained unidentified. |

### Historical replies and outcomes

The source `solved` field applies to conversations. It records 234 solved, 59 unsolved and 7 uncertain. For example, C-0090 confirms the download worked, but the invoice amendment remained unconfirmed.

A `kb` label identifies the type of question. Historical answers still require validation before reuse. For example, C-0077 claims credits roll over, while C-0005 and C-0118 say they expire. C-0121 claims three Starter seats, while C-0037 and C-0169 say two. Trial terms and prices also vary by date. C-0198 only suggests a webhook and promises a check.

## Example questions

### `kb`

- **C-0057 / 1** How do I upgrade from Starter to Growth without losing anything?
- **C-0137 / 2** How do I export campaign results to Excel?
- **C-0262 / 1** Do I need to pause a running campaign to edit a step?

### `account`

- **C-0063 / 1** Why has my campaign shown Running for five days without sending an email?
- **C-0137 / 1** Why is my running campaign sending no emails?
- **C-0184 / 1** Why are replies no longer reaching our CRM through the webhook?

### `bug`

- **C-0021 / 1** How can the dashboard show a 140% reply rate?
- **C-0089 / 1** Why did 11 more emails go out after I paused the campaign?
- **C-0090 / 1** Why do my invoice downloads return a 404 error?

### `ops`

- **C-0057 / 2** Can I switch to annual billing?
- **C-0090 / 2** Can I update the company name on my previously issued July invoice?
- **C-0144 / 1** Can you switch our Growth subscription to annual billing?

## Original V0 comparison

The first review assigned one rung per conversation. These figures use 300 conversations as the denominator. They remain separate from the 419 problem labels above. **48 conversations** originally classified outside `kb` contained at least one knowledge question.

| Original rung | Conversations | Share of 300 |
| --- | ---: | ---: |
| `kb` | 118 | 39.3% |
| `account` | 60 | 20.0% |
| `bug` | 30 | 10.0% |
| `ops` | 92 | 30.7% |
| **Total** | **300** | **100.0%** |

<details>
<summary>Original labels for the 55 conversations covering more than one rung</summary>

For the remaining 245 conversations the original label matches their only distinct rung.

**kb (1)**

C-0091

**account (18)**

C-0001, C-0011, C-0012, C-0100, C-0117, C-0137, C-0154, C-0184, C-0207, C-0227, C-0235, C-0245, C-0258, C-0271, C-0277, C-0281, C-0292, C-0296

**bug (5)**

C-0068, C-0090, C-0098, C-0201, C-0229

**ops (31)**

C-0003, C-0036, C-0048, C-0057, C-0058, C-0061, C-0067, C-0083, C-0096, C-0107, C-0108, C-0112, C-0138, C-0141, C-0152, C-0171, C-0181, C-0182, C-0189, C-0193, C-0194, C-0197, C-0212, C-0218, C-0220, C-0223, C-0226, C-0249, C-0251, C-0253, C-0273

</details>

<details>
<summary>Conversations with multiple problems in one message, grouped by source</summary>

**Slack (40)**

C-0001, C-0008, C-0011, C-0026, C-0036, C-0042, C-0050, C-0052, C-0067, C-0098, C-0108, C-0116, C-0121, C-0122, C-0123, C-0128, C-0133, C-0134, C-0137, C-0138, C-0141, C-0149, C-0160, C-0164, C-0175, C-0177, C-0184, C-0185, C-0197, C-0214, C-0217, C-0253, C-0257, C-0258, C-0261, C-0271, C-0277, C-0281, C-0293, C-0295

**Email (28)**

C-0006, C-0028, C-0045, C-0056, C-0057, C-0091, C-0096, C-0100, C-0102, C-0117, C-0118, C-0127, C-0159, C-0167, C-0182, C-0191, C-0220, C-0223, C-0232, C-0234, C-0235, C-0241, C-0244, C-0251, C-0262, C-0273, C-0292, C-0296

**Calls (8)**

C-0003, C-0061, C-0064, C-0107, C-0166, C-0212, C-0249, C-0252

</details>
