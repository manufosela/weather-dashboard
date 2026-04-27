# Weather Dashboard

## Goal
Build a small static web app where the user types a city, hits Search,
and sees the current weather plus a 5-day forecast. Pure static — no backend.

## Tech constraints
- Astro 5 + Lit 3 + Vitest 1.x
- Vanilla JavaScript (NO TypeScript)
- ES2024+
- pnpm as package manager
- All weather data from Open-Meteo (no auth required)

## APIs (no API key needed)
- Geocoding:  https://geocoding-api.open-meteo.com/v1/search?name=<city>&count=1&language=es&format=json
- Forecast:   https://api.open-meteo.com/v1/forecast?latitude=<lat>&longitude=<lon>&current=temperature_2m,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min,sunrise,sunset&timezone=auto

## Functional requirements
1. Input field for city name + Search button.
2. On search:
   - Geocode city; if no result, show "Ciudad no encontrada".
   - Fetch current weather + daily forecast (5 days) for those coords.
   - Display:
     - Current: city name, temperature, weather-code icon, sunrise/sunset, max/min today.
     - Forecast: 5-day list with date, weather icon, max/min.
3. Network error → show "No se pudo obtener el tiempo, reintenta".
4. Loading indicator while fetching.
5. Cache last successful search in localStorage (restore on reload).

## Architecture
- `src/services/geocoder.js` — wraps Geocoding API. Accepts an injected fetch for tests.
- `src/services/weather-client.js` — wraps Forecast API. Accepts an injected fetch for tests.
- `src/services/forecast-aggregator.js` — converts raw API response into UI-friendly structure (current + 5 daily).
- `src/services/weather-icons.js` — maps WMO weather code to emoji/short label.
- `src/components/weather-card.js` — Lit component for current conditions.
- `src/components/forecast-list.js` — Lit component for 5-day forecast.
- `src/pages/index.astro` — page that wires the search input + components.

## Tests required (Vitest)
- `geocoder.test.js` — happy path, not-found, network error.
- `weather-client.test.js` — happy path, network error.
- `forecast-aggregator.test.js` — hourly→daily aggregation, 5 days returned.
- `weather-icons.test.js` — WMO code mapping (codes 0, 1, 2, 3, 45, 51, 61, 71, 95).

## Acceptance criteria
- `pnpm install` succeeds.
- `pnpm test` passes all tests.
- `pnpm build` succeeds.
- `pnpm dev` opens at http://localhost:4321 and "Madrid" shows current + 5-day forecast.
- Bad input "asdkjfh" shows "Ciudad no encontrada".
- Reload after a successful search restores the last city from localStorage.

## Out of scope (do NOT implement)
- Server-side rendering.
- Authentication.
- More than 5 days of forecast.
- Styling beyond minimum readable layout.
- E2E tests with Playwright.
