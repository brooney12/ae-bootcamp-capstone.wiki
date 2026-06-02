# Test Plan: PR #22

| Field | Value |
|---|---|
| **PR** | [#22 — feat: add weekly weather forecast for Minneapolis, MN](https://github.com/brooney12/ae-bootcamp-capstone/pull/22) |
| **Generated** | 2026-06-02 16:30:11 UTC |
| **Triggered by** | @brooney12 |
| **Model** | GitHub Models · gpt-4o |
| **Prompt tokens** | 2482 |
| **Completion tokens** | 1060 |
| **Total tokens** | 3542 |
| **Estimated cost (USD)** | $0.0283 |

---

## Summary
This PR introduces a 7-day weather feature to the weather app, displayed below the current card. It extends the Open-Meteo API call to fetch daily forecast data, adds state for the daily forecast, and renders a responsive grid of cards with weather details. The test strategy will focus on validating the new logic API integration, state management, and rendering, with minimal/E2E tests for critical user flows.

## Unit Tests

1. **DayShort function**
   - Why unit: This is a standalone utility function that formats dates into short, including "Today" for the current day.
   AC: Ensures correct formatting for today and other days.
   - Scenario:
     - Happy path: Input a date string for today and verify it returns "Today."
     Edge case: Input a date string for a future or day and verify it returns the correct weekday abbreviation.

2. **getWeatherInfo function**
   - Why unit: This function maps weather to icons and descriptions, which is isolated logic.
   AC: Ensures correct mapping of weather codes to icons and descriptions.
 - Scenario:
     - Happy path: Input valid weather and verify the correct icon and description are returned.
     - Edge case: Input an invalid weather code and verify it handles gracefully (e.g returns a default icon).

3. **Daily forecast state initialization**
   - Why unit: Valid the state initialization logic for the `daily` forecast data   - AC: Ensures `daily` state is correctly populated with API response data.
   -:
     - Happy path: Mock API response with valid forecast data and verify the state is correctly set.
     - Edge case: Mock response with missing or malformed daily data and verify the state it gracefully.

4. **Rendering of day cards**
   - Why unit: Valid the rendering logic for individual day cards based on the `` state.
   - AC: Ensures each card correctly displays the name, icon, high/low temperatures, and precipitation.
   -:
     - Happy path: Mock `daily` with valid data and verify the rendered output matches expectations.
     - Edge case: `daily` state with missing or empty data and verify UI handles it gracefully (e.g., no cards rendered).

## Integration Tests

1. ** call for daily forecast**
   - Why integration: Validates the interaction between the app and the Open-Meteo API for fetching daily forecast data   - AC: Ensures the API call fetches the correct data fields and handles errors appropriately   - Scenario:
     - Happy path: Mock the API response valid daily forecast data and verify the app correctly processes and stores the data.
     - case: Mock the API response with an error or missing and verify the app handles it gracefully (e.g., an error state).

2. **Rendering weekly forecast section**
   - Why integration: Validates the interaction between the `daily` state and rendering of the weekly forecast section.
   - AC: Ensures the weekly forecast section is displayed only when `daily state is populated.
   - Scenario:
     - Happy: Mock `daily` state with valid data and verify the weekly forecast section is rendered correctly.
     - Edge case: Mock `daily` state as null empty and verify the weekly forecast section is not rendered.

3. **State update on response**
   - Why integration: Validates the flow data from the API response to the state and then the UI.
   - AC: Ensures the state is correctly when the API call succeeds or fails.
   -:
     - Happy path: Mock the API response with valid data and verify the `daily` state is and the UI reflects the new data.
     - Edge: Mock the API response with an error and verify the `error` state is updated and the displays an error message.

## UI / EE Tests

1. **View weekly**
   - Why E2E: Validates the critical user flow of viewing the weekly weather forecast, which involves multiple layers (API, state, and UI   - AC: Ensures the user can view the forecast as expected.
   - Steps:
     1 Navigate to the weather app.
     2. Wait for the page to load and the weekly forecast section to appear.
     3. Verify the "This Week" title is displayed.
    4. Verify the grid contains 7 day cards with weather details (name, icon, high/low, precipitation).

## Coverage Rationale
The test plan prioritizes unit tests for isolated logic like utility functions, state management, and rendering. Integration tests focus on validating the interaction between the API,, and UI components. A single E2E test included to verify the critical user flow of viewing the weekly forecast. No additional UI/E2 tests are suggested, as the rendering and state management are covered at lower layers. Areas like CSS styling are excluded from testing as they are not testable in this context.

---
*Auto-generated by the QA Test Planner workflow. Review and update as implementation proceeds.*
