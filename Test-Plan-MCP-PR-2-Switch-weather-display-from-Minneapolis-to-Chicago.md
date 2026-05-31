# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-31 02:42:50 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 3860 |
| **Estimated cost (USD)** | N/A |

---

## Summary
No linked GitHub issue was found for PR #2 (PR body has no `Fixes/Closes #...`, and repo issues search returned none), so acceptance criteria are derived from the PR diff:

1. **AC1:** Weather API request targets **Chicago** coordinates (`src/App.jsx`: `LATITUDE 41.8781`, `LONGITUDE -87.6298`).
2. **AC2:** UI location label shows **Chicago, IL** (`src/App.jsx` location span text change).
3. **AC3:** Workflow command parsing uses raw comment body (no `trim`) for `/generate-test-plan` trigger (`.github/workflows/generate-test-plan.yml` condition change).

## Unit Tests
| Test | Type | Maps to |
|---|---|---|
| Assert API URL builder includes `latitude=41.8781` and `longitude=-87.6298` exactly (string-level assertion on constants/URL composition). | Unit | **AC1** (`src/App.jsx` coord constant diff) |
| Render component with mocked successful weather payload and assert location text is exactly `Chicago, IL` (and `Minneapolis, MN` is absent). | Unit | **AC2** (`src/App.jsx` location label diff) |
| Evaluate workflow `if` expression behavior with command strings: `"/generate-test-plan"` and `"/generate-test-plan extra"` pass; `" /generate-test-plan"` fails (leading-space negative due to removed `trim`). | Unit | **AC3** (`generate-test-plan.yml` trigger diff) |

## Integration Tests
| Test | Type | Maps to |
|---|---|---|
| Mock `fetch` in app runtime and verify request URL sent by `useEffect` uses Chicago coordinates, then UI renders returned weather values. | Integration | **AC1** + **AC2** (`src/App.jsx` request + render path) |
| Negative path: mock non-OK response/network failure and verify error banner renders while retaining no stale Minneapolis label. | Integration (error case) | Error handling path in `src/App.jsx` + regression guard for **AC2** |
| GitHub Actions trigger integration: post issue comments on a PR with bodies `"/generate-test-plan"`, `"/generate-test-plan guidance"`, and `" /generate-test-plan"`; confirm workflow runs only for first two. | Integration (edge case) | **AC3** (`generate-test-plan.yml` condition semantics) |

## UI / E2E Tests
| Test | Type | Maps to |
|---|---|---|
| Browser E2E with mocked API response: load app and validate visible location chip text is `📍 Chicago, IL`, weather card loads successfully, and no Minneapolis text appears anywhere. | UI/E2E | **AC2** (primary user-visible change), with **AC1** indirectly exercised |

## Coverage Rationale
This plan keeps a test-pyramid balance by concentrating on **unit checks for direct code edits** (coords, label, workflow predicate), then **targeted integration** for fetch/render and workflow-trigger behavior (including error/edge cases), with **one minimal E2E** to protect the user-visible city switch end-to-end.
