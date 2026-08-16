# S7 (second half) · Harness, tracing & runbook

Part of [Week 4 · Evals and Capstone](..). The 4-week regrouping of the 6-week
S10. S7's first half decided *what* to grade; this is the machine that records
it, watches it, versions it, and knows when to put a person in the way.

| Folder | What it is |
|--------|-----------|
| [`tracing`](tracing) | The span recorder, the replay test as a function, and the redaction seam |
| [`dashboards`](dashboards) | Cost, latency and quality from a window of traces, plus the alert lines |
| [`versioning`](versioning) | Content-hashed prompt ids, and the promotion gate |
| [`hitl`](hitl) | Routing to a human on stakes then confidence, and corrections becoming cases |
| [`real-world`](real-world) | The smallest honest eval harness: golden set in, pass rate out |

### The whole thing in one run, no API key

```bash
npm run lab weeks/week-4-evals-capstone/s07-harness-tracing/demo.ts
```

**Watch for:** the mean reporting **1432 ms** while the p95 is **9000 ms** and
pages someone. That gap is the session.

### The spec is the test

```bash
npm test
```

**Watch for:** a failing span still recorded before the error rethrows;
`replayGaps` naming every field a debugger would otherwise ask you for;
averaging two shard p95s giving **4550** where the truth is **200**; and an
irreversible tool going to review at 0.99 confidence, because confidence is not
authority.

### The live demo (needs `OPENROUTER_API_KEY`)

```bash
npm run lab weeks/week-4-evals-capstone/s07-harness-tracing/real-world/index.ts
```
