# Build log

**V0 · parsing.** Matched 300 of 300 conversation links against the reference. Biggest parsing mistake: I defaulted to `solved: true` and marked C-0195 as solved even though the customer was still blocked on LinkedIn verification. I corrected it to `false`. I kept my own normalized export, `docs/v0/conversations.jsonl`, as my conversations file.

**V0 · rung split.** My agent: kb 39.3%, account 20.0%, bug 10.0%, ops 30.7%. Agreement with the key: 93.3% (280/300 conversations). Most common confusion: my agent classified 8 ops conversations as kb.

## <date> · <rung> · <decision point>
Decision:      what I decided, in one line
Why:           the reason, with a number if I have one
I rejected:    the other option, and why not
Still unsure:  anything I want to come back to

**Step 12: Rung decision**

**Outcome:** More than 50% of Meera's questions receive an accurate reply in under 30 minutes, and the assistant never provides false information that costs a customer money.
**First rung:** KB. I would switch to Bug if bug-related conversations represented 90% of the company's revenue, even if they accounted for only 10% of conversations.

**V0 · facts.** Resolved 19 contradictions. Left 9 rows unconfirmed. Owner: SohamDeshmukh.

**Step 22 · V1 · knowledge store**

**Decision:** I chose Tiger Data (managed PostgreSQL) as V1's single persistent store for each knowledge card, its source, date and embedding, plus versioned JSONL snapshots.

**Why:** We already use Tiger Data. It supports meaning search with `pgvector` and BM25 keyword search with `pg_textsearch` in one database. My coding agent can work through Tiger CLI or MCP.

**I rejected:** Moving to Supabase or Neon because we can keep both kinds of search in our existing PostgreSQL setup and avoid a migration.
