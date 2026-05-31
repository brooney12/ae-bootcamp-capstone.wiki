# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-31 02:58:02 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 3908 |
| **Estimated cost (USD)** | N/A |

---

## Summary
PR #2 changes two surfaces:  
1) `src/App.jsx` switches weather coordinates from Minneapolis to Chicago and updates the UI label to **Chicago, IL**.  
2) `.github/workflows/generate-test-plan.yml` changes issue-comment command matching logic for `/generate-test-plan`.

I checked linked issue context and found **no linked issue/acceptance criteria** (no open/closed issues in repo and no issue linkage in PR metadata), so tests are mapped directly to the changed code.

## Unit Tests
| Test | Maps to | Expected |
|---|---|---|
| `app-constants-uses-chicago-coords` | `src/App.jsx` `LATITUDE/LONGITUDE` change | API URL is built with `41.8781` and `-87.6298` (not Minneapolis values). |
| `app-renders-chicago-location-label` | `src/App.jsx` location text change | Rendered location is exactly `Chicago, IL`. |
| `command-match-exact-generate-test-plan` | workflow `if` expression logic | `/generate-test-plan` evaluates as allowed. |
| `command-match-with-guidance` | workflow command prefix behavior | `/generate-test-plan some guidance` evaluates as allowed. |
| `command-rejects-near-miss-commands` (edge) | workflow command guard | Reject `/generate-test-planx`, `/generate-test-plan-mcp`, and leading-space variant if intended to be strict. |

## Integration Tests
| Test | Maps to | Expected |
|---|---|---|
| `app-fetches-weather-for-chicago` | `src/App.jsx` coordinates + API URL | On mount, request goes to Open-Meteo with Chicago lat/long and weather card renders from response. |
| `app-handles-weather-api-error` (error case) | `src/App.jsx` fetch flow around changed URL inputs | If API/network fails for Chicago request, app shows existing error state and does not crash. |
| `workflow-runs-only-on-pr-comment-command` | `.github/workflows/generate-test-plan.yml` trigger condition | Simulated `issue_comment` payload on PR runs job only when command matches; plain issue comments or invalid command do not run. |

## UI / E2E Tests
| Test | Maps to | Expected |
|---|---|---|
| `weather-card-shows-chicago` | visible user-facing location change in `src/App.jsx` | In browser, location pin row displays `Chicago, IL` and date/temperature still render. |
| `generate-test-plan-comment-flow` | workflow command parsing behavior | Commenting `/generate-test-plan` on a PR triggers run and posts expected reaction/comment behavior; invalid command does not trigger. |

## Coverage Rationale
This plan is pyramid-balanced: most checks are unit-level for deterministic string/command behavior, integration tests validate request wiring and workflow gating, and only two E2E tests cover critical user-visible and GitHub event-path behavior. Edge/error coverage focuses on command near-misses and weather API failure so the PR’s small logic changes don’t introduce silent trigger or runtime regressions.
