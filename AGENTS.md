# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) working in this repository.

This repo is the source of `ionic-capacitor-tenjin`, a Capacitor plugin that exposes the Tenjin iOS and Android SDKs to Ionic/Capacitor apps. It is published to npm; apps consume the iOS side through CocoaPods (`IonicCapacitorTenjin.podspec`) or SPM (`Package.swift`, resolved from `node_modules` by Capacitor 8) and the Android side as a Gradle module (`android/`). The plugin is a thin bridge: the native Tenjin SDKs are closed-source binary dependencies pulled from CocoaPods/SPM and Maven.

## Commands

All from the repo root after `npm install` (or `npm ci`, as CI does).

- `npm run lint` — ESLint (`src/`), Prettier `--check` (TS/JS/CSS/HTML and Android Java via `prettier-plugin-java`), SwiftLint on `ios/`. CI's `lint.yml` runs exactly this on macOS.
- `npm run fmt` — autofix for the same three tools.
- `npm run build` — `clean` (rimraf `dist`) → `docgen` → `tsc` (to `dist/esm`) → rollup (`dist/plugin.js` IIFE, `dist/plugin.cjs.js`). Also runs on `prepublishOnly`.
- `npm run verify:android` — `cd android && ./gradlew clean build test`. Needs `node_modules` because `android/settings.gradle` points `:capacitor-android` at `../node_modules/@capacitor/android/capacitor`.
- `npm run verify:ios` — `xcodebuild -scheme IonicCapacitorTenjin -destination generic/platform=iOS` (scheme comes from `Package.swift`; resolves SPM packages over the network; macOS only).
- `npm run verify` — `verify:ios` + `verify:android` + `verify:web` (`verify:web` is just `build`). Not run in CI.
- Example app (`ionic-example/`): build the plugin first (`npm ci && npm run build` at root), then in `ionic-example/`: `npm ci`, `npx ng lint`, `npx ng build` (what `example.yml` runs). `npx cap sync` / opening the native projects is for on-device testing.

## Where things live

- `src/definitions.ts` — the public TypeScript API (`TenjinPlugin` interface). Source of truth for method names and option keys.
- `src/index.ts` — `registerPlugin<TenjinPlugin>('Tenjin')`; exports the named `Tenjin` object (there is no default export, despite the README's `import Tenjin from ...` snippet).
- iOS bridge: `ios/Sources/IonicCapacitorTenjinPlugin/TenjinPlugin.swift` (Swift, `CAPBridgedPlugin`) → `ios/Sources/TenjinImplementation/` (Obj-C wrapper, header in `include/`, separate SPM target) → `TenjinSDK`.
- Android bridge: `android/src/main/java/com/tenjin/plugins/capacitor/TenjinPlugin.java` (`@CapacitorPlugin(name = "Tenjin")`, parses `PluginCall`) → `Tenjin.java` (holds the `TenjinSDK` instance) → `com.tenjin:android-sdk`.
- Native SDK versions are pinned in three places: iOS in `IonicCapacitorTenjin.podspec` (`s.dependency 'TenjinSDK'`) and `Package.swift` (`tenjin-ios-sdk`, `exact:`) — these two must always be the same version; Android in `android/build.gradle` (`com.tenjin:android-sdk`). iOS and Android SDK versions are independent of each other.
- `README.md` "Available methods" and its table of contents are hand-written. `npm run build` runs `@capacitor/docgen --output-readme README.md`, but the README has no docgen placeholders, so nothing there is generated; `dist/docs.json` is the only docgen output.
- `package.json` `files` is the npm allowlist: `android/src/main/`, `android/build.gradle`, `dist/`, `ios/Sources/`, `ios/Tests/`, `Package.swift`, the podspec. Anything outside it (new Android files elsewhere, root docs such as `AGENTS.md`/`CLAUDE.md`) is not shipped. `ios/Tests/` is shipped because `Package.swift` declares a test target at that path.
- `ionic-example/` — Angular + Ionic + Capacitor 8 sample, depends on the plugin via `"ionic-capacitor-tenjin": "file:.."`. Its iOS `Podfile` and Android `capacitor.settings.gradle` point back at this repo's root/`android/`. Excluded from root ESLint/Prettier (`.eslintignore`, `.prettierignore`); it has its own `ng lint`.

## Architecture

- JS → native: each method in `definitions.ts` is dispatched by Capacitor by name to the iOS `@objc func <name>(_ call: CAPPluginCall)` listed in `pluginMethods` and the Android `@PluginMethod public void <name>(PluginCall call)`. There is no web implementation (`registerPlugin` gets no `web` option), so calls fail as unimplemented in a browser.
- Arguments always arrive as a single options object; native code reads keys with `call.getString("sdkKey")`, `call.getArray("params")`, `call.getObject("json")`, etc. Key names must match the property names in `definitions.ts`.
- Init lifecycle: `initialize({ sdkKey })` must run before anything else, then `connect()`. Both platforms call `setPluginVersion("ionic", <version>)` immediately before creating/initializing the SDK so the first connect carries it (`Tenjin.java#initialize`, `TenjinImplementation.m -initialize:`); keep that order.
- Android keeps the SDK in `Tenjin.instance`, which is `null` until `initialize`. Only `handleOpenUrl` null-checks it; every other method except the iOS-only stubs throws a `NullPointerException` if called first.
- iOS calls `TenjinSDK` class methods (some via `[TenjinSDK sharedInstance]`); there is no instance state in the wrapper.
- Threading: the wrapper never switches threads. Native calls run on the thread Capacitor dispatches plugin methods to (not the main thread on either platform). If a new native call requires the main thread, dispatch explicitly.
- Values resolved to JS must be objects: getters resolve `{ userId }`, `{ installationId }`, a dictionary for attribution info / user profile. Android converts `Map`/`List` values to `JSONObject`/`JSONArray` in `getUserProfileDictionary`.
- ILRD (`eventAdImpression*`): iOS serialises the `json` option to a string with `JSONSerialization` and calls `<network>ImpressionFromJSON:`; Android passes the `JSONObject` straight through. `TenjinImplementation.m` declares these iOS class methods in a local `TenjinSDK (IonicCapacitorTenjinILRD)` category used when importing `<TenjinSDK/TenjinSDK.h>`.
- iOS-only APIs (the SKAN `updatePostbackConversionValue*` methods) have Android stubs that log `Method not available on Android` and resolve.
- Capacitor compatibility: the plugin builds against Capacitor 6 (`devDependencies`, `peerDependencies: >=6`), SPM accepts `capacitor-swift-pm` 7..<9, and the example runs Capacitor 8. Native code must compile against all of these, so avoid Capacitor APIs newer than 6.

## Adding or changing a public API method

1. `src/definitions.ts`: add the signature to `TenjinPlugin` with a single options object and a `Promise` return. For getters, type the resolved object shape (`Promise<{ key: T }>`), since native resolves objects.
2. iOS wrapper: declare in `ios/Sources/TenjinImplementation/include/TenjinImplementation.h`, implement in `TenjinImplementation.m` calling `TenjinSDK`. New ILRD networks also go in the `IonicCapacitorTenjinILRD` category.
3. iOS bridge (`TenjinPlugin.swift`): add `@objc func <name>(_ call: CAPPluginCall)` and a `CAPPluginMethod(name: "<name>", returnType: CAPPluginReturnPromise)` entry in `pluginMethods`. Without the entry the method is unreachable from JS on iOS. Validate options with `guard` and `call.reject(...)`; resolve or reject on every path.
4. Android: add a wrapper method in `Tenjin.java`, then a `@PluginMethod` in `TenjinPlugin.java` with the exact same JS name. Resolve or reject on every path. For iOS-only methods, add a stub that logs and resolves (follow `updatePostbackConversionValue`).
5. If it needs a newer native SDK, bump the pins (podspec + `Package.swift` together; `android/build.gradle`).
6. `README.md`: add the section under "Available methods" and the table-of-contents entry, with parameters and platform notes.
7. Optionally exercise it in `ionic-example/src/app/home/home.page.ts` / `home.page.html`.
8. Run `npm run lint` and `npm run build`; build the example; test on an iOS and an Android device.

## Conventions

- TypeScript is compiled with TypeScript ~4.1 (`tsconfig.json`, `strict`, `noUnusedLocals/Parameters`); avoid newer syntax such as `satisfies`. `definitions.ts` uses local `JSONValue`/`JSONObject` types for free-form payloads.
- Style is enforced by `@ionic/eslint-config/recommended`, `@ionic/prettier-config` (also formats Java) and `@ionic/swiftlint-config`, all configured in `package.json`. Run `npm run fmt` rather than hand-formatting Java.
- Method names in `definitions.ts`, `pluginMethods`, the Swift `@objc func`, and the Java `@PluginMethod` must be identical. Obj-C wrapper selectors follow the iOS SDK's naming (e.g. `sendEventWithName:` for `eventWithName`).
- Error messages: iOS uses `call.reject("Failed to get <key> from call")`; Android rejects with the exception message or a short description (see `getStringParams`). Android logs with tag `TENJIN`.
- Keep the `ionic-example` SDK key an empty placeholder (`sdkKey: ''`).

## Gotchas

- **Type declarations don't match native results for some getters.** `getCustomerUserId` is typed `Promise<void>` but resolves `{ userId }`; `getAnalyticsInstallationId` is typed `Promise<string | null>` but resolves `{ installationId }`. Changing the types is a public API change; treat it as such.
- **Some iOS paths never settle the promise.** `getCustomerUserId` and `getAnalyticsInstallationId` don't resolve when the SDK returns `nil`; the `eventAdImpressionIronSource`/`TopOn` catch blocks don't reject. Don't copy these patterns into new methods.
- **Platform behaviour differs for missing options.** Android `setGoogleDMAParameters` defaults both flags to `true`; iOS rejects. Android `transaction`/`appendAppSubversion` pass possibly-null boxed values; iOS rejects. iOS `transaction` currently always rejects: `call.getDouble("unitPrice") as? NSDecimalNumber` is always nil (a Swift `Double` never casts to it); build prices with `NSDecimalNumber(value:)` and don't copy that cast. Check both sides when changing validation.
- **`optInParams`/`optOutParams` on Android must validate element types.** `getStringParams` rejects non-string elements; it replaced a cast that crashed with `ClassCastException`. Keep that validation.
- **The podspec and `Package.swift` must pin the same iOS SDK version**, or CocoaPods and SPM users get different native SDKs.
- **The podspec reads `version` from `package.json` and uses it as the git tag.** Tags are plain versions without `v` (`release-please-config.json` `tag-format`); don't change that independently.
- **SwiftLint must be pointed at `ios/`.** `node-swiftlint` writes its config to a temp dir, so `@ionic/swiftlint-config` exclusions don't match and an unscoped run lints `node_modules`. Locally, `node-swiftlint` only warns if the `swiftlint` binary is missing, so `npm run lint` can pass without linting Swift; install SwiftLint (CI uses Homebrew).
- **Native tests are placeholders.** `ios/Tests/.../TenjinTests.swift` only checks plugin registration, and `android/src/test`/`androidTest` contain template examples. Native behaviour is only verified on a device.
- **Example dependency overrides are deliberate.** Both `package.json` files carry overrides (e.g. Lodash) and the example pins specific majors; see `CONTRIBUTING.md` before touching them. `.github/dependabot.yml` disables version-update PRs for `ionic-example` and groups `@angular/*` security updates; Dependabot security PRs still arrive for both the root and the example.
- **`ionic-example/android/capacitor.settings.gradle` and `app/capacitor.build.gradle` are generated by Capacitor** (`npx cap sync`/`update`), as is the `capacitor_pods` block of the example `Podfile`. Don't hand-edit them; re-sync instead.

## Testing and verification

- Before a PR: `npm run lint` and `npm run build` at the root; for example-affecting changes, also `npx ng lint` and `npx ng build` in `ionic-example/` after building the plugin.
- For native changes, run `npm run verify:android` and `npm run verify:ios` locally (not in CI), then run the example on real iOS and Android devices (`npx cap sync`, open in Xcode / Android Studio) with a real SDK key that you don't commit.
- CI on every PR and push to `master`: `.github/workflows/lint.yml` (`npm ci && npm run lint`, macOS) and `.github/workflows/example.yml` (plugin `npm ci && npm run build`, then example `npm ci`, `ng lint`, `ng build`, Ubuntu). No CI job compiles the native code.

## Releases and versioning

- release-please (`release-please-config.json`, `.release-please-manifest.json`, `.github/workflows/release-please.yml`, `release-type: node`) opens a release PR on pushes to `master` that bumps `package.json`, `package-lock.json`, `.release-please-manifest.json`, `CHANGELOG.md`, and the `extra-files`; merging it tags and creates the GitHub release.
- `extra-files` hold the plugin version reported to Tenjin: `PLUGIN_VERSION` in `Tenjin.java` and `kTenjinIonicPluginVersion` in `TenjinImplementation.m`, between `x-release-please-start-version` / `x-release-please-end` markers. Don't edit them, the manifest, the package version, or `CHANGELOG.md` by hand, and don't remove the markers.
- When a release is created, the `publish` job checks out the tag, runs `npm ci && npm run build`, and publishes with `npm publish --provenance --access public` via npm trusted publishing. It must stay on a Node version that `npm@latest` supports (see the comment in the workflow).
- Native SDK bumps are ordinary PRs that edit the pins. History uses `feat:` when a native SDK gets a minor update (e.g. `feat: update Android SDK to 2.1.0 and iOS SDK to 1.21.0`) and `fix:` for patch-only updates.

## Commits and pull requests

- Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `build:`, `refactor:`, `test:`), imperative, lower-case summary. PRs are squash-merged, so the PR title becomes the commit and the `CHANGELOG.md` entry: `feat` → minor, `fix` → patch, `!` / `BREAKING CHANGE` → major (release-please defaults; `release-please-config.json` doesn't override bumping).
- Maintainers sometimes append a ticket reference in brackets to titles; it's optional for external contributors.
- Fill in `.github/pull_request_template.md` (Proposed Changes, Testing Steps, including which devices/platforms you tested on).
- No commitlint or git hooks are configured; CI lint and the example build are the gates.
