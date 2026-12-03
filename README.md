# SkyCast – Weather Dashboard

A responsive, client-side weather dashboard built with HTML, CSS and vanilla JavaScript.

## Features
- Search weather by city name
- Current temperature and feels-like temperature
- Humidity, wind speed and atmospheric pressure
- Weather condition icon and local observation time
- Fetch API with async/await
- Error handling for unknown cities and failed requests
- Responsive layout and accessible status messages
- No API key required

## API used
This project uses the free [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) to find city coordinates and the [Open-Meteo Forecast API](https://open-meteo.com/en/docs) to retrieve current weather data.

## Run the project
1. Extract the ZIP file.
2. Open the `weather-dashboard` folder in VS Code.
3. Open `index.html` using Live Server, or open the file directly in a browser.
4. Search for a city such as Chennai, London or Tokyo.

An internet connection is required to retrieve live weather data.

## Files
- `index.html` – page structure
- `styles.css` – responsive styling
- `script.js` – API requests, JSON processing and DOM updates
- `favicon.svg` – browser tab icon
