# TapGooglePayKit-Flutter

A standalone Flutter kit for handling Google Pay™ (Only for Android)

## Getting Started

# Table of Contents
---

1. [Requirements](#requirements)
2. [Installation](#installation)
    1. [Installation with pubspec.yaml](#installation_with_pubspec)
    2. [Upgrading from 1.0.8 or older](#upgrading)
3. [Additional Android Configuration](#additional_config_googlepay)
4. [Usage](#usage)
    1. [Configure Your App](#configure_your_app)
    2. [SDK Enums](#sdk_enums)
    3. [SDK Modes](#sdk_modes)
    4. [Allowed Methods](#allowed_methods)
    5. [Allowed Card Networks](#allowed_card_networks)
    6. [Google Pay Button Type](#google_pay_button_type)
    7. [Google Pay Button](#google_pay_button_widget)
    8. [SDK Methods](#sdk_methods)
    9. [SDK Results](#sdk_results)

<a name="requirements"></a>

# Requirements
---
To use the SDK the following requirements must be met:

1. **Android Studio, IntelliJ IDEA or Visual Studio Code**
2. **Dart 2.19.0** or newer
3. **Flutter 3.7.0** or newer (the first release that ships Dart 2.19)
4. **Android minSdk 21** or higher. The kit supports Android only.

<a name="installation"></a>

# Installation

---

<a name="installation_with_pubspec"></a>

### Include TapGooglePayKit plugin as a dependency in your pubspec.yaml

```yaml
 dependencies:
     tap_google_pay_kit_flutter: ^1.0.10
```

<a name="upgrading"></a>

### Upgrading from 1.0.8 or older

In 1.0.9, `configureSDK` takes your Tap **public** key. The `secretKey` parameter was renamed to `publicKey`:

```dart
// 1.0.8 and older
secretKey: "sk_test_XXXXXXXXXXXXXXXXXXXXXXX",

// 1.0.9 and newer
publicKey: "pk_test_XXXXXXXXXXXXXXXXXXXXXXX",
```

Every other `configureSDK` parameter is unchanged.

<a name="additional_config_googlepay"></a>
# Additional Android Configuration

The plugin already brings in everything Google Pay needs on Android: the
`com.google.android.gms:play-services-wallet` dependency and the Google Pay
`<meta-data>` entry in its manifest, which Gradle merges into your app's manifest.
You don't need to add them yourself.

1. Ensure your `minSdk` is 21 or higher, in `android/app/build.gradle`:

```groovy
minSdk 21
```

2. If you prefer to declare the Google Pay API entry in your own `AndroidManifest.xml` too,
   put it inside the `<application>` tag. The name must be exactly
   `com.google.android.gms.wallet.api.enabled`:

```xml
<meta-data
    android:name="com.google.android.gms.wallet.api.enabled"
    android:value="true"
    />
```


---

<a name="usage"></a>

# Usage

<a name="configure_your_app"></a>

## Configure your app

`TapGooglePayKit` should be set up. To set it up, add the following lines of code somewhere in your project and make sure they will be called before any usage of `TapGooglePayKit`.

```dart
/**
 * Configure SDK.
 */
 TapGooglePayKitFlutter.configureSDK(
      publicKey: "pk_test_XXXXXXXXXXXXXXXXXXXXXXX",
      bundleId: "com.xxx.xxxxxxx",
      countryCode: "US",
      transactionCurrency: "USD",
      sdkMode: SDKMode.Sandbox,
      allowedMethods: AllowedMethods.ALL,
      allowedCardNetworks: [AllowedCardNetworks.VISA.name],
      gatewayID: "xxxxx",
      gatewayMerchantID: "122xxxxx",
      amount: "23",
    );
```

All parameters are required:

| Parameter | Type | Description |
|---|---|---|
| `publicKey` | `String` | Your Tap public key (`pk_test_...` or `pk_live_...`) |
| `bundleId` | `String` | Your app's package name |
| `countryCode` | `String` | Country code, for example `"US"` |
| `transactionCurrency` | `String` | Currency code, for example `"USD"` |
| `sdkMode` | `SDKMode` | `SDKMode.Sandbox` or `SDKMode.Production` |
| `allowedMethods` | `AllowedMethods` | Card authentication methods to accept |
| `allowedCardNetworks` | `List<String>` | Card networks to accept, from `AllowedCardNetworks` |
| `gatewayID` | `String` | Your Google Pay gateway ID |
| `gatewayMerchantID` | `String` | Your Google Pay gateway merchant ID |
| `amount` | `String` | Transaction amount, for example `"23"` or `"23.50"` |

`configureSDK` does not choose between a Google Pay token and a Tap token: you choose that by
calling [`getGooglePayToken` or `getTapToken`](#sdk_methods).

---

<a name="sdk_enums"></a>
## SDK Enums


<a name="sdk_modes"></a>
**SDK Modes**

```dart
sdkMode: SDKMode.Sandbox
```

You can set the sdk mode into one of the following modes:
- **Sandbox**
    - `SDKMode.Sandbox`<br/>
  > Testing mode
- **Production**
    - `SDKMode.Production`<br/>
  > Production mode

<a name="allowed_methods"></a>

**AllowedMethods**

```dart
allowedMethods: AllowedMethods.ALL
```

You can set the allowed methods into one of the following modes:
- **PAN_ONLY**
    - `AllowedMethods.PAN_ONLY`<br/>
  > Cards saved to the customer's Google account
- **CRYPTOGRAM**
    - `AllowedMethods.CRYPTOGRAM`<br/>
  > Device tokens on Android devices, authenticated with a 3-D Secure cryptogram
- **ALL**
    - `AllowedMethods.ALL`<br/>
  > Both of the above

<a name="allowed_card_networks"></a>

**AllowedCardNetworks**

```dart
allowedCardNetworks: [AllowedCardNetworks.VISA.name]
```

You can set the allowed card networks mode into one of the following modes:
- **AMEX**
    - `AllowedCardNetworks.AMEX.name`<br/>
- **MASTERCARD**
    - `AllowedCardNetworks.MASTERCARD.name`<br/>
- **VISA**
    - `AllowedCardNetworks.VISA.name`<br/>


<a name="google_pay_button_type"></a>

**GooglePayButtonType**

```dart
googlePayButtonType: GooglePayButtonType.NORMAL_GOOGLE_PAY
```

You can set the google pay button type into one of the following types:
- **BUY_WITH_GOOGLE_PAY**
    - `GooglePayButtonType.BUY_WITH_GOOGLE_PAY`<br/>
- **DONATE_WITH_GOOGLE_PAY**
    - `GooglePayButtonType.DONATE_WITH_GOOGLE_PAY`<br/>
- **NORMAL_GOOGLE_PAY**
    - `GooglePayButtonType.NORMAL_GOOGLE_PAY`<br/>
- **PAY_WITH_GOOGLE_PAY**
    - `GooglePayButtonType.PAY_WITH_GOOGLE_PAY`<br/>
- **SUBSCRIBE_WITH_GOOGLE_PAY**
    - `GooglePayButtonType.SUBSCRIBE_WITH_GOOGLE_PAY`<br/>
- **CHECKOUT_WITH_GOOGLE_PAY**
    - `GooglePayButtonType.CHECKOUT_WITH_GOOGLE_PAY`<br/>
- **ORDER_WITH_GOOGLE_PAY**
    - `GooglePayButtonType.ORDER_WITH_GOOGLE_PAY`<br/>
- **BOOK_WITH_GOOGLE_PAY**
    - `GooglePayButtonType.BOOK_WITH_GOOGLE_PAY`<br/>


---


<a name="google_pay_button_widget"></a>
## GooglePayButton

**Google Pay Button Widget**

```dart
TapGooglePayKitFlutter.googlePayButton(
    googlePayButtonType: GooglePayButtonType.NORMAL_GOOGLE_PAY,
    onTap: () {
      // Call available SDK Methods
    },
),
```

**Corner Radius**

You can customise the button's corner radius (in dp) via the `cornerRadius` parameter. Defaults to `0` if not provided.

```dart
TapGooglePayKitFlutter.googlePayButton(
    googlePayButtonType: GooglePayButtonType.NORMAL_GOOGLE_PAY,
    cornerRadius: 20.0,
    onTap: () {
      // Call available SDK Methods
    },
),
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `googlePayButtonType` | `GooglePayButtonType` | required | Visual style of the button |
| `cornerRadius` | `double` | `0` | Button corner radius in dp |
| `onTap` | `Function()?` | required | Callback when the button is tapped |

On iOS the widget renders an empty `SizedBox`.

---


<a name="sdk_methods"></a>
## SDK Methods

Call `configureSDK` first, then one of these. Which one you call decides what you get back.

**Get Google Pay Token**

```dart
   var tapGooglePaySDKResult = await TapGooglePayKitFlutter.getGooglePayToken;
```

**Get Tap Token**

```dart
   var tapTokenSDKResult = await TapGooglePayKitFlutter.getTapToken;
```

---

<a name="sdk_results"></a>
## SDK Results

Both methods return a `Map`.

**Google Pay token**: `getGooglePayToken` returns:

| Key | Description |
|---|---|
| `googlePayToken` | The Google Pay payment token, as a string |

**Tap token**: `getTapToken` returns:

| Key | Description |
|---|---|
| `id` | Tap token ID |
| `object` | Object type |
| `card` | Tap card ID |
| `funding` | Card funding type |
| `fingerprint` | Card fingerprint |
| `brand` | Card brand |
| `expirationMonth` | Card expiry month |
| `expirationYear` | Card expiry year |
| `firstSix` | First six digits of the card number |
| `lastFour` | Last four digits of the card number |
| `type` | Token type |
| `created` | Creation time |
| `clientIp` | Client IP address |
| `isLiveMode` | `true` for a live token |
| `isUsed` | Whether the token has been used |
| `currency` | Currency |
| `name` | Cardholder name |

The card keys (`card` to `lastFour`) are present only when the token has a card.

**Failures**

- When Google Pay or Tap reports a failure, the method returns `{"Failed": "<message>"}`.
- When a `configureSDK` value is empty or missing, the method returns without opening Google Pay:

```dart
{
  "sdk_result": "SDK_ERROR",
  "sdk_error_code": "501",
  "sdk_error_message": "Invalid gateway merchant id",
  "sdk_error_description": "Gateway merchant id can not empty or null",
}
```

- When the native SDK throws, for example on an `amount` that is not a number, the method throws a
  `PlatformException` with code `"500"`. Wrap the call in `try`/`catch`.
