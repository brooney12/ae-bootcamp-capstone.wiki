# Test Plan: PR #16

| Field | Value |
|---|---|
| **PR** | [#16 — feat: add weekly weather forecast for Minneapolis, MN](https://github.com/brooney12/ae-bootcamp-capstone/pull/16) |
| **Generated** | 2026-05-31 15:47:53 UTC |
| **Triggered by** | @brooney12 |
| **Model** | GitHub Models · gpt-4o |
| **Prompt tokens** | 2521 |
| **Completion tokens** | 1218 |
| **Total tokens** | 3739 |
| **Estimated cost (USD)** | $0.0309 |

---

---

### Test Plan: Weekly Weather Forecast for Minneapolis,

**Summary**  
This change introduces a "This Week" section to the weather app, displaying a 7-day weather forecast for Minneapolis, MN The feature extends the Open-Meteo API request to daily weather data, processes the response, and renders it in a responsive grid format. The testing strategy validate the correctness of the data fetching, processing, rendering at the appropriate layers of the test pyramid.

---

#### Unit Tests  
 Goal: Validate individual logic units in isolation.

| Case | Description | Input / Scenario | Expected Outcome |
|-----------|-------------|------------------------------------|
| `formatDayShort()` - | Ensure "Today" is returned for the current date. | Input: `formatDayShort("2023-10-12")` when today is `2023-10-12`. | Output: `"Today"`. |
| `formatDayShort()` - Non-today | Ensure correct short day name is returned for non-current dates | Input: `formatDayShort("2023-10-13")` when today is `2023-10-12`. | Output: `"Fri"`. |
| `getInfo()` - Daytime weather | Ensure correct weather is returned for a given weather code during the day. Input: `getWeatherInfo(2, true)` (e.g., partly cloudy during the day). | Output: `{ icon: "🌤" }`. |
| `getInfo()` - Nighttime weather | Ensure correct weather icon is returned a given weather code at night. | Input:getWeatherInfo(2, false)` (e.g., partly cloudy at night). | Output: `{ icon: "🌙" }`. |
| State initialization | Ensure initial state is set correctly. | On component. | `weather` and `daily` are `null`, `loading` is `true`, `error` is `null`. |
| API handling | Ensure state updates correctly after successful API response | Mock API response with `current` and `daily` data. | `weather` and `daily are populated with API data, `loading` isfalse`, `error` is `null`. |
| error handling | Ensure error state is set when API call fails. | Mock API response with an error. | `error` is set `loading` is `false`. |
| Rendering logic No data | Ensure no weekly forecast is rendered when `daily` isnull`. | `daily = null`. | Weekly section is not rendered. |
| Rendering logic - With | Ensure weekly forecast is rendered when `daily` is populated. | `daily` contains mock data. | Weekly forecast section is rendered with correct data. |

---

#### Integration Tests  
> Goal: Validate interactions between components, services, or data layers.

| Test Case | Description | Scope | Expected Outcome |
||-------------|-------|------------------|
| API request for daily weather | the app sends the correct API request to fetch daily weather. | Mock the API request and inspect the request URL. | API request includes `daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_sumforecast_days=7`. |
| API response integration | Ensure the app correctly processes the API response and updates the state. | API response with valid daily weather data. | `daily` state is populated with the correct data. |
| Weekly forecast rendering | Ensure the weekly forecast grid is rendered correctly based on the `daily` state. | Populate `daily` state with mock data. | Weekly forecast grid displays 7 days with correct icons, temperatures, and precipitation values |
| Responsive grid layout | Ensure the forecast grid adjusts correctly for different screen sizes. | Test with screen: 1200px, 768px, 480px. | Grid displays 7, 4, and  columns, respectively. |

---

#### UI / E2 Tests _(critical flows only)_  
> Goal: Validate end-to-end critical user journeys that cannot be covered at lower layers.

| Test Case | User Flow | Why UI layer? | Expected Outcome |
|-----------|-----------|---------------|------------------|
| View weekly forecast | User visits the app views the weekly weather forecast for Minneapolis, MN. | Validates full user journey, including API integration, state updates, and UI rendering. | The app displays a 7-day forecast with correct icons, temperatures, and precipitation values for, MN. |
| Responsive design | User resizes browser window to different screen sizes. | Validates visual, which cannot be tested at lower layers. | Weekly forecast grid adjusts to 7, 4, and 3 columns for large, medium, and small screens, respectively. |

---

 Coverage Notes  
1. **Risks or Gaps**  
   - The feature is currently hardcoded to display weather for Minneapolis, MN. If the location changes in the, additional tests will be required to validate dynamic location handling.
   The `getWeatherInfo()` function relies on the correctness the weather code-to-icon mapping. Any changes to the API's weather codes may require to this mapping and corresponding tests.

2. **Areas Difficult to Test**  
   - Visual fidelity of the responsive design is challenging to test programmatically. Manual testing or visual regression testing toolse.g., Percy, Applitools) are recommended for comprehensive coverage.

3. **Recommendations for Improvingability**  
   - Consider abstracting the API request logic into a module to simplify mocking and testing.
   - Add Prop or TypeScript to validate the structure of the `daily state and API response data.
   - Introduce utility function to handle API errors consistently, making it to test error handling logic.

---

---
*Auto-generated by the QA Test Planner workflow. Review and update as implementation proceeds.*
