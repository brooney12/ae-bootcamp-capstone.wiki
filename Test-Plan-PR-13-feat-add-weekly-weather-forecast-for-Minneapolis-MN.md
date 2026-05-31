# Test Plan: PR #13

| Field | Value |
|---|---|
| **PR** | [#13 — feat: add weekly weather forecast for Minneapolis, MN](https://github.com/brooney12/ae-bootcamp-capstone/pull/13) |
| **Generated** | 2026-05-31 14:27:10 UTC |
| **Triggered by** | @brooney12 |
| **Model** | GitHub Models · gpt-4o |
| **Prompt tokens** | 2443 |
| **Completion tokens** | 1123 |
| **Total tokens** | 3566 |
| **Estimated cost (USD)** | $0.0291 |

---

---

### Test Plan: Weekly Weather Forecast for Minneapolis,

**Summary**  
This feature introduces a weekly weather forecast view for, MN. It extends the Open-Meteo API to include daily weather data (max/min temperature, weather, and precipitation sum) and displays this data in a new "This Week in Minneapolis, MN" card below the current conditions card. The card includes a list of days with their respective weather icons, high/low temperatures, and precipitation levels. The feature also includes a `formatDayShort` helper function formatting day labels and responsive CSS styles for the weekly forecast card.

---

#### Tests  
> Goal: Validate individual logic units in isolation| Test Case                  | Description                                                                 | Input /                                                                 | Expected Outcome                                                                 |
|----------------------------||---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| `formatDayShort` - Today | Verify that the function correctly identifies and formats today's date     | Input: Today's date (e.g., "2023-10-01").                                       | Output: "Today".                                                                |
 `formatDayShort` - Other   | Verify that the function correctly formats other dates.                    | Input: "2023-10-".                                                            | Output: "Mon, Oct 2". |
| API URL construction       | Verify that the API includes the correct `daily` parameters.           | None (static URL).                                                              | URL contains `daily=temperature_2m_max,temperature_2m_minweather_code,precipitation_sum`. |
| `getInfo` - Icon    | Verify that the correct icon is returned based on weather code and isDay.  | Input: weather `1`, isDay `true`.                                          | Output Corresponding icon for weather code `1` during the day.                |
| `App` - Weekly state       | Verify that the `weekly` state is populated correctly from the API.        | Mock API response with daily weather data.                                      | `weekly` state contains correct daily weather data.                         |
| `App` - Error handling     | Ensure errors during calls are handled gracefully.                     | Simulate API failure                                                           | `error` state is set with the message.                                    |

---

#### Integration Tests  
> Goal: Validate interactions between components, services or data layers.

| Test Case                     | Description                                                                                      | Scope                                                                                     | Expected Outcome                                                                 |
|---------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| API response mapping          | Verify that the API response is correctly mapped to `weather` and `weekly` states.              | Mock API response with current and weather data.                                    | `weather` and `weekly` states are populated with the correct data.              |
| Weekly card rendering          | Verify that the weekly card renders correctly with the API data.                                | Mock `weekly state with sample data.                                                     | Weekly card displays correct day labels, icons, temperatures, and precipitation.|
| Responsive design              | that the weekly card is responsive across different screen sizes.                        | Resize the to small, medium, and large screen sizes.                              | Weekly card adjusts layout appropriately (e.g spacing, alignment).            |
| Error state rendering          | that the error message is displayed when the API call fails.                             | Simulate API failure.                                                                     | Error message is displayed to the user.                                         |

---

#### UI / E2E Tests _(critical flows only)_  
> Goal: Validate end-to-end critical user journeys that cannot be covered lower layers.

| Test Case                     | User Flow                                                                                       | Why UI layer?                                                                             | Expected Outcome                                                                 |
|-------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Weekly forecast display       | Verify a user can view the weekly weather forecast for Minneapolis, MN. | Requires end-to-end validation of API call, state, and UI rendering.              | Weekly forecast card is displayed with correct data for Minneapolis, MN.        |
| Today's weather formatting    | Verify that the "Today" label is displayed for the current day the weekly forecast.          | Requires end-to-end validation of date formatting and UI rendering.                       | "Today" is displayed for the current day in the weekly forecast card.            |
| Data accuracy                 | Verify that the data displayed matches the API response.                                        | Requires end-to validation of API integration and UI rendering.                       | Data displayed in the weekly forecast card matches API response.             |

---

#### Coverage Notes  
- **Risks or Gaps**:  
  - The feature is currently hardcoded to display weather for Minneapolis,. If the location changes dynamically in the future, additional will be required to validate location-based weather data.
  - The `DayShort` function assumes the date format from the API response will always be `YYYY-MM-DD`. If the API changes this format, the function may break.
  - No tests are included for the CSS styles. Visual regression testing tools (e.g., Percy, Chromatic) could be used to ensure consistent styling across.

- **Recommendations for Improving Testability**:  
  - Consider isolating API calls into a separate service or utility module to simplify mocking and testing.
  - Add PropTypes or TypeScript types to validate the structure of the `weekly` state and ensure API response changes are caught early.
  - Introduce a feature flag or configuration to support testing with different locations in the future.

---

---
*Auto-generated by the QA Test Planner workflow. Review and update as implementation proceeds.*
