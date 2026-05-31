# Test Plan: PR #16

| Field | Value |
|---|---|
| **PR** | [#16 — feat: add weekly weather forecast for Minneapolis, MN](https://github.com/brooney12/ae-bootcamp-capstone/pull/16) |
| **Generated** | 2026-05-31 15:40:46 UTC |
| **Triggered by** | @brooney12 |
| **Model** | GitHub Models · gpt-4o |
| **Prompt tokens** | 2524 |
| **Completion tokens** | 1121 |
| **Total tokens** | 3645 |
| **Estimated cost (USD)** | $0.0294 |

---

---

### Test Plan: Weekly Weather Forecast for Minneapolis,

**Summary**  
This change introduces a new " Week" section to the weather app, displaying a 7-day weather forecast for Minneapolis, MN The feature fetches daily weather data from the Open-Mo API and renders it in a responsive grid format. The test plan ensures that the new functionality is, meets the acceptance criteria, and adheres to the pyramid best practices.

---

#### Unit Tests  
> Goal: Validate individual logic units isolation.

| Test Case | Description | Input / Scenario Expected Outcome |
|-----------|-------------|------------------|------------------|
| **TestformatDayShort` for "Today"** | EnsureformatDayShort` correctly identifies today's date. | Input Today's date in `YYYY-MM-DD` format. | "Today". |
| **Test `formatDayShort for other dates** | Ensure `formatDayShort` correctly formats other dates. | Input: "2023-1010". | Returns "Tue". |
|Test `formatDayShort` for edge cases** | Test `formatDay` with invalid or empty input. | Input:null`, `undefined`, `""`, invalid date. | Returns `undefined` or throws an appropriate error |
| **Test `getWeatherInfo` for valid inputs** | Ensure `getWeatherInfo` returns correct weather icon for weather codes. | Input: `weather_code = `, `isDay = true`. | Returns the icon for partly cloudy day. |
| **Test `getWeather` for invalid inputs** | Ensure `getWeatherInfo handles invalid weather codes gracefully. | Input: `_code = 999`, `isDay = false`. Returns a default or fallback icon. |
| **Test state initialization** | Verify that `daily` state is initialized. | Mock API response with daily data. |daily` state matches the mock API response. |
|Test rendering of weekly forecast** | Ensure the weekly renders correctly based on `daily` state. |: Mock `daily` state with 7 days of. | Each day is rendered with correct name, icon, high/low, and precipitation. |

---

#### Integration Tests  
 Goal: Validate interactions between components, services, or data.

| Test Case | Description | Scope | Expected Outcome |
|-----------|--------------------|------------------|
| **Test API request for data** | Ensure the app correctly fetches daily weather data from Open-Meteo API | API request to `API_URL` with `&daily` and `&forecast_days=` parameters. | API response includes `daily` with 7 days of weather information. |
| **Test API error** | Ensure the app handles API errors gracefully. | Simulate API failure (e., 500 error). | `error` state is, and an error message is displayed to the user.| **Test daily data integration** | Verify that the fetched daily data is correctly mapped to the UI. | Mock response with daily data. | The UI displays the correct names, icons, high/low temperatures, and values for 7 days. |
| ** responsive grid layout** | Ensure the weekly forecast grid adjusts correctly for different sizes. | Resize viewport to 3 breakpoints (7, 4 3 columns). | Grid layout updates to display the number of columns at each breakpoint. |

---

#### UI / E2E Tests _(critical flows only)_  
> Goal: Validate end-end critical user journeys that cannot be covered at lower layers| Test Case | User Flow | Why UI layer? | Expected Outcome |
|-----------|--------------------------|------------------|
| **Test weekly forecast display** | User visits the app and sees the weekly forecast for Minneapolis, MN. | Verifies entire end-to-end flow: API request, state updates, and UI. | Weekly forecast is displayed with correct data for 7 days. |
|Test error message display** | User visits the app and the API request fails. | Verifies the experience in case of API failure. | An error message is displayed and no forecast data is shown. |
| **Test case: missing daily data** | User visits the, but the API response lacks `daily` data. Verifies how the app handles incomplete responses. | Weekly forecast section is not displayed, and errors are thrown. |

---

#### Coverage Notes  
-Risks or Gaps**:  
  - The is hardcoded to display weather for Minneapolis, MN If future requirements involve supporting multiple cities, additional tests will be needed validate dynamic city selection.
  - The `formatDay` function relies on correct date parsing. If the API changes the date format, this function may break.
  The current implementation does not include any loading indicators for the weekly forecast. Users may experience a delay without if the API response is slow.
  
- **Recommendations**:  
  - Add unit tests for the CSS grid breakpoints to ensure responsive behavior is consistent browsers.
  - Consider adding a test for accessibility (.g., screen reader compatibility) for the weekly forecast section.
  -actor the API URL construction into a separate function to improve testability and maintainability--- 

---
*Auto-generated by the QA Test Planner workflow. Review and update as implementation proceeds.*
