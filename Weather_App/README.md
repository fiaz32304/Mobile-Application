# Weather App with Weather API & SQLite Local Database Storage

A modern Flutter Weather application integrated with live Weather API (OpenWeatherMap) and local SQLite database storage.

---

## 🌟 Key Features

1. **Live Weather Dashboard**:
   - Displays real-time weather parameters including **Temperature**, **Humidity**, **Wind Speed**, **City Name**, and **Weather Conditions**.
   - Interactive City Selector (London, New York, Tokyo, Paris, Dubai) and live search bar.

2. **SQLite Local Database Storage**:
   - Automatically saves all fetched weather records into a local SQLite database file (`weather_database.db`).
   - View complete weather history records with timestamps, temperature, humidity, and wind speed.

3. **Robust UX & Error Handling**:
   - Animated loading indicators while fetching live weather data.
   - SnackBar notifications and error handling for invalid cities or network issues.

---

## 🏗️ Application Architecture

```
lib/
├── main.dart                          # App Entrypoint & Live Weather Dashboard
├── models/
│   └── weather_data.dart              # Weather Model (City, Temp, Condition, Humidity, Wind, Timestamp)
└── services/
    ├── weather_api_service.dart       # OpenWeatherMap API Service Client
    └── database_helper.dart           # SQLite Database Helper (Local File Storage)
```

---

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (v3.13.3 or higher)
- Dart SDK

### Installation & Execution

1. Fetch dependencies:
   ```bash
   flutter pub get
   ```

2. Perform static code analysis:
   ```bash
   flutter analyze
   ```

3. Run unit & widget tests:
   ```bash
   flutter test
   ```

4. Launch the application:
   ```bash
   flutter run
   ```
