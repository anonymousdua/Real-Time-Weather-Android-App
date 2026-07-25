# RealTimeWeather

RealTimeWeather is an Android application built with Jetpack Compose that fetches current weather information for any searched location.

## Features

- Search for weather by city or location query
- Displays current temperature, condition, humidity, wind speed, UV, precipitation, local time, date, and location
- Uses Retrofit + Gson to call the WeatherAPI service
- Includes Compose UI and live data updates with `ViewModel`

## Technology

- Android Studio / Gradle Kotlin DSL
- Kotlin
- Jetpack Compose
- Retrofit 3
- Gson converter
- Coil Compose for image loading
- AndroidX Lifecycle / ViewModel

## Setup

1. Open the project in Android Studio.
2. Make sure the Android SDK is installed for API level 35.
3. If you want to use your own WeatherAPI key, update `app/src/main/java/com/example/realtimeweather/api/Constant.kt`:

```kotlin
object Constant {
    val apiKey = "YOUR_API_KEY"
}
```

4. Build and run the app on an emulator or physical device.

## Run

- Use the Android Studio Run configuration for the `:app` module.
- Or run from the command line:

```bash
gradlew assembleDebug
```

## Notes

- The app currently uses `WeatherAPI.com` via the `/v1/current.json` endpoint.
- The UI is implemented in `WeatherPage.kt` and the main screen is shown from `MainActivity.kt`.
- The current implementation stores the API key in source code; you may want to move this to a safer configuration or environment variable for production.

## Project Structure

- `app/src/main/java/com/example/realtimeweather/`
  - `MainActivity.kt`
  - `WeatherPage.kt`
  - `WeatherViewModel.kt`
  - `api/` - Retrofit service, models, and constants
  - `ui/theme/` - Compose theme definitions

## Dependencies

- `androidx.core:core-ktx`
- `androidx.lifecycle:lifecycle-runtime-ktx`
- `androidx.activity:activity-compose`
- `androidx.compose.material3`
- `androidx.compose.ui:ui`
- `androidx.compose.ui:ui-tooling-preview`
- `io.coil-kt:coil-compose`
- `com.squareup.retrofit2:retrofit:3.0.0`
- `com.squareup.retrofit2:converter-gson:3.0.0`

