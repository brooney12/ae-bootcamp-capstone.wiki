# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-29 15:51:15 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 4005 |
| **Estimated cost (USD)** | $0.0400 |

---

## Summary
Linked issue context check found **no linked GitHub issue** for PR #2 (no closing keywords in PR body and no matching repo issues), so acceptance criteria are derived from PR metadata and patches:

- **AC-1 (src/App.jsx):** Weather API coordinates are Chicago (`41.8781`, `-87.6298`) instead of Minneapolis.  
- **AC-2 (src/App.jsx):** UI location label reads **“Chicago, IL”**.  
- **AC-3 (.github/workflows/generate-test-plan.yml):** Slash-command gate uses `startsWith(github.event.comment.body, '/generate-test-plan')` (no `trim()`), so command parsing behavior is explicit.

## Unit Tests
1. **API URL coordinate construction uses Chicago values**  
   **Maps to:** AC-1 (`LATITUDE/LONGITUDE` constants + `API_URL` composition in `src/App.jsx`)  
   Assert URL contains `latitude=41.8781&longitude=-87.6298` and no Minneapolis coordinates.

2. **Location label constant renders Chicago text**  
   **Maps to:** AC-2 (`<span>Chicago, IL</span>` in `src/App.jsx`)  
   Render `App` with mocked weather state and assert exact label text.

3. **Workflow trigger expression regression check (static config test)**  
   **Maps to:** AC-3 (`.github/workflows/generate-test-plan.yml`)  
   Parse workflow YAML and assert `if` expression contains `startsWith(github.event.comment.body, '/generate-test-plan')` and does not include `trim(`.

## Integration Tests
1. **Happy path: fetch + render for Chicago configuration**  
   **Maps to:** AC-1, AC-2  
   Mock Open-Meteo success payload; verify request URL uses Chicago coordinates and UI shows Chicago label/date/temp.

2. **Negative: API HTTP failure (e.g., 500) surfaces error state without crash**  
   **Maps to:** App weather-fetch path in `src/App.jsx` (reviewer guidance)  
   Mock failed response; assert error UI/state is shown and weather card data is not rendered as valid.

3. **Negative: network rejection/timeout handling**  
   **Maps to:** App weather-fetch path in `src/App.jsx` (reviewer guidance)  
   Mock `fetch` reject; assert user-visible failure state and stable render (no unhandled promise/crash).

4. **Negative: malformed API payload handling**  
   **Maps to:** App response parsing path in `src/App.jsx` (reviewer guidance)  
   Return missing/partial `current_weather`; assert graceful error path rather than invalid values.

5. **Workflow event gating behavior**  
   **Maps to:** AC-3  
   Simulate event payloads:  
   - PR comment `/generate-test-plan` => job should run.  
   - PR comment with leading whitespace `" /generate-test-plan"` => should not match (post-change behavior).  
   - Issue comment (non-PR) => should not run.

## UI / E2E Tests
1. **Minimal smoke: app loads and displays Chicago weather card**  
   **Maps to:** AC-1, AC-2  
   In browser test with stubbed API, verify location pin row shows “Chicago, IL” and weather values appear.

2. **Minimal failure UX: API down path**  
   **Maps to:** integration negative criteria  
   Force API failure at runtime and verify user sees failure state, with no broken layout or infinite loading.

## Coverage Rationale
This plan is intentionally pyramid-weighted: most checks are **unit** (fast validation of changed constants/config), targeted **integration** tests cover fetch behavior and required **negative API failure scenarios**, and only two **E2E** smokes ensure real user flow and failure UX remain intact.
