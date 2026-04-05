# Molecule

**An intelligent calorie tracker with gamified motivation—powered by AI, built with Flutter.**

Molecule goes beyond manual database lookups: describe a meal in plain language or add a photo, and the app helps infer ingredients, portions, and macros so logging stays fast and consistent. Daily targets and progress feedback turn calorie awareness into something you can *see* and sustain, not just tally.

The app is **open source (GPLv3)** and **privacy-oriented**: your diary stays yours; bring your own [OpenRouter](https://openrouter.ai/) key for AI features.

## Features

- **Smart logging**: Photo or text input with AI-assisted breakdown of calories and macros.
- **Goals and feedback**: Set calorie and macro targets and track how your day lines up—structured like a game loop (clear objectives, visible progress).
- **Gamified mindset**: Designed so consistency and streaks matter—making healthy habits easier to stick with over scrolling endless food lists.
- **Cross-platform**: Web, Android, Linux, macOS, and Windows.
- **Activities**: Log activity and estimated calories burned alongside food.

## Getting started

### Prerequisites

- [Flutter SDK](https://flutter.dev/docs/get-started/install)
- [OpenRouter API key](https://openrouter.ai/) (for AI-powered logging)

### Install

1. Clone the repository and enter the project directory.

   ```bash
   git clone https://github.com/johnkeysceo-cmd/Molecule
   cd Molecule
   ```

2. Install dependencies.

   ```bash
   flutter pub get
   ```

3. Run the app.

   ```bash
   flutter run
   ```

### Configuration

1. Open the app and go to **Settings**.
2. Enter your **OpenRouter API key**.

For **Google Drive sync** (and web sign-in), build with your OAuth web client credentials (from [Google Cloud Console](https://console.cloud.google.com/)):

```bash
flutter run --dart-define=GOOGLE_OAUTH_CLIENT_ID=your-client-id.apps.googleusercontent.com --dart-define=GOOGLE_OAUTH_CLIENT_SECRET=your-secret
```

## Roadmap

- [x] Activity tracking with calories burned.
- [ ] Deeper gamification: streaks, milestones, and lightweight challenges.
- [ ] UX polish: repeated foods, richer stats, and smoother flows.
- [ ] Charts for weekly and monthly intake trends.
- [ ] Recipe builder: AI-generated recipes with save and diary integration.

## Built with

- **[Flutter](https://flutter.dev/)** — multi-platform UI toolkit.

## License

Licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE). Derivatives must remain open source; attribution is appreciated.

---
