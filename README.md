# Weather App

A simple browser-based weather app that lets you search for a city and view its current temperature, humidity, and weather conditions.

## Features

- Search weather by city name
- Display current temperature in Celsius
- Display humidity and weather description
- Show a weather emoji based on conditions
- Display input and API error messages

## Technologies

- HTML
- CSS
- JavaScript
- OpenWeatherMap API

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/paramgosar13-droid/Weather-App.git
   cd Weather-App
   ```

2. Open `index.html` in a browser.

For local development, you can use any simple static server, such as:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## API Configuration

The app uses an OpenWeatherMap API key in `script.js`. Replace the existing key with your own key from [OpenWeatherMap](https://openweathermap.org/api).