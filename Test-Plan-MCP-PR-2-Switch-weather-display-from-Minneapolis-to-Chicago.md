# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-31 03:04:37 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 2389 |
| **Estimated cost (USD)** | N/A |

---

## Summary
PR #2 changes two areas:  
1) `src/App.jsx` switches weather coordinates and UI label from Minneapolis to Chicago.  
2) `.github/workflows/generate-test-plan.yml` removes `trim(...)` in the trigger condition, so `/generate-test-plan` must be at the literal start of the comment body.

**Linked issue context:** no linked issue was found in PR metadata/body, and repository issue queries returned no issues; acceptance criteria are therefore derived from the PR title/body plus patch-level changes.

## Unit Tests
1. **`App` API URL uses Chicago coordinates (AC: “update weather coordinates to Chicago”; code: `LATITUDE/LONGITUDE` constants)**  
   - Assert generated forecast request includes `latitude=41.8781` and `longitude=-87.6298`.  
   - Edge case: ensure old Minneapolis values (`44.9778`, `-93.265`) are not present.

2. **`App` location label renders `Chicago, IL` (AC: “update location label”; code: location `<span>`)**  
   - Render component with mocked weather payload and assert visible text `Chicago, IL`.  
   - Negative assertion: `Minneapolis, MN` is absent.

3. **Workflow trigger expression behavior (code: `startsWith(github.event.comment.body, '/generate-test-plan')`)**  
   - Expression/unit-style evaluation for comment bodies:  
     - `"/generate-test-plan"` → true  
     - `"/generate-test-plan please"` → true  
     - `" /generate-test-plan"` (leading space) → false  
     - `"\n/generate-test-plan"` (leading newline) → false  
   - Edge/error case: empty/null-like comment body should not evaluate true.

## Integration Tests
1. **Weather fetch + render path (AC1 + AC2; code: `API_URL` + UI label)**  
   - Mount app with network mocking; verify request is sent to Open-Meteo with Chicago params and successful response populates weather card while location shows `Chicago, IL`.

2. **Workflow event condition integration (code: workflow `if:` gate)**  
   - Simulate `issue_comment` payload on a PR with body `"/generate-test-plan"` and confirm job is eligible to run.  
   - Simulate payload with leading whitespace before command and confirm job is skipped.  
   - Error case: non-PR issue comment should remain skipped (`github.event.issue.pull_request == null`).

## UI / E2E Tests
1. **Minimal smoke: weather card location text**  
   - Launch app, wait for card render, verify visible location is `Chicago, IL`.  
   - Keep E2E scope minimal (single assertion path) since logic is mostly constant/config change.

2. **(Optional repo-level E2E if Actions test harness exists)**  
   - Trigger comment command end-to-end on a PR and verify workflow run appears only when comment starts exactly with `/generate-test-plan`.

## Coverage Rationale
This plan is intentionally pyramid-weighted: most checks are **unit** (constant wiring, render text, trigger expression semantics), a smaller set is **integration** (request+render and workflow gating with realistic payloads), and **minimal E2E** (single UI smoke, optional Actions E2E).  
It directly covers every changed line, includes regression checks against previous Minneapolis behavior, and includes edge/error cases introduced by removing `trim(...)` (leading whitespace/newline handling).
