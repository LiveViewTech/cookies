## Purpose

Cookie Manager for React Native — JS API over native cookie stores so apps can get, set, clear, and flush HTTP cookies on iOS and Android (optional WKHTTPCookieStore via `useWebKit`).

## Project Snapshot

- Type: single npm package (`@react-native-cookies/cookies`), not a monorepo
- Stack: JavaScript bridge + Java (Android) + Objective-C (iOS); types in `index.d.ts`
- Peer: `react-native` >= 0.60.2
- Platforms: iOS and Android only (see `README.md`)

## Commands

```bash
yarn install
yarn lint                 # eslint index.js
yarn semantic-release     # CI release on master; see .releaserc
npx pod-install           # consumer iOS link after yarn add
```

No unit/integration test script in `package.json`. CI (`.circleci/config.yml`) runs `yarn lint`, then on `master` `yarn semantic-release || true`.

## Conventions

- Release branch is `master`; version bumps via semantic-release (`package.json`, `.releaserc`)
- Prefer conventional commit types so semantic-release can cut releases
- Public surface is `index.js` / `index.d.ts`; native modules must stay name-aligned (`RNCookieManagerIOS` / `RNCookieManagerAndroid`)
- **Do not** assume API parity across platforms — Android rejects `getAll` / `clearByName`; `flush` is Android-only in the JS wrapper

## Directory Map

- `index.js`, `index.d.ts` — JS facade + TypeScript types
- `android/` — Java library module (`CookieManagerModule` / `RNCookieManagerAndroid`)
- `ios/` — Objective-C module (`RNCookieManagerIOS`); sources via root podspec
- `react-native-cookies.podspec` — CocoaPods pod for iOS sources
- `.circleci/config.yml` — lint + npm publish workflow
- `.releaserc` — semantic-release plugin chain

## Gotchas

- **iOS store split:** `useWebKit=false` → `NSHTTPCookieStorage`; `true` → `WKHTTPCookieStore` (iOS 11+). Wrong flag looks like “cookie missing.”
- **Android:** `getAll` / `clearByName` promise-reject; `useWebKit` is accepted and unused.
- **Domain on set:** cookie `domain` must match the URL host or native set rejects/throws.
- **`getFromResponse`:** Android stubs with `promise.resolve(url)`; iOS fetches via `NSURLConnection` and stores `Set-Cookie`.
- **Release CI:** `yarn semantic-release || true` can hide publish failures on master.
- Invariant strings in `index.js` still say `@react-native-community/cookies` (package is `@react-native-cookies/cookies`).
