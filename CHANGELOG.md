## Unreleased

- Fix: `AllowedMethods.ALL` was sent to Google Pay as `PAN_ONLY`, and `AllowedMethods.CRYPTOGRAM` as `ALL`. Each value now reaches the native SDK as set
- Fix: `firstSix` and `lastFour` were swapped in the `getTapToken` result
- Fix: native errors reached Dart as `Unsupported value: java.lang.Object` instead of the real message
- Fix: the Google Pay `<meta-data>` name in the plugin manifest (`gsm` → `gms`)
- Fix: the example app used `secretKey`, which does not compile against 1.0.9
- README: correct version, remove the `sdkCallbackMode` argument that `configureSDK` does not take, add an upgrade note and document the results

## 1.0.9

- **Breaking:** `configureSDK` takes `publicKey` (`pk_test_...`) instead of `secretKey` (`sk_test_...`). Rename the argument when upgrading from 1.0.8 or older

## 1.0.8

- Add `cornerRadius` parameter to `googlePayButton()` for customizing button corner radius in dp (defaults to `0`)
- Pass `cornerRadius` directly via `creationParams` to Android `GooglePayButtonViewManager` for accurate native rendering

## 1.0.7

- Replace custom GooglePayButton with PayButton for better compatibility
- Update button layout to match parent dimensions
- Adjust button height and padding for improved UI consistency
- Enhance gesture handling for button interactions

## 1.0.6

- Update TapGooglePayKit dependency to version 1.0.2.13
- Support android 35 

## 1.0.5

- Update TapGooglePayKit dependency to version 1.0.2.1

## 1.0.4

- Fix: Parsing amount

## 1.0.2

- Fix: Correct SDK mode handling in getSdkMode method

## 1.0.1

- Update TapGooglePayKit dependency to version 1.0.1

## 1.0.0

- Update TapGooglePayKit dependency to version 1.0.0

## 0.0.4

- Android Minimum sdk version updated 

## 0.0.3

- Google Pay Button UI Added

## 0.0.2

- Bug Fixes


## 0.0.1

- Initial release of the plugin
