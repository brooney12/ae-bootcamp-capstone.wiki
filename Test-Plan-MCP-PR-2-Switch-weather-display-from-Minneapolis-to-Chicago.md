# MCP Test Plan: PR #2

| Field | Value |
|---|---|
| **PR** | [#2 — Switch weather display from Minneapolis to Chicago](https://github.com/brooney12/ae-bootcamp-capstone/pull/2) |
| **Generated** | 2026-05-31 02:48:20 UTC |
| **Triggered by** | @brooney12 |
| **Provider** | MCP via GitHub Copilot CLI |
| **Model** | gpt-5.3-codex |
| **Premium requests** | 1 |
| **Output tokens** | 3092 |
| **Estimated cost (USD)** | N/A |

---

## Summary
PR #2 changes two behaviors:  
1. **Weather app target location** in `src/App.jsx` from Minneapolis to Chicago (latitude/longitude constants and rendered label).  
2. **Workflow trigger parsing** in `.github/workflows/generate-test-plan.yml` to remove `trim(...)` and use `startsWith(github.event.comment.body, '/generate-test-plan')`.

I inspected PR metadata, changed file patches, PR comments, and repo issues context via MCP tools. **No linked GitHub issue with explicit acceptance criteria was found**, so tests are mapped directly to the code changes and inferred acceptance goals.

## Unit Tests
| Test | Maps to change / AC | Key assertions (incl. edge/error) |
|---|---|---|
| `buildApiUrl_usesChicagoCoordinates` | `src/App.jsx` LAT/LON update | API URL contains `latitude=41.8781` and `longitude=-87.6298`; old Minneapolis values absent. |
| `render_showsChicagoLocationLabel` | `src/App.jsx` location label update | Rendered location text is exactly `Chicago, IL`. |
| `workflowTrigger_acceptsExactCommand` | workflow `if` expression change | `/generate-test-plan` evaluates as trigger-eligible. |
| `workflowTrigger_acceptsCommandWithGuidance` | workflow `if` expression change | `/generate-test-plan focus on error states` evaluates as trigger-eligible. |
| `workflowTrigger_rejectsMcpVariant` | workflow guard requirement | `/generate-test-plan-mcp` does **not** trigger this workflow. |
| `workflowTrigger_rejectsLeadingWhitespaceCommand` | removal of `trim(...)` | `  /generate-test-plan` should not trigger (behavioral change due to removed trim). |
| `workflowTrigger_rejectsNonMatchingPrefixes` | command routing safety | `/generate-test`, `generate-test-plan`, empty body, newline-only body do not trigger. |

## Integration Tests
| Test | Maps to change / AC | Key assertions |
|---|---|---|
| `app_fetchesChicagoForecastAndRenders` | `src/App.jsx` coordinate switch + UI label | Mock network layer; verify request URL uses Chicago coords and UI shows Chicago label with returned data. |
| `app_handlesChicagoRequestFailurePath` | Existing error path, now with new URL target | Simulate non-OK/failed fetch; error UI still renders and no stale Minneapolis label appears. |
| `workflow_job_condition_truthTable` | workflow condition refactor | Validate job runs for PR comment events with `/generate-test-plan` and `/generate-test-plan <guidance>`, and does not run for invalid/whitespace-prefixed variants. |

## UI / E2E Tests
| Test | Maps to change / AC | Key assertions |
|---|---|---|
| `weatherCard_displaysChicagoEndToEnd` | User-visible location switch | In browser test with mocked API response, verify weather card shows `📍 Chicago, IL` and expected weather metrics render normally. |

## Coverage Rationale
This plan is weighted toward **unit tests first** (command parsing and location/URL correctness), then **integration** (App fetch/render flow and workflow condition behavior), with **minimal E2E** for a single user-visible smoke path. That balance gives fast, high-signal regression protection for the exact PR deltas while still covering critical end-user behavior and edge/error cases introduced by removing `trim(...)`.
