# Test Plan: PR #22

| Field | Value |
|---|---|
| **PR** | [#22 — feat: add weekly weather forecast for Minneapolis, MN](https://github.com/brooney12/ae-bootcamp-capstone/pull/22) |
| **Generated** | 2026-06-01 21:24:55 UTC |
| **Triggered by** | @brooney12 |
| **Model** | GitHub Models · gpt-4o |
| **Prompt tokens** | 2482 |
| **Completion tokens** | 1589 |
| **Total tokens** | 4071 |
| **Estimated cost (USD)** | $0.0362 |

---

## Summary
This PR adds a 7-day weather feature to the weather app for Minneapolis, MN. changes include extending the API call to fetch daily forecast data, updating the state management to store this data, and rendering new "This Week" section with a grid of day cards displaying weather details. The test strategy will focus on validating the data transformation logic, API integration, and the rendering of the forecast UI, adhering to the test pyramid principles.

## Unit Tests

1. ** `formatDayShort()` function**
   - Why unit: This is a standalone utility function transforms date strings into formatted day labels and identifies "Today".
   - AC: Correctly formats date strings and identifies "Today" based on the current date.
   - Scenario:
     - Input: `"202310-01"`, Current date: `"2023-10-01"`
       - Expected Output: `"Today"`
     - Input: `"2023-10-"`, Current date: `"2023-10-01"`
       - Expected Output: `"Mon"`
     Input: `"2023-10-03"`, Current date: `"2023-10-"`
       - Expected Output: `"Tue"`

2 **Test `getWeatherInfo()` function for daily weather**
   - Why unit: This function maps weather codes icons and descriptions, which is a self-contained logic.
   - AC: Correctly maps weather to the expected icon and description.
   - Scenario:
 - Input: `code: 1, isDay: true`
       - Output: `{ icon: "☀️",: "Clear sky" }`
     -: `code: 3, isDay: false`
       - Expected Output: `{ icon: "☁️", description: "y" }`
     - Input: `code 61, isDay: true`
       - Expected Output: `{ icon: "🌧️", description: "Rain showers" }`

3. **Test state initialization**
   - Why unit: Ensures the state variablesweather`, `daily`, `loading`, `error`) correctly initialized.
   - AC: State variables are to their expected default values.
   - Scenario     - Initial state:
       - `weather`: `null`
       - `daily`: `null`
       -loading`: `true`
       `error`: `null`

4. **Test rendering logic `weekly-days` grid**
   - Why unit: Verifies the logic for day cards based on the `daily` state.
   - AC: Each day in thedaily.time` array corresponds to a rendered `day-card` with correct data.
   - Scenario:
     - Input:
       `daily.time`: `["2023-10-01 "2023-10-02"]`
       -daily.weather_code`: `[1, 3]`
       - `daily.temperature2m_max`: `[75, 72]       - `daily.temperature_2m_min`: `[55, 50]`
       - `daily.precipitation`: `[0.1, 0.0]`
     - Expected Output:
       - Two `day` elements rendered with:
         - Day names: `"Today"`, `"Mon         - Icons: `"☀️"`, `"☁️"`
         - Highs: `75°`, `72°`
         - Lows: `55°`, `50°`
         -cipitation: `💧 0.10"`, `💧0.00"`

## Integration Tests

1. ** Open-Meteo API integration for daily forecast**
   - Why integration Validates the interaction between the app and the external Open-Mete API, ensuring the correct data is fetched and in the application state.
   - AC: API call retrieves daily forecast data for Minneapolis, MN, and updates `daily` state correctly.
   - Scenario:
     - API request:
       - Endpoint: `httpsapi.open-meteo.com/v1/forecast`
       - Query parameters: `latitude=44.9778&=-93.2650&dailyweather_code,temperature_2m_max,temperature_2m,precipitation_sum&forecast_days=7&temperature_unit=fahrenheit&wind_speed_unit=mph&timezone=America%2FChicago`
     - Expected Response:
       - `daily.time`: `["2023-10-01", "3-10-02", ...]`
 - `daily.weather_code`: `[1, 3, ...]`
       `daily.temperature_2m_max`: `[75 72, ...]`
       - `daily.temperature_2m_min`: `[55, , ...]`
       - `daily.precipitation`: `[0.1, 0.0 ...]`
     - State after API call:
       - `daily` contains the above data.

2. **Test rendering of weekly with API data**
   - Why integration: Ensures fetched data is correctly passed to the rendering logic and displayed in the UI.
   -: The `weekly-forecast` section renders correctly based on thedaily` state populated by the API response.
   - Scenario:
     - Mock API response:
       -daily.time`: `["2023-10-01", "2023-10-02"]`
       - `daily.weather_code`: `[1 3]`
       - `daily.temperature_2m_max`: `[75, 72]`
       `daily.temperature_2m_min`: `[55,50]`
       - `daily.precipitation`: `[0.1, 0.0]`
     - Expected Output:
       - Two `day-card` elements rendered with:
 - Day names: `"Today"`, `"Mon"`
         - Icons: `"☀️" `"☁️"`
         -s: `75°`, `72°`
         - Lows: `55°`, `50°         - Precipitation: `💧 0.10"`, `💧 0.00"`

## UI /2E Tests

1. **Verify weekly forecast rendering for**
   - Why E2E: This is a critical user flow ensure the feature works end-to-end, including API calls, state updates, UI rendering.
   - AC: The "This Week" section displays a 7-day forecast for Minneapolis MN, with correct weather data.
   - Steps:
     1. Navigate to the weather app.
     2. Wait for the page to load and the API call to complete     3. Verify the "This Week" section is visible below the current weather card.
     4. Confirm the section contains 7 `day-card` elements with correct day names, icons, high/low temperatures, precipitation values.

## Coverage Rationale
The test plan adheres to the test pyramid principles:
- **Unit tests** focus on isolated logic like utility functions, initialization, and rendering logic.
- **Integration tests** validate the interaction between the app and the Open-Meteo, ensuring the data is correctly fetched and passed to the.
- **UI/E2E tests** are limited to critical user flow: verifying the end-end functionality of the weekly forecast feature, as this is the business requirement.
Areas excluded from testing include CSS styling and responsiveness, as these are typically through visual inspection and manual testing.

---
*Auto-generated by the QA Test Planner workflow. Review and update as implementation proceeds.*
