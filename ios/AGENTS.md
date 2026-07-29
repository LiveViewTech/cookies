## Context

iOS `RCTBridgeModule` (`RNCookieManagerIOS`) implementing cookie get/set/clear against `NSHTTPCookieStorage` and optional `WKHTTPCookieStore`.

## Tech

- Language: Objective-C
- Pod: root `react-native-cookies.podspec` (`ios/**/*.{h,m}`, depends on `React-Core`)
- Xcode project: `RNCookieManagerIOS.xcodeproj`
- WebKit: `WKHTTPCookieStore` when `useWebKit` and iOS 11+

## Architecture

JS `useWebKit` flag selects store. Non-WebKit uses `NSHTTPCookieStorage sharedHTTPCookieStorage`. WebKit paths dispatch to main queue and use `WKWebsiteDataStore.defaultDataStore.httpCookieStore`. Domain/URL host mismatch throws before set. `getFromResponse` issues an `NSURLConnection` request and stores `Set-Cookie` headers.

## Patterns

- DO: branch every cookie API on `useWebKit` the same way as `set`/`get`/`clearAll` in `RNCookieManagerIOS.m`
- DO: reject with `NOT_AVAILABLE_ERROR_MESSAGE` when WebKit APIs are used below iOS 11
- DON'T: mix stores — WebView cookie work needs `useWebKit=true` (see `README.md` WebKit section)
- DON'T: skip top-level domain checks in `makeHTTPCookieObject:props:` — mismatched domain throws

## Key Files

- `RNCookieManagerIOS/RNCookieManagerIOS.m` — exported methods + cookie helpers
- `RNCookieManagerIOS/RNCookieManagerIOS.h` — module interface / WebKit import
- `RNCookieManagerIOS.xcodeproj/project.pbxproj` — native project membership
- `../react-native-cookies.podspec` — published pod source glob
