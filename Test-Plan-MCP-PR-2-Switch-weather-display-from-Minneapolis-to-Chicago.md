# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-30 15:19:42 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 3245 |
| **Estimated cost (USD)** | N/A |

---

## Summary
Inspected PR **#2** metadata, diff, and PR discussion context via GitHub MCP. The PR changes two areas:  
1. `src/App.jsx`: switches weather coordinates from Minneapolis to Chicago and updates the location label to **Chicago, IL**.  
2. `.github/workflows/generate-test-plan.yml`: changes slash-command trigger logic from `startsWith(trim(comment.body), ...)` to `startsWith(comment.body, ...)` (no leading-whitespace tolerance).

No linked GitHub issue was found (repo currently has no issues), so acceptance criteria are derived from PR title/body + exact code changes.

## Unit Tests
| Test | AC / Code change mapping |
|---|---|
| Verify API URL construction includes `latitude=41.8781` and `longitude=-87.6298` | `src/App.jsx` constants changed to Chicago coords |
| Render test: location text shows `Chicago, IL` | `src/App.jsx` location label changed |
| Regression render test: weather card still renders date/temperature given valid weather object | Confirms no unintended break from location edits |
| Workflow predicate test: comment body exactly starting with `/generate-test-plan` evaluates true | `.github/workflows/generate-test-plan.yml` `startsWith(comment.body, ...)` |
| Workflow edge test: leading-space comment (`" /generate-test-plan"`) does **not** trigger | Removal of `trim(...)` changes behavior intentionally |
| Workflow edge test: mixed command like `"/generate-test-plan-mcp"` still matches prefix behavior (expected true unless spec says exact match only) | `startsWith(...)` semantics in workflow condition |

## Integration Tests
| Test | AC / Code change mapping |
|---|---|
| App + mocked fetch: on load, outgoing request hits Open-Meteo with Chicago coordinates and UI displays returned weather data | Coordinates + label changes in `src/App.jsx` |
| App error-path test: failed API response still shows existing error state/handling (no regressions from location update) | Edge/error coverage for same execution path |
| GitHub Actions trigger integration: replay `issue_comment` payload on a PR with body `/generate-test-plan` and confirm workflow job runs | Workflow `if` condition path |
| GitHub Actions negative integration: replay payload with leading whitespace before command and confirm workflow job is skipped | Behavior change from removing `trim(...)` |
| Non-PR issue_comment payload should not run workflow | Existing `github.event.issue.pull_request != null` guard remains required |

## UI / E2E Tests
| Test | AC / Code change mapping |
|---|---|
| Open app in browser: weather card shows pin + `Chicago, IL` and current weather content loads | Visible UX change in `src/App.jsx` |
| Network-failure E2E: simulate offline/API failure and confirm user-facing fallback/error still appears | Error case relevant to weather fetch flow |
| Minimal command-flow E2E (GitHub): post `/generate-test-plan` comment on PR and verify workflow run appears; repeat with leading space and verify no run | End-to-end confirmation of workflow trigger behavior |

## Coverage Rationale
This plan is pyramid-balanced: most checks are **unit** (fast validation of changed constants/rendering + workflow condition semantics), then **integration** (app-fetch interaction and workflow event gating), with minimal **E2E** for user-visible confidence. Edge/error focus is applied where risk is highest: command parsing (whitespace/prefix behavior) and weather API failure handling.
