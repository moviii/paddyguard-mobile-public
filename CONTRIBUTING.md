# Contributing to PaddyGuard Mobile

## Find your first task

Browse [good first issues](https://github.com/moviii/paddyguard-mobile-public/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) or [help wanted](https://github.com/moviii/paddyguard-mobile-public/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22). Check existing comments and linked pull requests before starting. If a task is free, describe your approach in a comment so others can coordinate.

### Flutter, Android and localization

Work inside `paddyguard_mobile/`. Change source strings in `lib/l10n/app_{en,si,ta}.arb` and run `flutter gen-l10n`. Keep the placeholders consistent. For UI changes, use an emulator, synthetic records and a small display. Report clipping, overlap or unreadable translated text with the [multilingual layout bug template](.github/ISSUE_TEMPLATE/layout_bug.md), including the locale, text scale and affected route. A written reproduction with fictional records is enough.

## Submit a change

1. Fork the project and create a short branch from the current `main`. A small documentation change can be made in the GitHub web editor.
2. Follow the [setup guide](README.md#setup). Keep one user problem per pull request. Avoid unrelated formatting or regenerated files.
3. Check your work using the guidance below. Include the environment and results in your pull request, along with any skipped checks.
4. Open the pull request against `moviii/paddyguard-mobile-public:main`. Use `Closes #123` only if the change resolves the entire issue. Revise on the same branch when reviewers leave feedback.

## Check your work

From `paddyguard_mobile/`, run `flutter pub get`, `flutter gen-l10n`, `flutter analyze` and `flutter test`. For visual changes, check English, Sinhala and Tamil with normal and enlarged text. Describe hardware or model features you could not check.

For a documentation change, preview the rendered Markdown, follow relative links and check the instructions from a clean checkout. For a bug fix, describe what failed before the change and how to reproduce the corrected result.

## Privacy and collaboration

Never attach farmer photos, coordinates, personal phone numbers, real help-centre records, credentials or research data. Keep uploads disabled. Do not publish treatment or field recommendations without qualified review.

Tell the maintainer privately about sensitive defects. Avoid public reproduction details for security problems. Keep feedback specific and respectful, give credit for others' work and submit only material you can share under the [MIT license](LICENSE).
