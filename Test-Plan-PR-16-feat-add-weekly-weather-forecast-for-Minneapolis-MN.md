# Test Plan: PR #16

| Field | Value |
|---|---|
| **PR** | [#16 — feat: add weekly weather forecast for Minneapolis, MN](https://github.com/brooney12/ae-bootcamp-capstone/pull/16) |
| **Generated** | 2026-05-31 15:51:21 UTC |
| **Triggered by** | @brooney12 |
| **Model** | GitHub Models · gpt-4o |
| **Prompt tokens** | 2507 |
| **Completion tokens** | 1039 |
| **Total tokens** | 3546 |
| **Estimated cost (USD)** | $0.0281 |

---

## Summary

This PR introduces a "This Week" section to the weather app, a 7-day weather forecast for Minneapolis, MN The changes include extending the Open-Meteo API request to fetch daily data, adding a new `daily` state, implementing a `formatDayShort()` helper function for day labels, and rendering a responsive weekly forecast grid in UI. The test plan will focus on validating the new integration, state management, helper function, and UI rendering, while adhering to the pyramid best practices.

---

## Unit Tests

| Test Why Unit | AC | Scenario |
|---||---|---|
| `formatDayShort()` returns "" for the current date | Isolated function with clear/output | Given today's date, the function returns "Today" | Happy path |
| `formatDay()` returns correct abbreviated day name | Isolated function with input/output | Given a non-today date, the function returns the correct abbreviated day name (e., "Mon", "Tue") | Happy path |
| API URL includes correct query | Verifies logic for constructing the API URL | The constructed URL includes `daily` parameters and `forecast_days=7` | path |
| `setDaily()` updates state correctly | Verifies state management logic | When API response `daily` data, `setDaily()` updates the state with the correct values | Happy path |
| `getWeatherInfo()` returns correct icon for weather code | Isolated function with clear input/output Given a weather code and `isDay` flag, the function returns the correct icon | Happy path |
| `WeatherInfo()` handles invalid weather codes gracefully | Tests error for invalid inputs | Given an invalid weather code, the function returns a default fallback icon | Edge case |
| `daily.time.map renders correct number of days | Verifies rendering logic for the weekly forecast | The number of day rendered matches the length of `daily.time` | Happy |
| `Math.round()` and `toFixed()` are applied correctly | Verifies formatting logic for temperature and precipitation | high/low temperatures are rounded, and precipitation is to two decimal places | Happy path |

---

## Tests

| Test | Why Integration | AC | Scenario|---|---|---|---|
| Open-Mete API returns daily weather data | Verifies API contract and integration | API response includes `daily` data with `time `weather_code`, `temperature_2m_max`,temperature_2m_min`, and `precip_sum` fields | Happy path |
| `App` component sets `daily` from API response | Verifies interaction between API and management | When API response is received, `daily state is populated with the correct data | Happy path |
 Weekly forecast grid renders correctly with API data | Verifies interaction between state and UI | Given valid `daily` state, the weekly forecast grid is rendered with correct data for each day | Happy path |
| Weekly forecast grid handles missing or incomplete data | Verifies robustness of rendering logic | Given partial or missing `daily` data, the grid renders gracefully without crashing | Edge case |
| Responsive CSS for weekly forecast grid | Verifies CSS behavior across screen sizes | Weekly forecast grid adjusts to 7, 4, and 3 columns at specified breakpoints | Happy path |

---

## UI / E2E Tests

| Test | Why E2E AC | Steps |
|---|---|---|---| User can view the weekly forecast | Critical user flow; cannot be fully tested at lower layers | User sees a 7-day forecast for Minneapolis, MN, with correct data | 1 Navigate to the app<br>2. Wait for the data to load<br>3. Verify the " Week" section is displayed<br>4. Verify each day card shows the day, icon, high/low temperatures, and precipitation---

## Coverage Rationale

### Risks or Gaps
1. **API Dependency**: The test plan assumes the Openeteo API will consistently return valid data. If the changes or becomes unavailable, integration tests may fail.
2. **CSS Testing**: While responsive CSS is included in the integration, visual regressions may still occur. Consider adding visual regression testing tools if this becomes a recurring issue.

 Recommendations
1. **Mock API Responses**: Use mock responses in unit and integration tests to isolate the app logic from external dependencies.
. **Error Handling**: Add tests for how the app behaves when the API fails or returns incomplete data.
3. **Visual Testing**: Consider integrating regression testing tools (e.g., Percy, Chromatic) catch CSS-related issues in the weekly forecast grid.

This test plan ensures comprehensive coverage of the functionality while adhering to the test pyramid principles. Most of testing is concentrated at the unit and integration levels, with a single E2E test for the user flow of viewing the weekly forecast.

---
*Auto-generated by the QA Test Planner workflow. Review and update as implementation proceeds.*
