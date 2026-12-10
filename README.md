# PingOne Verify Android SDK

PingOne Verify is an identity verification service that supports the collection and authentication of identity evidence, including government-issued IDs, selfies, email/phone OTPs, and geolocation. This SDK functions as the collection client for the verification flow, capturing user evidence and performing quality checks to ensure documents and images meet the required standards before they are submitted for verification.

---

## Contents

1. [Components](#components)
2. [Prerequisites](#prerequisites)
3. [Installation](#installation)
4. [Error Codes](#error-codes)
5. [Class Reference](#class-reference)

---

## Components

![Architecture](docs/images/Architecture.svg)

| Component | Description |
|-----------|-------------|
| **Native Mobile Application** | The consuming application that integrates the SDK. It initiates verification flows by invoking public client methods and is responsible for integrating and customizing the open-source UI module. |
| **verify-ui** | Open-source UI module that provides the instructional and interactive screens necessary for the various verification capture flows. The source lives in `:app` and is compiled directly into the app target. |
| **verify-core** | The central coordination layer. It orchestrates all necessary flows between the UI and capture components, manages secure data transmission to the backend service, and ensures successful execution of the overall transaction logic. |
| **ID Capture Module** | Integrates with BlinkID to capture images and extract data from government identity documents. |
| **Selfie Capture Module** | Manages the facial image capture process, performs real-time quality checks on live frames, and executes liveness detection to mitigate injection attacks. |
| **verify-transaction-coordinator** | Interface implemented within the core module; utilized by the UI to execute specific actions (e.g., submit data). |
| **verify-transaction-coordinator-delegate** | Interface implemented by the UI; utilized by the core module to notify the UI to perform actions based on instructions received from the backend service. |
| **Backend Service** | PingOne Verify services hosted in the PingOne multi-tenant SaaS platform. Provides data collection and transaction state management, enabling a "backend-driven UI" flow alongside verify-core. |

---

## Integration Flow Diagrams

The diagrams below show the message flow between your UI layer (`verify-ui`), the delegate you implement (`verify-coordinator-delegate`), the coordinator API (`verify-coordinator`), and the SDK core (`verify-core`) for each capture type.

### Government ID Capture

Scans a government-issued document (passport, driver licence, or national ID) and submits it for server-side verification. On quality failures, the SDK requests a retry up to the number of attempts configured in your verify policy.

![Government ID Capture](docs/images/GovernmentId.png)

---

### Selfie Capture

Captures a live selfie for liveness detection and face-match verification. If the selfie step is marked optional in your verify policy, the UI can skip it entirely. On quality failures, the SDK requests a retry.

![Selfie Capture](docs/images/Selfie.png)

---

### Email OTP Verification

Collects the user's email address, sends a one-time passcode to that address, and validates it. The user can request a resend at any time; the SDK refreshes the OTP session and restarts the countdown timers automatically.

![Email OTP Verification](docs/images/Email.png)

---

### Phone OTP Verification

Same flow as email OTP but the one-time passcode is delivered via SMS. The user enters their phone number, receives a code, and submits it.

![Phone OTP Verification](docs/images/Phone.png)

---

### Geolocation Capture

Requests the device's current location. If the user grants permission the coordinates are captured and submitted immediately. If permission is denied the SDK surfaces an error; the UI should display a rationale and a button so the user can grant permission from Settings and retry.

![Geolocation Capture](docs/images/Geolocation.png)

---

## Prerequisites

- Android Studio with Gradle
- Android SDK 26 or later
- Physical device recommended (camera is required; emulator is not supported for capture steps)

---

## Installation

### AAR-based Integration

Use this approach when integrating the SDK as prebuilt AARs (e.g. from the `SDK/` folder shipped alongside this repository).

1. Add the local maven repository to your **root** `build.gradle`:

```groovy
allprojects {
    repositories {
        maven { url 'path/to/SDK/maven' }  // required for IdCaptureProvider POM resolution
        google()
        mavenCentral()
    }
}
```

2. Add to your **app** `build.gradle`:

```groovy
dependencies {
    // Core
    implementation files('path/to/SDK/PingOneVerify-4.2.3.aar')
    implementation files('path/to/SDK/NeoInterfaces-4.2.3.aar')

    // Geolocation capture
    implementation files('path/to/SDK/GeoLocationProvider-4.2.3.aar')

    // Selfie / liveness capture — declared via maven coordinates so transitive deps resolve automatically
    implementation 'com.pingidentity.sdk.pingoneverify:SelfieCaptureProvider:4.2.3'
    implementation files('path/to/SDK/iad-2.4.0.aar')

    // Government ID capture — declared via maven coordinates so transitive deps resolve automatically
    implementation 'com.pingidentity.sdk.pingoneverify:IdCaptureProvider:4.2.3'

    // Camera — required for QR scanning
    implementation 'androidx.camera:camera-camera2:1.4.2'
    implementation 'androidx.camera:camera-core:1.4.2'
    implementation 'androidx.camera:camera-lifecycle:1.4.2'
    implementation 'androidx.camera:camera-view:1.4.2'
}
```

> **Why `IdCaptureProvider` and `SelfieCaptureProvider` use maven coordinates instead of `files(...)`:** Both modules have transitive runtime dependencies that cannot be bundled inside the AAR. Declaring them via maven coordinates allows Gradle to read the accompanying `.pom` files and resolve those transitive dependencies automatically from `google()` / `mavenCentral()`. Declaring them via `files(...)` will bypass POM resolution and result in a runtime crash.

---

### Using the open-source UI (SampleCode)

The `SampleCode/PingOneVerify/` directory ships the full open-source UI layer (`PingOneVerifyHelper`, all capture fragments, dialogs, and utilities) alongside the sample app entry point. You can copy this UI source directly into your own project and modify it freely.

1. Copy the UI source from `SampleCode/PingOneVerify/app/src/main/java/.../ui/` into your project.

2. Use the same AAR-based dependencies listed in the [AAR-based Integration](#aar-based-integration) section above.

> **Language pack:** Override string values in your app's `res/values/strings.xml` using the same keys defined in the UI source.

---

## Quick Start — Built-in UI

`PingOneVerifyHelper` owns the full lifecycle — async init, language pack, app theme, and navigation. Construct it and the verification flow starts automatically when ready.

```java
public class MyActivity extends AppCompatActivity {

    void start(String url) {
        new PingOneVerifyHelper(this, url);
    }

}
```

`PingOneVerifyHelper` handles navigation, fragment routing, app theme, language pack, and all delegate callbacks internally. No additional wiring is needed.

---

### Localization

Override any string by replacing its value in your app's `res/values/strings.xml`.

---

## Error Codes

The SDK reports unrecoverable flow errors to `VerifyTransactionCoordinatorDelegate.didFailWith(...)` as a `DocumentSubmissionError`. Read the machine-readable value with `getErrorCode()` and the diagnostic text with `getMessage()`. Capture-provider failures are delivered through the same error path. The code identifies the failure category; the message may contain runtime or server details and should not be used for programmatic branching.

| Error code / value | Meaning |
|--------------------|---------|
| `cannot_init_tx` | The SDK could not initiate the verification transaction. |
| `tx_failed` | A transaction or document-submission operation failed, timed out, or returned an unusable response. The message may provide more detail. |
| `upload_failed` | The document upload to storage failed. |
| `update_failed` | The SDK could not update the document-submission status. |
| `next_doc_error` | The SDK could not determine the next document step. |
| `missing_doc_type` | A document was submitted without a document type. |
| `invalid_key_for_doc` | The SDK could not map fields for the document type and key version. |
| `user_canceled_tx` | The verification flow was canceled by the user or host app. |
| `doc_capture_error` | A capture failure without a more specific code. Check the message for details. |
| `failed_doc_capture` | Capture settings or a capture result were invalid for the requested step. |
| `missing_license` | A required capture-provider license is unavailable. |
| `invalid_activity` | The capture provider requires an Android `ComponentActivity`. |
| `dependency_missing` | A required optional capture-provider module or dependency is not packaged with the app. |
| `dependency_init_failed` | The SDK could not instantiate a capture provider, or the provider does not satisfy its contract. |
| `sdk_init_error` | BlinkID could not initialize or its scan settings could not be created. |
| `unsupported_type` | The built-in UI received a document type it does not support. |
| `skip_failed` | The SDK could not skip an optional document step. |
| `missing_otp_destination` | The SDK could not determine the destination for an OTP. |
| `missing_otp` | No OTP was provided when submitting the code. |
| `failed_otp` | OTP verification or submission failed. |
| `otp_session_timeout` | The OTP session did not become active before polling timed out. |
| `selfie_read_error` | The SDK could not read the captured selfie or its payload. |
| `selfie_preview_error` | The selfie result was empty or invalid for preview. |
| `selfie_decode_error` | The captured selfie image could not be decoded. |
| `location_permission_denied` | The app has not been granted location permission. |
| `nfc_invalid_settings` | NFC session credentials or capture settings are missing or invalid. |
| `nfc_missing_session` | The NFC provider reported success without a ReadID session identifier. |
| `nfc_result_parse_failed` | The SDK could not parse the NFC provider's result. |
| `builder_error` | The built-in UI wrapped a client initialization error. See the error message for the underlying cause. |

NFC backend failure reasons (distinct from `DocumentSubmissionError.getErrorCode()`):

| Failure reason | Meaning |
|----------------|---------|
| `NFC_ERROR` | Device NFC is unsupported or a general ReadID failure occurred. These distinct SDK conditions map to the same backend value. |
| `UNSUPPORTED_DOCUMENT` | The chip or document type is not supported for NFC capture. |
| `CONNECTION_ERROR` | ReadID timed out or the session expired. |
| `USER_CANCELLED` | The NFC read was canceled by the user. |
| `RESUME_TOKEN_EXPIRED` | Required NFC session data or resume information has expired or is unavailable. |

**Notes for customer support:**

- `DocumentSubmissionError` codes are useful for categorizing SDK callback failures, but the SDK does not define them as a closed, versioned registry. Custom capture providers and ID-capture listeners may supply additional codes; backend-driven retry codes can also vary. Preserve and share the exact code and message received rather than assuming the table covers every runtime value.
- Some codes are intentionally shared by multiple causes (for example, `tx_failed`, `failed_doc_capture`, and `dependency_missing`). Use the accompanying message and the verification/capture context to investigate.
- During initial client construction, `BuilderCallback.onError(...)` exposes a `ClientBuilderError` message rather than a `DocumentSubmissionError` code. The built-in UI reports these as `builder_error`. Common message-only causes include `Invalid URL`, `Must call setContext()`, `Must call setCoordinatorDelegate()`, `Missing Network Connection`, `Must Set QR String`, and QR/network/server response errors. Theme-fetch failures are sent through `didReceiveAppTheme(...)` as an `IdvError` message prefixed with `theme_fetch_failed:`; this prefix is not a `DocumentSubmissionError` code.
- `GEOLOCATION_PERMISSION_DENIED` is also declared as a `DocumentError` value for a `DocumentErrorPayload`; it is not a `DocumentSubmissionError` callback code, and the current SDK flow does not submit that payload. The actual geolocation capture callback code is `location_permission_denied`; no mapping between these two values is established.
- `FAILED` is the status in an unsuccessful NFC result payload, not an error or failure-reason code. `USER_CANCELLED` here is an NFC backend reason; ending the overall verification flow instead reports `user_canceled_tx` through the SDK error callback.
- Backend-provided `RetryFeedback.code` and transaction response error codes are server-defined values, not a fixed list maintained by this SDK.

---

## Migration Guide

You can refer to the [migration guide](MIGRATION.md).

---

## Class Reference

You can refer to the [class reference](Class Reference.md).

---
