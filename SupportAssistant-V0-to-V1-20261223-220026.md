2026-12-23 22:00:26 +05:30

# Support Assistant · V0 closeout and V1 handoff

Every claim here reflects the project at the time above. State may have changed. Check the current branch, working tree, approvals, issues and PRs before acting. Paths are relative to `C:\SupportAssistant`. The V0 files were on `main` when checked.

## Start here

V0 is closed. **No product has been built yet.** The data preparation, human fact review and offline label comparison are complete. No KB ingestion, retrieval, draft generation, screen or end-to-end evaluation has been implemented.

V1 starts with the KB rung. Build toward one screen where Meera pastes a customer message and receives a cited draft she can review. Keep sending under Meera’s control. Start by reading `AGENTS.md`, checking for an approved Genesis task and agreeing on the smallest V1 scope before implementation.

**Outcome from `build-log.md`, Step 12**

> More than 50% of Meera's questions receive an accurate reply in under 30 minutes, and the assistant never provides false information that costs a customer money.

## Baseline

| Unit | kb | account | bug | ops |
| --- | ---: | ---: | ---: | ---: |
| 419 individual problems | 208 (49.6%) | 67 (16.0%) | 35 (8.4%) | 109 (26.0%) |
| 300 conversations, original single label | 118 (39.3%) | 60 (20.0%) | 30 (10.0%) | 92 (30.7%) |

The human-run Step 11 comparison scored 280/300 (93.3%) agreement on conversation labels. Draft accuracy and response time remain unmeasured. See `docs/v0/data-report.md` for the baseline and `build-log.md` for the decisions.

Of 166 conversations with a KB question, 49 also needed another intervention. For a mixed request, draft the supported part with citations and flag the rest for human follow-up. Never imply an account check or action has happened. A source must support the specific claim being made.

## Inputs and exclusions

- `docs/v0/ingest-set.jsonl` contains the 250 eligible conversations. Use it as the conversation input. Historical staff replies can be partial, outdated or contradictory.
- `docs/v0/heldout-ids.txt` contains 50 reference IDs. Resolve each to its exact `link` in `environment/conversations.jsonl`. Before each ingest, compare the candidate IDs and links with both exclusion sets. Show both overlap counts and stop on any overlap. V0 verified **250 eligible, 50 held out, 0 ID overlaps, 0 link overlaps**.
- The ingest set uses reference IDs. `docs/v0/conversations.jsonl` and `docs/v0/rungs.jsonl` use local IDs and include held-out cases. If labels are needed, join through the exact source link in the local conversations file, then use local `id` and `problem_id`. Matching local IDs directly to the exclusion list would leak 23 cases.
- `kb/facts.md` contains the 19 review decisions, 81 confirmed rows and 9 unconfirmed rows with handling instructions. Use only confirmed facts for customer claims. Keep unconfirmed values out of drafts. Check effective dates, especially for pricing and trials. Never promise refunds or resolution dates. Follow the documented escalation rules.

## Repository rules from `AGENTS.md`

- Never open, read, list or search anything inside environment/answers/. Not even its file names. It is the answer key, and only the human opens it.
- From environment/eval/heldout.jsonl you may read only the "id" field, unless the human says otherwise in that session. It is the exam paper.
- Never print, log or commit a secret. Keys live in .env, which is never committed.
- Never create accounts, never type passwords or keys. The human does that.
- Do not build anything that is not in an approved Genesis task.
- Nothing from docs/v0/heldout-ids.txt may ever be stored in the knowledge base. Every ingest must run the same check and show it.

## Suggested skills

- Call the Skill tool for `genesis` to resume the project and establish the approved V1 task.
- Call the Skill tool for `prototype` if the approved task includes testing the paste-and-review layout with Meera.
- Call the Skill tool for `tdd` when implementing the approved flow. Cover citations, mixed requests, unsupported claims and held-out exclusions.
