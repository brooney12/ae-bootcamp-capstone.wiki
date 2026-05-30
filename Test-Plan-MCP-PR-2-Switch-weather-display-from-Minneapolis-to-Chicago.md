# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-30 15:15:53 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 3711 |
| **Estimated cost (USD)** | N/A |

---

## Summary
PR #2 changes two behaviors:  
1) weather target display from **Minneapolis** to **Chicago** in `src/App.jsx` (latitude/longitude constants and location label), and  
2) issue-comment workflow trigger parsing in `.github/workflows/generate-test-plan.yml` (removes `trim(...)` before `startsWith(...)`).

No linked GitHub issue/acceptance criteria were found in PR metadata, PR discussion, or repository issues, so acceptance mapping below is to explicit PR summary + diffed code changes.

## Unit Tests
1. **API URL coordinates are Chicago**  
   - **Maps to:** `src/App.jsx` constant changes (`LATITUDE=41.8781`, `LONGITUDE=-87.6298`) and constructed `API_URL`.  
   - Assert URL contains `latitude=41.8781&longitude=-87.6298` and no Minneapolis coords.

2. **Rendered location label is Chicago, IL**  
   - **Maps to:** `src/App.jsx` location text change.  
   - Assert location element renders `Chicago, IL` and does not render `Minneapolis, MN`.

3. **Workflow command match: exact command passes**  
   - **Maps to:** `.github/workflows/generate-test-plan.yml` trigger condition using `startsWith(github.event.comment.body, '/generate-test-plan')`.  
   - Assert `/generate-test-plan` evaluates true.

4. **Workflow command match: leading whitespace fails (edge case)**  
   - **Maps to:** removal of `trim(...)` in workflow condition.  
   - Assert `  /generate-test-plan` evaluates false (documents changed behavior).

5. **Workflow command match: wrong command fails (error case)**  
   - **Maps to:** same workflow condition.  
   - Assert `/generate-test-plan-mcp` or `/generate` does not satisfy intended trigger path.

## Integration Tests
1. **Weather fetch integration uses updated coordinates**  
   - **Maps to:** `src/App.jsx` constants + fetch flow in `useEffect`.  
   - Mock `fetch`; mount app; assert requested URL uses Chicago coords and UI updates with returned weather payload.

2. **Comment-event to workflow gating**  
   - **Maps to:** `.github/workflows/generate-test-plan.yml` `if:` expression behavior.  
   - Simulate `issue_comment` payloads:  
     - PR comment `/generate-test-plan` → job runs.  
     - PR comment with leading spaces → job does not run.  
     - Non-PR issue comment → job does not run.

3. **Regression integration: weather UI still handles API failure**  
   - **Maps to:** unchanged error path in `src/App.jsx`, risk-adjacent to coordinate/API changes.  
   - Mock non-OK response; assert error banner still renders.

## UI / E2E Tests
1. **Primary weather card shows Chicago location end-to-end**  
   - **Maps to:** visible location label change in `src/App.jsx`.  
   - In browser run, verify card header/pin row shows `Chicago, IL`.

2. **End-to-end command trigger smoke test in PR comments**  
   - **Maps to:** workflow trigger condition change.  
   - Post `/generate-test-plan` on a PR and confirm workflow starts; post ` /generate-test-plan` and confirm no run (edge behavior).

## Coverage Rationale
This plan is unit-heavy to match the small, deterministic scope of the PR: string/constants and trigger-condition logic are best validated at unit level, then confirmed via a few integrations for fetch/workflow gating, with only two E2E smoke checks for user-visible outcome and GitHub event wiring. Edge/error coverage focuses on the highest-risk behavioral change introduced by removing `trim(...)` (leading-whitespace command handling) and preserving weather error rendering.
