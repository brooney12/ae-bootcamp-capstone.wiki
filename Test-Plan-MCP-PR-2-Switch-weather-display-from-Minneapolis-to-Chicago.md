# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-31 02:47:16 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 3451 |
| **Estimated cost (USD)** | N/A |

---

## Summary
PR #2 has **two functional changes** and **no linked issue context** (repo issues list is empty, and no issue references are present in PR metadata/body):  
1. `src/App.jsx` switches weather coordinates to **Chicago** (`41.8781`, `-87.6298`) and updates the location label to **“Chicago, IL”**.  
2. `.github/workflows/generate-test-plan.yml` changes trigger logic from `startsWith(trim(comment.body), ...)` to `startsWith(comment.body, ...)` (no trimming), which affects leading-whitespace behavior.

## Unit Tests
| Test | Maps to acceptance criteria / code change | Expected result |
|---|---|---|
| API URL includes Chicago coordinates | `src/App.jsx` LAT/LON constant change | Generated `API_URL` contains `latitude=41.8781` and `longitude=-87.6298` |
| Location label render | `src/App.jsx` location text change | Rendered location text is exactly `Chicago, IL` |
| Workflow trigger accepts exact command | `.github/workflows/generate-test-plan.yml` condition change | `"/generate-test-plan"` evaluates as trigger-eligible |
| Workflow trigger rejects leading whitespace (edge case) | Removal of `trim(...)` in workflow condition | `"   /generate-test-plan"` is **not** trigger-eligible |
| Workflow trigger accepts suffix text | `startsWith(comment.body, '/generate-test-plan')` behavior | `"/generate-test-plan please"` remains trigger-eligible |

## Integration Tests
| Test | Maps to acceptance criteria / code change | Expected result |
|---|---|---|
| Fetch request uses Chicago query params | `App` effect + URL constants | Network call to Open-Meteo contains Chicago lat/lon and Chicago timezone |
| Successful API response populates Chicago card | Coordinate + label change in `App` | UI shows `Chicago, IL` with weather values from `current` payload |
| API error path still surfaces correctly (error case) | `App` fetch/catch flow (regression guard) | Failed fetch shows error state (`⚠️ Failed to fetch weather data`) and no stale weather card |

## UI / E2E Tests
| Test | Maps to acceptance criteria / code change | Expected result |
|---|---|---|
| Weather card smoke test | `src/App.jsx` user-visible location update | On load completion, weather card displays `Chicago, IL` and temperature/condition fields |
| PR comment command behavior in real workflow (minimal E2E) | Workflow trigger condition update | Comment `/generate-test-plan` starts run; comment with leading spaces does not |

## Coverage Rationale
This plan is weighted toward **unit tests first** (string/condition-level correctness and edge logic), followed by **integration tests** for data flow and error handling, with only **two E2E checks** for user-visible confidence and workflow trigger behavior. It directly covers all changed surfaces in this PR and includes the key edge case introduced by removing `trim(...)`.
