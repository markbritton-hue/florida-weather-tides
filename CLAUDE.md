# B&H Florida App (weather, radar, alerts & tides)

## Stack
- Static client-side web app: HTML + Bootstrap 5 + Font Awesome, vanilla JS, no build step
- Weather: Open-Meteo (no key). Tides: NOAA CO-OPS predictions API (no key)
- Nearest tide station is found from the NOAA station list (cached in localStorage `flwStations`)

## Rules
- Keep it a single static page unless asked otherwise.
- Tide data is predictions only; not for navigation.
