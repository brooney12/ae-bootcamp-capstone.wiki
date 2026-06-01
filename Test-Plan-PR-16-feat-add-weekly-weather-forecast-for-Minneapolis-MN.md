# Test Plan: PR #16

| Field | Value |
|---|---|
| **PR** | [#16 — feat: add weekly weather forecast for Minneapolis, MN](https://github.com/brooney12/ae-bootcamp-capstone/pull/16) |
| **Generated** | 2026-06-01 20:56:03 UTC |
| **Triggered by** | @brooney12 |
| **Model** | GitHub Models · gpt-4o |
| **Prompt tokens** | 2529 |
| **Completion tokens** | 1340 |
| **Total tokens** | 3869 |
| **Estimated cost (USD)** | $0.0327 |

---

## Summary
This PR introduces a "This Week" to the weather app, displaying a 7-day for Minneapolis, MN. It includes changes to the Open-Meteo API request, new state management for weather data, a helper function for formatting day names, and a responsive UI grid for displaying the weekly forecast. The test plan will focus on validating functionality at the unit and integration levels, with limited UI2E tests for critical user flows.

## Unit Tests

1. **TestDayShort function**
   - Why unit: This function independently and transforms a date string into a formatted day name, which is a discrete piece of logic   - AC: Ensure the function correctly formats dates as day names and labels today's date as "Today."
   - Scenario:
     - Input: "2023-10-01", today's date is "3-10-01"
     - Expected Output: "Today"
     - Input: "2023-10-02", today's date is "2023-10-01"
     Expected Output: "Mon"
     - Input "2023-10-03", today's date is "2023-10-01"
 - Expected Output: "Tue"

2. **TestWeatherInfo function**
   - Why unit: This function maps codes to icons and descriptions, which is isolated logic can be tested independently.
   - AC: Ensure correct mapping of weather codes to icons and descriptions for both day and night.
   - Scenario:
     - Input: `code = 1`, `isDay = true`
     - Expected Output: `{ icon: "☀️", description: "Clear sky" }`
     - Input: `code = 2`, `isDay = false`
     - Expected Output: `{ icon: "🌙", description: "Partly cloudy" }`

3. ** daily state initialization**
   - Why unit: Validates the `daily` state is correctly initialized when API is fetched.
   - AC: Ensure `daily` is populated with the correct data structure from the API response   - Scenario:
     - Input: Mock API with `daily` data
     - Expected: `daily` state matches the structure and of the mock response.

4. ** rendering of weekly forecast cards**
   - Why unit: Ensures that the correct number day cards is rendered based on the `daily` state.
   - AC: Verify that the number of day matches the number of days in the forecast.
   Scenario:
     - Input: `daily.time = ["3-10-01", "2023-10-02", "2023-10-03"]`
     - Expected Output: 3 day cards rendered.

5. **Test CSS classes**
   - Why unit: CSS rules are in the `App.css` file, and their can be validated at the unit level.
   - AC: the correct CSS classes are applied based on screen size.
   Scenario:
     - Input: Screen width = 120px
     - Expected Output: 7 columns in `.weekly-days     - Input: Screen width = 800px
     - Output: 4 columns in `.weekly-days`
 - Input: Screen width = 500px
     - Expected Output 3 columns in `.weekly-days`

## Integration Tests1. **Test API request for daily weather data   - Why integration: Validates the interaction between the app and the Open-Mo API, ensuring the correct data is fetched.
   - AC: Ensure the API request includes the `daily` parameters and returns the expected data structure   - Scenario:
     - Input: Mock API response with valid daily weather data
     - Expected Output: `daily` state is populated with the data.

2. **Test rendering of weekly forecast grid   - Why integration: Validates the interaction between the `daily` state and the rendering logic the weekly forecast grid.
   - AC: Ensure the displays correct data from the `daily` state.
   - Scenario:
     - Input: Mockdaily` state with 7 days of weather data
 - Expected Output: Grid displays 7 day cards correct weather icons, temperatures, and precipitation values.

3. **Test error for failed API requests**
   - Why integration:ates the app's ability to handle API errors gracefully.
   - AC: Ensure the displays an error message when the API request fails.
   Scenario:
     - Input: Simulate API failuree.g., network error)
     - Expected Output: Error message displayed to the user

## UI / E2E Tests

1. ** weekly forecast display**
   - Why E2E: This is a critical user flow ensure the weekly forecast is visible and correctly displayed.
   AC: Ensure the weekly forecast section is visible and displays accurate data for Minneapolis, MN.
   Steps:
     1. Navigate to the weather app.
     2 Wait for the page to load.
     3. Verify "This Week" section is visible.
    4. Confirm that 7 day cards are with correct weather data.

2. **Responsive design weekly forecast grid**
   - Why E2E: Valid the user experience across different screen sizes, which cannot be tested at lower layers.
   - AC: Ensure the weekly forecast grid adjusts to 7, 4, 3 columns based on screen size.
   - Steps:
     . Navigate to the weather app.
     2. Resize the browser window to 1200px width and verify  columns are displayed.
     3. Resize browser window to 800px width and verify4 columns are displayed.
     4. Resize the browser window to 500px width and verify3 columns are displayed.

## Coverage Rationale
The plan focuses on validating the new functionality introduced in this PR, with the majority of tests the unit and integration layers to ensure adherence to the test pyramid. Unit tests cover isolated functions and state initialization, while integration tests validate API and data rendering. UI/E2E tests are limited critical user flows, such as verifying the visibility and responsiveness of the weekly forecast section. No are recommended for unrelated areas of the codebase, as the current weather card, as they are outside scope of this change.

---
*Auto-generated by the QA Test Planner workflow. Review and update as implementation proceeds.*
