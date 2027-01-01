# Contributing to NutriTrack

Thank you for taking an interest in NutriTrack. Contributions are welcome, including bug fixes, tests, accessibility improvements, translations and documentation.

## Getting started

1. Read the [README](README.md) and set up a separate development environment.
2. Check [open issues](https://github.com/eugm1204/nutritrack/issues) for existing discussions. For substantial changes, open an issue before implementing them.
3. Fork the repository, clone your fork and create a descriptive branch.
4. Install dependencies with `flutter pub get`. Use a test Supabase project and test accounts, not production credentials.
5. Make the smallest change that solves the problem. Keep unrelated refactoring out of the pull request.

## Areas where help is useful

- Improve the reproducibility of the Supabase setup, including the rate-limit table.
- Add tests for meal entry, editing and invalid API responses.
- Improve accessibility and the experience on small screens.
- Review privacy and storage behavior.
- Improve translations, developer documentation and error messages.

## Before opening a pull request

- Format modified Dart code with `dart format`.
- Run `flutter analyze` and `flutter test`; describe any checks you could not run and why.
- Include regression tests when practical.
- For UI changes, add screenshots or a short recording using synthetic test data.
- Explain the problem, what changed and how you tested it.
- Do not commit credentials, personal data, meal photos from real users or generated build artifacts.

## Reporting problems

For bugs, include reproduction steps, expected and actual behavior, the platform and any relevant sanitized logs. Search existing issues first.

Do not post secret keys, private account information or security exploit details in public issues. If private vulnerability reporting is enabled, use it; otherwise ask the maintainer for a private reporting channel without sharing sensitive details publicly.

Please keep discussions respectful and focused on the project. By submitting a contribution, you confirm that you have the right to submit it under the project's [MIT License](LICENSE).
