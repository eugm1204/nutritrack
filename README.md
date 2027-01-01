# NutriTrack

NutriTrack is a Flutter nutrition-tracking application for iOS and the web. It combines meal-photo analysis with editable food entries, a daily nutrition dashboard and manual logging, so users can review estimates rather than relying on them blindly.

[Web app](https://eugm1204.github.io/nutritrack/) · [Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)

## Features

- **Photo-based meal logging:** Google Gemini estimates food items, portions, calories and macronutrients; users can review and edit the results before saving.
- **Manual food logging:** search Open Food Facts and the local food list, or enter items manually.
- **Nutrition dashboard:** daily calorie goals, meal history and a seven-day overview.
- **Personal settings:** calorie and nutrition goals, weight and objectives.
- **Authentication:** Supabase email/password or magic-link sign-in, with optional Google and Apple authentication.

NutriTrack is a developing project, not a medical device. Photo-based estimates may be inaccurate and should not be used as a substitute for professional nutrition or medical advice.

## Project architecture

| Component | Purpose |
| --- | --- |
| Flutter / Dart | iOS and web interface |
| Riverpod and GoRouter | Application state and navigation |
| Supabase | Authentication, PostgreSQL, storage and Edge Functions |
| Google Gemini | Meal-image analysis |
| Open Food Facts | Food search and product information |
| GitHub Actions | Web deployment and iOS build workflows |

```text
lib/
  core/          Configuration, theme and routing
  models/        Application data models
  services/      Data access and AI integration
  providers/     Riverpod state management
  features/      Authentication, dashboard, meal logging and settings
supabase/
  schema.sql     Database schema and row-level security policies
  functions/
    analyze-meal/index.ts
.github/workflows/
  build-web.yml  Web build and GitHub Pages deployment
  build-ios.yml  iOS build workflow
test/            Flutter tests
```

## Getting started

### Prerequisites

- Flutter (stable) with a Dart SDK compatible with [pubspec.yaml](pubspec.yaml).
- A Supabase project for authentication and storage.
- A Gemini API key if you want to use meal-image analysis.

Clone the repository and install dependencies:

```bash
git clone https://github.com/eugm1204/nutritrack.git
cd nutritrack
flutter pub get
```

### Configure Supabase

1. Create a test project at [Supabase](https://supabase.com).
2. In its SQL Editor, apply [supabase/schema.sql](supabase/schema.sql).
3. Enable the Email authentication provider. Keep email verification enabled for a public installation.
4. Deploy the [analyze-meal](supabase/functions/analyze-meal/index.ts) Edge Function.
5. Set `GEMINI_API_KEY` as a server-side Edge Function secret. Optionally set `GEMINI_MODEL` to an available model supported by your Gemini account. Obtain your own key from [Google AI Studio](https://aistudio.google.com/).
6. Ensure the function's required Supabase environment variables are available: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`. Never expose the service-role key or Gemini API key in the Flutter client.

**Known setup gap:** the current Edge Function expects an `analysis_logs` table for rate limiting, but the committed base schema does not define that table. Fresh deployments may need additional schema work before AI meal analysis can function. Use a disposable test project while developing.

### Run locally

Replace the example values with the URL and publishable/anon key of your test Supabase project:

```bash
flutter run -d chrome --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_ANON_KEY=YOUR_PUBLISHABLE_OR_ANON_KEY
```

The existing web build is linked above. On an iPhone, the web app may also be added to the Home Screen from Safari. Camera support depends on browser permissions; gallery upload is an alternative.

### Optional sign-in providers

- **Google:** create a Web OAuth client in Google Cloud, use your Supabase Auth callback URL as an authorized redirect URI, and configure Google in Supabase Auth with the OAuth client credentials.
- **Apple:** configure Sign in with Apple in an Apple Developer account and Supabase Auth. The Apple sign-in control is currently disabled by `AppConfig.showAppleLogin` in [lib/core/config.dart](lib/core/config.dart); enable it only after completing the provider configuration.

### Build and deploy

- [Web workflow](.github/workflows/build-web.yml): configure the `SUPABASE_URL` and `SUPABASE_ANON_KEY` GitHub Actions secrets and set GitHub Pages to serve the `gh-pages` branch. The workflow builds and publishes the web app on pushes to `main` or manual runs.
- [iOS workflow](.github/workflows/build-ios.yml): run manually or trigger with a version tag. Signed iOS distribution requires Apple's signing credentials and provisioning profile. The existing workflow also attempts an unsigned build when no signing certificate is configured; unsigned builds are not directly installable through the normal iOS distribution process.

### Run checks

```bash
flutter analyze
flutter test
```

## Privacy and external services

A configured deployment uses Supabase to store account and meal data and may send meal images to Google Gemini for analysis. The current schema makes the meal-photo storage bucket publicly readable; review and harden the storage configuration before hosting real user data. Use synthetic meals and test accounts when developing or sharing screenshots. External providers have their own terms, data policies and usage limits.

## Contributing

Contributions to accessibility, translations, food-data integration, documentation, tests, privacy and bug fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

The project's original source code is available under the [MIT License](LICENSE). Third-party dependencies and external services remain subject to their own licenses and terms.
