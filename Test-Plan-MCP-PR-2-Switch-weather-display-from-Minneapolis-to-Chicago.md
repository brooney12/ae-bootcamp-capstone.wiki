# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-31 02:58:49 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 2693 |
| **Estimated cost (USD)** | N/A |

---

## Summary
PR #2 is a small behavior update (2 files, 4 insertions/4 deletions): `src/App.jsx` switches weather coordinates and location label from **Minneapolis** to **Chicago**, and `.github/workflows/generate-test-plan.yml` changes trigger matching to require the comment body to start with `/generate-test-plan` **without** trimming leading whitespace. No linked issues were found in this repository (`list_issues` and `search_issues is:issue linked:pr` returned none), so acceptance criteria are mapped directly to the PR code changes.

## Unit Tests
| Test | Maps to code change / acceptance criteria | Key assertions (incl. edge/error) |
|---|---|---|
| `App constants use Chicago coordinates` | `src/App.jsx`: `LATITUDE = 41.8781`, `LONGITUDE = -87.6298` (AC1) | Constants equal exact new numeric values; longitude remains negative and precise to 4 decimals. |
| `API_URL is built with new coordinates` | `src/App.jsx` API URL template (AC1) | URL contains `latitude=41.8781` and `longitude=-87.6298`; no stale Minneapolis values remain. |
| `Location label literal is Chicago` | `src/App.jsx`: `<span>Chicago, IL</span>` (AC2) | Rendered location string matches exactly `Chicago, IL`; `Minneapolis, MN` absent. |
| `Workflow command match is non-trimmed` | `.github/workflows/generate-test-plan.yml` `startsWith(github.event.comment.body, '/generate-test-plan')` (AC3) | Expression no longer uses `trim(...)`; leading-space comment (e.g., `" /generate-test-plan"`) should not satisfy condition. |

## Integration Tests
| Test | Maps to code change / acceptance criteria | Key assertions (incl. edge/error) |
|---|---|---|
| `App fetches weather for Chicago and renders location` | `src/App.jsx` coordinate + label changes (AC1, AC2) | With mocked fetch, initial request URL uses Chicago lat/long; UI renders `Chicago, IL` once weather data resolves. |
| `No regression in loading/error states with new location` | `src/App.jsx` unchanged state handling but impacted by API URL change (AC1, AC2) | On fetch failure, error state still appears; location text remains Chicago (not Minneapolis) in rendered card context if shown. |
| `Workflow trigger behavior on issue_comment payload` | `.github/workflows/generate-test-plan.yml` condition change (AC3) | Simulated payload with exact `/generate-test-plan` triggers job; payload with leading whitespace does not trigger. |

## UI / E2E Tests
| Test | Maps to code change / acceptance criteria | Key assertions |
|---|---|---|
| `Weather card shows Chicago in browser flow` | `src/App.jsx` location update (AC2) | Launch app, wait for card, verify visible location is `Chicago, IL`. |
| `Happy-path command comment triggers plan generation` | Workflow trigger condition (AC3) | Post exact `/generate-test-plan` comment on PR; workflow run is created. |
| `Whitespace-prefixed command does not trigger workflow` | Workflow trigger condition (AC3, edge case) | Post `"   /generate-test-plan"` comment; no workflow run is created. |

## Coverage Rationale
This plan is pyramid-balanced: most checks are **unit-level** (string/constant/expression regressions), fewer **integration tests** validate real component behavior and workflow condition evaluation, and only **minimal E2E** verifies user-visible outcomes and GitHub event wiring. Edge/error coverage focuses on the two risk points introduced by this PR: coordinate correctness (including negative longitude precision) and stricter command parsing (leading-whitespace non-match).
