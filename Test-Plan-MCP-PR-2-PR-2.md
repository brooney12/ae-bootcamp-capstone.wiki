# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — PR #2](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-31 03:13:29 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 3181 |
| **Estimated cost (USD)** | N/A |

---

## Summary
PR #2 updates weather targeting from **Minneapolis** to **Chicago** in `src/App.jsx` (latitude/longitude constants and visible location label) and adjusts workflow trigger parsing in `.github/workflows/generate-test-plan.yml` by removing `trim(...)` before `startsWith(...)`.  
Linked-issue context: no linked issues were found (repo currently has no issues).

## Unit Tests
| Test | Maps to |
|---|---|
| Assert `LATITUDE === 41.8781` and `LONGITUDE === -87.6298`. | `src/App.jsx` coordinate constant change (Chicago switch). |
| Assert `API_URL` contains `latitude=41.8781` and `longitude=-87.6298` exactly once each. | `src/App.jsx` request target change. |
| Render `App` with mocked successful weather response and assert location text is `Chicago, IL`. | `src/App.jsx` UI label change. |
| Assert `Minneapolis, MN` is no longer rendered in success state. | Regression guard for old city label removal. |
| Evaluate workflow condition logic with comment body `"/generate-test-plan"` → should match/trigger. | Workflow trigger acceptance criterion (base command still works). |
| Evaluate workflow condition logic with comment body `"   /generate-test-plan"` → should **not** match/trigger (edge case). | Specific code change removing `trim(...)` before `startsWith(...)`. |

## Integration Tests
| Test | Maps to |
|---|---|
| Mount app, mock network call, and verify fetch is made to Open-Meteo with Chicago coordinates; then UI shows returned weather values. | End-to-end app data flow tied to coordinate update. |
| Simulate failed fetch (`500` or rejected promise) and verify error UI still renders correctly (no crash). | Error-path regression around changed API URL path. |
| Trigger workflow with issue_comment payloads on PR: `"/generate-test-plan"` should run; `" /generate-test-plan"` should not run. | Workflow expression behavior after `trim` removal (edge/error command parsing). |

## UI / E2E Tests
| Test | Maps to |
|---|---|
| Browser E2E: load app with mocked weather API and verify location pin row shows `Chicago, IL` and weather card renders normally. | User-visible city switch acceptance criterion. |

## Coverage Rationale
This plan is unit-heavy (constants, URL construction, render text, and workflow predicate branches), adds a smaller integration layer for request/response and workflow-event behavior, and keeps E2E minimal to one user-critical smoke path. Edge/error coverage is included for malformed workflow command input (leading whitespace) and API failure handling.
