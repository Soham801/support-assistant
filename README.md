# Customer Support Assistant

Meera handles support across Slack, email and calls for Larkline, a fictional B2B outreach platform. We're building an assistant that drafts replies she can verify against the source. The goal is to reduce delays and churn while protecting customer trust.

**V0 is complete.** We analysed the support workload and reviewed the facts the assistant can use. **V1 is next.** Meera will paste a customer message into a single screen, review a draft with links to its sources, and decide what to send.

## What success looks like

> More than 50% of Meera's questions receive an accurate reply in under 30 minutes, and the assistant never provides false information that costs a customer money.

This is the [project goal](build-log.md). We haven't measured draft accuracy or response time yet.

## Why start with a knowledge base?

In [conversation C-0137](docs/v0/data-report.md), a customer wanted to know why a running campaign had sent no emails and how to export the results to Excel.

Meera could answer the export question immediately using the [documented steps](environment/docs/account-and-data.md). Finding out why the campaign was silent required someone to check its logs.

We found **419 distinct problems in 300 conversations** across 150 Slack threads, 100 email chains and 50 calls.

| What the customer needed | Problems | Share |
| --- | ---: | ---: |
| An answer from documentation or past cases | 208 | 49.6% |
| A check of account records or logs | 67 | 16.0% |
| A software fix | 35 | 8.4% |
| A staff action or approval | 109 | 26.0% |

Knowledge questions were the largest category. Of the 166 conversations that included one, 49 also needed another kind of help. That's why V1 will handle each question separately and leave Meera in control of the reply.

## Build ladder

| Version | Capability | Status |
| --- | --- | --- |
| V0 | Analyse support conversations, review conflicting guidance and reserve a test set. | Complete |
| V1 | Draft answers from the knowledge base with citations for Meera to review. | Next |
| V2 | Check customer accounts and logs with read-only access. | Planned |
| V3 | Investigate and fix confirmed software bugs. | Planned |
| V4 | Reply directly to customers in Slack. | Planned |

## Evidence and safeguards

- **Label quality.** The [original V0 comparison](docs/v0/data-report.md#original-v0-comparison) used one label per conversation. Our labels matched the reference in 280 of 300 conversations (93.3%).
- **Factual accuracy.** The [reviewed facts sheet](kb/facts.md) records 19 decisions about conflicting guidance. Only the 81 confirmed facts can support customer claims. The other 9 remain unconfirmed, with instructions for escalating questions.
- **Independent testing.** We [reserved 50 conversations](docs/v0/heldout-ids.txt) for evaluation. The remaining [250 conversations](docs/v0/ingest-set.jsonl) are eligible for the knowledge base. Every ingest must show zero overlap with the test set by both ID and original source link.
