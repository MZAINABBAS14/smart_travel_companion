# Smart Travel Companion ✈️

A feature-rich Flutter application for exploring beautiful places, checking real-time weather, and managing your favorites.

## Architecture Overview

```
lib/
├── core/
│   ├── constants/      # App-wide constants and strings
│   ├── theme/          # Light & dark theme definitions (Poppins font)
│   ├── utils/          # GoRouter navigation
│   └── error/          # Custom exceptions & Result<T> type
├── data/
│   ├── models/         # PlaceModel (Hive), WeatherModel, FilterModel
│   ├── datasources/
│   │   ├── remote/     # Dio-based API calls
│   │   └── local/      # Hive caching & favorites
│   └── repositories/   # PlacesRepository (combines remote + local)
├── presentation/
│   ├── screens/        # Home, Detail, Search, Favorites, Map, Profile, Splash
│   └── widgets/        # Reusable UI components
└── providers/          # Riverpod state management
```

## Features Implemented

### ✅ Core Features (Per Assignment)
- **Home Screen** — fetch from `jsonplaceholder.typicode.com/photos`, pull-to-refresh, search with 500ms debounce, filter chips (All/Favorites/Recent), AnimatedContainer, AnimatedOpacity, AnimatedList
- **Detail Screen** — Hero animation on image, image carousel with dot indicators, live weather from `api.open-meteo.com`, AnimatedSize expandable description, AnimatedSwitcher for weather loading states
- **State Management** — Full Riverpod 2.x with StateNotifier, Provider, StateProvider
- **Navigation** — GoRouter with named routes, ShellRoute for bottom nav, complex object passing via `extra`
- **Offline Support** — Hive persistence, Connectivity Plus detection, offline banner, automatic cache fallback
- **Error Handling** — Retry UI, empty states with animated illustrations, typed exceptions

### ✅ Bonus Features
- **Dark Mode** — Complete light/dark theme with persistence via SharedPreferences
- **Maps Integration** — Google Maps with place markers, info windows
- **Side Drawer** — Profile drawer with dark mode toggle
- **Pagination** — Infinite scroll with load-more

## APIs Used

| API | Purpose |
|-----|---------|
| `https://jsonplaceholder.typicode.com/photos` | Place images & data |
| `https://api.open-meteo.com/v1/forecast` | Real-time weather |
| Google Maps Flutter | Interactive map with markers |

## Setup Instructions

### 1. Clone & Install
```bash
git clone <repo-url>
cd smart_travel_companion
flutter pub get
```

### 2. Google Maps API Key
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Enable **Maps SDK for Android** and **Maps SDK for iOS**
3. Create an API key
4. Replace `YOUR_MAPS_API_KEY` in `android/app/src/main/AndroidManifest.xml`
5. For iOS, add to `ios/Runner/AppDelegate.swift`

### 3. Run
```bash
flutter run
```

### 4. Build APK
```bash
flutter build apk --release
```

## Evaluation Criteria Coverage

| Criterion | Weight | Implementation |
|-----------|--------|----------------|
| Architecture | 25% | Clean arch: datasources → repository → providers → UI |
| API + Errors | 20% | Dio + Result<T>, typed exceptions, retry UI |
| Animations | 20% | Hero, AnimatedList, AnimatedSize, AnimatedSwitcher, AnimatedContainer, AnimatedOpacity, AnimatedRotation |
| UI/UX | 15% | Poppins font, #6C63FF brand, custom cards, shimmer loading |
| Offline | 10% | Hive caching, connectivity detection, offline banner |
| Code Quality | 10% | Separated concerns, const constructors, no magic strings |

## Dependencies

```yaml
flutter_riverpod: ^2.4.9    # State management
go_router: ^13.0.0           # Navigation
dio: ^5.4.0                  # HTTP client
hive_flutter: ^1.1.0         # Local storage
cached_network_image: ^3.3.1 # Image caching
shimmer: ^3.0.0              # Loading skeletons
google_maps_flutter: ^2.5.3  # Maps
connectivity_plus: ^5.0.2    # Network detection
shared_preferences: ^2.2.2   # Theme persistence
```

## Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary | `#6C63FF` | Brand, buttons, accents |
| Red | `#FF6B6B` | Favorites/heart |
| Green | `#22C55E` | Live weather indicator |
| Yellow | `#F59E0B` | Offline banner |
| Dark BG | `#0F172A` | Dark mode background |
