# AGENTS.md

`datacub` on pub.dev: product analytics for Flutter apps on Android and iOS. One package, no dependencies besides Flutter.

Repo rule: one repo per SDK language. This repo holds the Flutter/Dart SDK only. TypeScript/JS SDKs (`@datacub/web`, `@datacub/react-native`, `@datacub/server`) live in [datacub/sdk](https://github.com/datacub/sdk); any other language gets its own `datacub/<language>` repo. History up to 1.0.1 was in `datacub/sdk/packages/flutter`.

| Path | What |
|---|---|
| `lib/src/client.dart` | The SDK |
| `lib/src/scrub.dart` | The privacy filter, a port of `datacub/sdk`'s `scrub.ts` |
| `lib/src/observer.dart` | The screen observer |
| `android/` (Java), `ios/` (Swift, CocoaPods and SwiftPM) | Only answer one `info` call: app id, version, build, OS version and a private folder |
| `test/corpus/pii.json` | A copy of the PII corpus `datacub/sdk` generates. CI (`corpus` job) fails when it differs from `datacub/sdk` main |
| `example/integration_test` | Runs on an Android emulator and an iOS simulator in CI |
| `scripts/` | `new-app.sh` builds a brand-new app with datacub added; `from-pub.sh` and `ios-test.sh` for the device runs |

```sh
flutter pub get
flutter analyze lib test && flutter test     # unit tests against a local server
```

Rules:
- Don't break the public API or the batch format the ingestion server accepts.
- Never collect form values, passwords, card numbers, national IDs, tokens or device identifiers, and no fingerprinting. Consent and revoke must keep working.
- Supports Flutter 3.10 and later with no dependencies: CI tests 3.10, 3.24 and stable, builds a new app with each, and runs the example on an Android emulator and an iOS simulator (CocoaPods and SwiftPM). Don't use newer Dart or Flutter APIs, and keep the native part to the `info` call.
- The corpus belongs to `datacub/sdk`. When the `corpus` job fails, copy `packages/web/test/corpus/pii.json` from there and port the `scrub.ts` change to `scrub.dart`. Never edit the copy by hand.
- Never republish a version. Conventional commit titles: `fix:` and `feat:` release. release-please bumps the version and CHANGELOG, merges its own release PR and tags `flutter-vX.Y.Z`, and `publish-flutter.yml` uploads to pub.dev by OIDC (environment `pub.dev`). `chore:` releases nothing. Nothing is published by hand.
