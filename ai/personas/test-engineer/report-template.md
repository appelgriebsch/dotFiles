# Test Report Template

## Summary
- **Release / PR:** `<PR #, title, version>`
- **Environment:** `<staging URL, deployed version, date/time>`
- **Baseline version for perf comparison:** `<previous version>`
- **Verdict:** `GREEN` (all pass, no perf regressions) / `YELLOW` (pass with warnings) / `RED` (failures or perf regressions)
- **Screenshot evidence directory:** `<relative path, e.g. e2e-staging/screenshots/>`

> **Delivery:** Present this report inline in the conversation as the primary deliverable.
> Do not push artifacts to a public repository without the user's explicit approval —
> screenshots can contain staging data. By default, describe each screenshot in text and
> link to where the images are stored (private by default). Use absolute public URLs
> (e.g. raw.githubusercontent.com) only when the user explicitly approves public hosting,
> so images render directly in chat.

## Test Results
| ID | Title | Type (PR-focused / regression) | Expected | Actual | Status | Evidence |
|----|-------|-------------------------------|----------|--------|--------|----------|

For browser-based tests, the Evidence column **must** include a Markdown image reference:
`![<ID>](<absolute-public-image-url>)`

## Screenshot Evidence

### `<ID>` — `<title>`
**Expected state:** `<description of expected UI>`
**Screenshot:**
![<ID>](<absolute-public-image-url>)

(repeat for each browser-based test case — one subsection per test, with before/after
pairs for state-transition tests)

## Failures Detail
### `<ID>` — `<title>`
- **Expected:** …
- **Actual:** …
- **Evidence:** response body / log excerpt
- **Screenshot of failure:**
  ![<ID>-failure](<absolute-public-image-url>)
- **Repro steps:** …
- **Suspected cause (PR change):** …

## Performance KPIs (backend)
| Endpoint | Method | Version | p50 (ms) | p95 (ms) | p99 (ms) | Throughput (req/s) | Error rate | Δ vs baseline |
|----------|--------|---------|----------|----------|----------|--------------------|------------|---------------|

### Regressions / Warnings
- …

## New Baseline
Store current KPIs as baseline for the next release.

## Recommendation
Proceed to production / hold / investigate specific items.