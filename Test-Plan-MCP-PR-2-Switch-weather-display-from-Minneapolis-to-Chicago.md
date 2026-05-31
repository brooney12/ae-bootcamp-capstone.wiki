# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-31 02:36:59 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 3552 |
| **Estimated cost (USD)** | N/A |

---

## Summary
PR #2 (**Switch weather display from Minneapolis to Chicago**) changes two areas:

1. `src/App.jsx`: latitude/longitude constants switch to Chicago (`41.8781`, `-87.6298`) and location label changes to **Chicago, IL**.  
2. `.github/workflows/generate-test-plan.yml`: trigger condition changes from `startsWith(trim(comment.body), '/generate-test-plan')` to `startsWith(comment.body, '/generate-test-plan')`.

I checked PR metadata/diff and issue context via MCP; there is **no linked GitHub issue** in this repo, so acceptance criteria are mapped to the explicit PR changes above.

## Unit Tests
| Test | Type | Maps to |
|---|---|---|
| Build API URL with Chicago coordinates | Unit | `App.jsx` lat/lon constant change |
| API URL still includes required query params (`current`, units, timezone) after coordinate change | Unit | `App.jsx` API URL construction |
| Location text renders exactly `Chicago, IL` | Unit | `App.jsx` location label change |
| Workflow condition returns true for `/generate-test-plan` | Unit (expression/logic) | workflow trigger change |
| Workflow condition returns true for `/generate-test-plan some guidance` | Unit (expression/logic) | `startsWith(comment.body, ...)` behavior |
| **Edge case:** workflow condition returns false for leading whitespace (`"   /generate-test-plan"`) | Unit (negative) | removal of `trim(...)` |

## Integration Tests
| Test | Type | Maps to |
|---|---|---|
| Mock weather API call and assert request URL contains Chicago lat/lon | Integration (component + fetch) | `App.jsx` coordinate change |
| Mock successful response and assert UI shows `Chicago, IL` plus weather payload fields | Integration (render/data binding) | location label + existing weather rendering |
| **Error path:** mock failed fetch and verify error state still renders correctly (no regression from location/API edits) | Integration (error handling) | `App.jsx` unchanged error logic impacted by same fetch flow |

## UI / E2E Tests
| Test | Type | Maps to |
|---|---|---|
| Open app in browser with network stub and verify visible location is `Chicago, IL`; ensure app displays fetched weather for Chicago request | E2E smoke | end-to-end validation of `App.jsx` coordinate + label updates |

## Coverage Rationale
This plan is intentionally pyramid-weighted: most checks are **unit-level** (fast validation of string/condition logic and trigger semantics), fewer **integration** tests verify fetch/render wiring, and a single **E2E smoke** confirms user-visible behavior. The highest-risk edge case is the workflow trigger behavior change from trimming to non-trimming; explicit negative coverage is included to prevent command-trigger regressions.
