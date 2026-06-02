# Test Plan: PR #22

| Field | Value |
|---|---|
| **PR** | [#22 — feat: add weekly weather forecast for Minneapolis, MN](https://github.com/brooney12/ae-bootcamp-capstone/pull/22) |
| **Generated** | 2026-06-02 14:32:09 UTC |
| **Triggered by** | @brooney12 |
| **Model** | GitHub Models · gpt-4o |
| **Prompt tokens** | 2482 |
| **Completion tokens** | 1320 |
| **Total tokens** | 3802 |
| **Estimated cost (USD)** | $0.0322 |

---

## Summary
This PR introduces a 7-day weather feature to the weather app, including a new " Week" section that displays daily weather details such as day name, weather icon, high/ temperatures, and precipitation. The Open-Meteo API is extended to fetch daily forecast data, which is in state and rendered in a grid format. The plan will focus on verifying the correctness of the new functionality the test pyramid layers, emphasizing unit tests for individual functions and integration tests for API interactions and data flow.

## Unit Tests

1. **Test `formatShort` for correct day labeling**
   - Why unit: is a pure function that transforms a date string into a day label, which can be tested independently.
   - AC: The function should correctly label current day as "Today" and other days as their short weekday names.
   - Scenario:
     - Input: Today's date string (e.g.,2023-10-10")
     - Expected Output "Today"
     - Input: A date string for a future (e.g., "2023-10-")
     - Expected Output: "Wed"

2. **Test `getWeatherInfo` for correct weather icon mapping**
   - Why unit: This function maps weather to icons based on whether it's day or night, which can be tested independently.
   - AC: The function should return the correct weather icon for given weather codes and day/night status.
   - Scenario:
     - Input: `weather_code=1, isDay=true`
     - Expected Output: Corresponding day icon
     - Input: `weather_code=1, isDay=false`
     - Output: Corresponding night icon

3. **Test state initialization**
   - Why unit: Verifies that the initial state values (`weather`, `daily`, `loading`, `error`) are correctly set.
   - AC: The state variables should initialize to their expected default values.
   - Scenario:
     - Expected Output: `weather=null`, `daily=null`, `loading=true`, `error=null`

4. **Test `setWeather` and `setDaily` state updates**
   - Why unit: Ensures that the state update functions correctly store the fetched data.
   AC: The state variables should update with the correct structure.
   - Scenario:
     - Input: API response with `current` and `daily` data     - Expected Output: `weather` and `daily` states should match the mock response

5. **Test rendering `day-card` elements**
   - Why unit:ifies the rendering logic for individual day cards based on the `daily` state.
   - AC: day card should display the correct day name, icon, high/low temperatures, and precipitation.
 - Scenario:
     - Input: Mock `daily` state with 7 days of data
     - Expected Output: 7 correctly rendered `day-card` elements with accurate data

## Integration Tests

1. **Test Open-Meteo API call for daily forecast data**
   - Why integration: Verifies the interaction between the app and the external Open-Meteo API, ensuring the correct data is fetched.
   - AC The API call should include the correct parameters and the expected daily forecast data.
   - Scenario:
     - Input: Trigger API call with Minneapolis coordinates     - Expected Output: Response includes `daily` data with `weather_code`, `temperature_2m_max`, `temperature_2m_min`, `precipitation_sum` for 7 days.

2. **Test data flow from API state**
   - Why integration: Ensures the fetched data is correctly stored in the `daily` state used for rendering.
   - AC: Data fetched from API should populate the `daily` state and be for rendering.
   - Scenario:
     - Input: Mock response with `daily` data
     - Expected Output `daily` state matches the mock response, and the UI reflects the data.

3. **Test error handling for API failures**
   - Why integration: Verifies the app's behavior when the API call fails.
   - AC: The `error` state should be updated, the UI should display an error message.
   - Scenario     - Input: Simulate API failure (e., network error)
     - Expected Output: `error` contains error message, and the UI displays the error.

## UI E2E Tests

1. **Verify "This" section displays correctly**
   - Why E2E: This validates the entire user flow, including API integration, state, and UI rendering, which cannot be fully tested at lower layers.
   - AC: The "This Week" section should display a 7-day forecast with accurate data for Minneapolis, MN.
   - Steps:
     1. Launch the app.
     2. Wait for weather data to load.
     3. the "This Week" section is visible.
     4. Confirm that 7 day cards are displayed with correct day names, icons, high/low temperatures, and precipitation.

2. **Responsive layout for "This Week" section**
   - Why E2: Ensures the UI adapts correctly to different screen sizes, which requires validation.
   - AC: The weekly forecast grid should to fit various screen sizes according to the CSS breakpoints.
   - Steps:
     1. Launch the.
     2. Resize the browser window to breakpoints (e.g., tablet, mobile).
     3. Verify the grid layout adjusts correctly without or misalignment.

## Coverage Rationale
The test prioritizes unit tests for the foundational logic, such as helper functions (`formatDayShort`, `getWeatherInfo`) and state management, ensuring robust coverage at the base of the test pyramid Integration tests focus on validating the API interaction and data between the backend and frontend. UI/E2 tests are limited to verifying the critical user flow of viewing the weekly forecast and ensuring responsive design, as these behaviors be fully validated at lower layers. No additional UI/EE tests are recommended to avoid redundancy with lower-tier. The plan excludes testing unrelated areas of the app, as the current weather card, as these are outside the scope of the changes in PR.

---
*Auto-generated by the QA Test Planner workflow. Review and update as implementation proceeds.*
