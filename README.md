# Industrial Training – Flutter Projects

A collection of Flutter applications built during industrial training. The repository is organized as multiple independent Flutter projects (one per assignment/module), each demonstrating a different set of Flutter concepts and packages.

> Repository: https://github.com/taxin1/IndustrialTrainingFlutter

## Projects overview

| Folder | App | What it demonstrates |
|---|---|---|
| lutter_application_1 | Student ID Card | Static UI layout, theming, google_fonts, simple state to switch font/background |
| lutter_application_2 | ID Card Generator | Form input, ile_picker (web image upload), navigation to a generated ID card view |
| lutter_application_3 | Note Picker (Note app) | lutter_riverpod state management, go_router navigation, shared_preferences persistence, settings (font size/theme), note create/edit |
| lutter_application_4 | Hacker News Reader | Fetching data from the Hacker News API (http), lutter_riverpod providers, multi-page UI (stories, detail, favorites), local DB helper (sembast/local storage) |
| lutter_application_5 | Ghorer Bazar (E-commerce app) | Larger app structure (models/providers/services/screens/widgets), Riverpod, Supabase auth/service integration, local storage with Sembast, env config via .env (lutter_dotenv), cached images |
| lutter_application_6 | LM Studio Chat | Chat UI backed by an LM Studio (OpenAI-compatible) local server, Riverpod, http streaming/SSE client, Sembast (web/io) for local persistence, settings (dark mode/font scale) |

## Tech stack

- **Flutter / Dart** (Flutter SDK 3.x, Dart SDK ^3.9.2 for most apps)
- **State management:** lutter_riverpod / Riverpod
- **Routing:** go_router (app 3)
- **Networking:** http (Hacker News API, LM Studio API)
- **Local storage:** shared_preferences (app 3), sembast (+ sembast_web) (apps 4/6), Sembast in app 5
- **Backend/auth:** supabase_flutter (app 5, optional at runtime)
- **Utilities/UI:** google_fonts, ile_picker, cached_network_image, lutter_dotenv

## Repository structure

`	ext
IndustrialTrainingFlutter/
├── flutter_application_1/   # Student ID card UI
├── flutter_application_2/   # ID card generator (form -> card)
├── flutter_application_3/   # Note-taking app (Riverpod + GoRouter)
├── flutter_application_4/   # Hacker News reader
├── flutter_application_5/   # Ghorer Bazar e-commerce app
└── flutter_application_6/   # LM Studio chat client
`

Each folder is a standard Flutter project (lib/, ndroid/, ios/, web/, windows/, macos/, linux/, 	est/, pubspec.yaml).

## Getting started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (3.x recommended)
- A device/emulator (Chrome, Windows desktop, Android emulator, etc.)

Verify your setup:
`ash
flutter --version
flutter doctor
`

### Run any project
`ash
cd flutter_application_<n>
flutter pub get
flutter run
`

Examples:
`ash
# Note app
cd flutter_application_3
flutter pub get
flutter run -d chrome

# Hacker News reader
cd ../flutter_application_4
flutter pub get
flutter run
`

## Project notes

### lutter_application_1 – Student ID Card
- Displays a styled student ID card for Islamic University of Technology.
- Buttons to cycle fonts (Google Fonts) and card gradient colors.

### lutter_application_2 – ID Card Generator
- Enter student details in a form and generate a preview ID card.
- Supports image upload via ile_picker (web).

### lutter_application_3 – Note Picker
- Create/edit notes with a simple editor.
- Settings page for font size and light/dark theme.
- Uses Riverpod for state and GoRouter for navigation; preferences persisted locally.

### lutter_application_4 – Hacker News Reader
- Loads stories from the official Hacker News Firebase API.
- Story list, detail view, and favorites.
- Built with Riverpod providers and an HTTP data layer.

### lutter_application_5 – Ghorer Bazar
- A more complete e-commerce-style Flutter app (Ghorer Bazar).
- Includes auth/cart/category/product providers, screens, widgets, and service layers.
- Integrates Supabase and local Sembast storage; reads config from a .env file.
- The app is written to fall back gracefully if .env/Supabase are not configured.
- To enable Supabase features, create a .env file in lutter_application_5/ with the required keys (see lib/config/env_config.dart / lib/services/supabase_service.dart).

### lutter_application_6 – LM Studio Chat
- A local-chat client that talks to an [LM Studio](https://lmstudio.ai/) server using an OpenAI-compatible /v1/chat/completions endpoint.
- Supports streaming responses, chat threads, and basic settings (dark mode, font scale).
- Run LM Studio locally and load a model, then point the app to your LM Studio base URL/model (configured in the app's settings/providers).

## Build

`ash
cd flutter_application_<n>
flutter build apk      # Android
flutter build web      # Web
flutter build windows  # Windows (desktop support enabled)
`

## Author

- **Tahsin** ([@taxin1](https://github.com/taxin1))

## Notes

These projects were created as part of industrial training exercises and are intended for learning/demonstration purposes.
