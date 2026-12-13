# Examples: Applying Karpathy Guidelines in Muse

Concrete before-and-after examples showing how the five principles eliminate common failure modes when coding and automating with Muse, the personal AI agent.

---

## 1. Grounded Reasoning Before Coding

**User request:** "Add rate limiting to the upload endpoint."

### Without the guideline
- Assumes Express + in-memory token bucket without reading the project.
- Adds `express-rate-limit` to `package.json` even though the service uses Fastify and already has Redis configured.
- Ships code that fails at runtime or duplicates existing middleware.

### With the guideline
1. Searches memory and the workspace for prior decisions on this service, then reads the router and middleware files.
2. Reports verified observations and surfaces the ambiguity before editing:
   > I checked `src/routes/upload.ts` and `src/plugins/redis.ts` (Fastify + Redis already wired). Before implementing, please confirm:
   > 1. Scope: per-user (`req.user.id`) or per-IP?
   > 2. Limit & window: e.g., 20 uploads per 10 minutes, or another quota?
   > 3. Store: reuse the existing Redis client (recommended for multi-instance) or keep it in-memory?

---

## 2. Simplicity First

**User request:** "Parse this CSV export and return the top 5 products by revenue."

### Without the guideline
Creates `CsvParserFactory`, `AbstractRowTransformer`, `RevenueAggregatorStrategy`, `TopKHeapCollector`, a custom error hierarchy, and a config schema (`240 lines`, `4 files`) for a one-off script, then schedules it daily "just in case".

### With the guideline
Writes a single `35-line` function using the project's existing CSV helper (or clean standard-library parsing), computes `revenue = qty * unitPrice`, sorts descending, and slices `0..5`. Zero unused abstractions, no unrequested schedule, immediately readable by any engineer.

---

## 3. Surgical Changes

**User request:** "Fix the off-by-one bug in `paginate()` where page 1 skips the first item."

### Without the guideline
- Fixes `offset = (page - 1) * pageSize`.
- Also reformats 90 lines of unrelated code, renames `pageSize` to `limit`, rewrites JSDoc comments, and deletes an older `legacyFilter()` helper nobody asked about.
- Resulting diff has 140 changed lines and breaks another caller importing `legacyFilter`.

### With the guideline
- Changes only the exact line computing `offset` in `paginate()`.
- Adds one unit test proving `page = 1` includes index `0` and `page = 2` starts at `pageSize`.
- Notes in the final summary: *"Observed an apparently unused `legacyFilter()` on line 88; left untouched because it is outside the requested scope."*

The same rule covers durable state: editing one scheduled job's instructions preserves its schedule and every unrelated instruction, and the saved job is read back to verify.

---

## 4. Evidence-First Goal-Driven Execution

**User request:** "Fix the memory leak in the WebSocket worker and make sure it's resolved."

### Without the guideline
Removes one listener, visually inspects the file, and replies: *"Fixed the memory leak by removing the stale event listener."* Never runs a test or heap check.

### With the guideline
1. **Reproduce first:** Writes a short test opening and closing 500 mock sockets and asserts listener count + heap delta -> observes failure (`500` retained listeners).
2. **Apply minimal fix:** Removes the leak in the disconnect handler.
3. **Verify:** Re-runs the exact repro test -> observes `0` retained listeners and the full existing test suite passing (`42/42`).
4. **Report honestly:** Shares the exact command, before/after counts, and labels it as local test output, not production telemetry.

For outward actions the bar is the live result: a deploy is done when the published page is opened and checked, a post is done when its public link loads. "Submitted", "queued", or "running" is progress, not completion. When a platform returns HTTP 429, the round stops, approved work stays queued for retry, and nothing bursts to catch up.

---

## 5. Context & Tool Hygiene (Muse)

**User request:** "Find why `calculateInvoiceTotal` drops discounts on multi-currency orders, and check last week's related decisions."

### Without the guideline
- Reads 6 entire 1,200-line files sequentially into the main context.
- Dumps a 15,000-line debug log into the conversation and re-reads whole memory files.
- Context swells, latency spikes, and the model forgets an earlier constraint.

### With the guideline
- Searches memory for the prior decision and reads only the cited lines.
- Runs one parallel search for `calculateInvoiceTotal` and its discount callers.
- Uses targeted line-range reads (`<= 150` lines) around the exact function and its currency conversion helper.
- Delegates the noisy log scan to a subagent with a self-contained brief; it returns concise findings, not raw logs.
- Runs a single scoped test (`npm test -- invoice.discount`) to reproduce and verify the fix.
- Keeps the main session lean and focused across multi-hour work, and reports paths, commands, and pass/fail counts.
