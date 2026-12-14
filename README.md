# 🌦 Weather App

A Flutter weather app: search any city and get current conditions plus hourly and daily forecasts, with a redesigned animated UI, a compass, a Jalali (Persian) date converter and a Gemini chat page. University project, Islamic Azad University, Tehran West (spring 2025).

> **Credits:** the app started from [AkhrievSuleym/weather_app](https://github.com/AkhrievSuleym/weather_app), which provided the Clean Architecture + BLoC base (forecast and search). I redesigned the UI and added the features listed under *What I added*.

## ✨ Features

- 🔎 **City search** with the WeatherAPI search endpoint
- 🌡 **Current weather** plus **hourly and multi-day forecasts**
- ☀️ Widgets for **UV index, sunrise/sunset, moonset, humidity, pressure and wind**
- 📴 **Offline fallback**: the last forecast is cached with `shared_preferences` and shown when there is no connection
- 🧭 **Compass** page (`flutter_compass`, with permission handling)
- 📅 **Gregorian ⇄ Jalali date converter** (`shamsi_date`)
- 🤖 **Gemini chat** page (`flutter_gemini`)

### What I added on top of the base

- Redesigned home screen: flip cards, 3D/tilt images, bouncing widgets and gradient styles
- Detail widgets: UV index, sunrise/sunset/moonset, progress bars and weather-icon widgets
- App menu with Compass, Date Conversion, Gemini and Info pages
- Double-tap-to-exit, error and loading states, generated assets/fonts (`flutter_gen`)
- Moved the Gemini key out of the code into `--dart-define`

## 🏗 Architecture

Clean Architecture in three layers, with BLoC for state:

```
lib/feature/
├── data/          # remote + local data sources, models, repository impl
├── domain/        # entities, repository contracts, use cases (GetForecast, SearchLocation)
├── presentation/  # ForecastBloc, SearchBloc, pages, widgets, styles
└── service/       # get_it + injectable dependency injection
```

Failures are returned as `dartz` `Either` values.

**Main packages:** flutter_bloc · get_it · injectable · dartz · equatable · http · envied · shared_preferences · internet_connection_checker · go_router · flutter_gemini · shamsi_date · flutter_compass · weather_icons · flutter_tilt · animations

## 🚀 Run it

1. Get a free [WeatherAPI](https://www.weatherapi.com/) key and set it as `forecastApiKey` in `lib/env/env.dart` (the placeholder value is `"apikey"`)
2. Generate code:
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```
3. Run, passing your Gemini key at build time (no key is stored in the repo):
   ```bash
   flutter run --dart-define=GEMINI_API_KEY=your_key
   ```

---

Made by **[Parsa Banitaba](https://parsabanitaba.ir)** · [LinkedIn](https://www.linkedin.com/in/parsabanitaba/)
