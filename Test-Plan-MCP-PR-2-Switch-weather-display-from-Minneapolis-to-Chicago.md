# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-30 15:12:43 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 3832 |
| **Estimated cost (USD)** | N/A |

---

## Summary
PR **#2** updates two areas:  
1. `src/App.jsx` switches weather coordinates from Minneapolis to Chicago and updates the UI label to **Chicago, IL**.  
2. `.github/workflows/generate-test-plan.yml` changes trigger logic from `startsWith(trim(comment), '/generate-test-plan')` to `startsWith(comment, '/generate-test-plan')` (no trimming).

**Linked issue context:** no linked GitHub issue/acceptance criteria were discoverable from PR metadata, body, comments, or repo issues, so tests are mapped to explicit PR code changes.

## Unit Tests
| ID | Test | Maps to |
|---|---|---|
| UT-1 | Validate `API_URL` is built with `latitude=41.8781` and `longitude=-87.6298`. | Code change in `src/App.jsx` constants (Chicago coordinates). |
| UT-2 | Render component and assert location text is exactly `Chicago, IL`. | Code change in `src/App.jsx` location label. |
| UT-3 | Workflow condition parser check: comment body `"/generate-test-plan"` satisfies `startsWith(...)`. | Workflow trigger change in `.github/workflows/generate-test-plan.yml`. |
| UT-4 (edge) | Workflow condition check: comment body `"   /generate-test-plan"` does **not** satisfy `startsWith(...)` anymore. | Edge case introduced by removing `trim(...)`. |

## Integration Tests
| ID | Test | Maps to |
|---|---|---|
| IT-1 | Mock Open-Meteo call and verify request URL uses Chicago coordinates end-to-end from component mount to fetch invocation. | `src/App.jsx` coordinate update. |
| IT-2 | With successful weather payload, verify page shows `Chicago, IL` and weather card data together (location + API response rendering). | Combined UI + fetch behavior after city switch. |
| IT-3 (error) | Simulate API failure and verify error state still renders correctly while location remains `Chicago, IL`. | Regression protection around changed location + existing error handling path. |

## UI / E2E Tests
| ID | Test | Maps to |
|---|---|---|
| E2E-1 | In browser, load app and confirm visible city label is `Chicago, IL` and weather content appears. | Primary user-facing acceptance of city switch. |
| E2E-2 (minimal workflow smoke) | On a PR, post comment `/generate-test-plan` and confirm workflow triggers; post `   /generate-test-plan` and confirm it does not trigger. | Trigger behavior after removing `trim(...)`. |

## Coverage Rationale
This plan follows a pyramid balance: most checks are **unit** (constants, label text, trigger expression), fewer **integration** tests verify fetch/render wiring, and only **minimal E2E** validates critical user-visible behavior and workflow trigger smoke. Edge/error coverage focuses on the key risk introduced by the workflow change (leading whitespace no longer accepted) and API failure resilience after city updates.
