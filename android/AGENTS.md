## Context

Android React Native library module wrapping `android.webkit.CookieManager`. Registers native module name `RNCookieManagerAndroid` via `CookieManagerPackage`.

## Tech

- Language: Java
- Build: `android/build.gradle` (`com.android.library`, minSdk 21 default)
- RN dependency: `com.facebook.react:react-native:+` from consumer `node_modules`
- Package id: `com.reactnativecommunity.cookies` (`AndroidManifest.xml`)

## Architecture

JS calls → `CookieManagerModule` `@ReactMethod`s → `CookieManager.getInstance()` for get/set/clear/flush. Pre-Lollipop paths use `CookieSyncManager`; Lollipop+ uses async callbacks + `flush()`. Domain must match URL host or set rejects.

## Patterns

- DO: keep cookie field parsing/formatting in `CookieManagerModule` (`makeHTTPCookieObject`, `toRFC6265string`, date helpers)
- DO: reject unsupported APIs explicitly (`getAll`, `clearByName`) rather than no-oping
- DON'T: assume `useWebKit` changes Android behavior — parameter is unused in `CookieManagerModule.java`
- DON'T: treat `getFromResponse` as an HTTP fetch — it currently `promise.resolve(url)` only

## Key Files

- `src/main/java/com/reactnativecommunity/cookies/CookieManagerModule.java` — native API implementation
- `src/main/java/com/reactnativecommunity/cookies/CookieManagerPackage.java` — `ReactPackage` registration
- `build.gradle` — SDK versions / RN maven repos
- `src/main/AndroidManifest.xml` — library package namespace
