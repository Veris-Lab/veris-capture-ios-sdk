# Veris Capture for iOS

Live face capture with a quality gate and on-device liveness checks. Every result is signed.
Face images and video never leave the device.

This repository holds the **binary** iOS SDK (`VerisCaptureSDK.xcframework`, attached to each
GitHub release) and the files Swift Package Manager and CocoaPods need. A Veris subscription and
licence key are required: [verisinfra.com](https://verisinfra.com).

Flutter and React Native apps do **not** need this repository: the iOS SDK is included in
`veris_capture` (pub.dev) and `@verisinfra/react-native-capture` (npm).

## Requirements

- iOS 15.0 or later
- Xcode 15 or later

## Install

**Swift Package Manager:** File > Add Package Dependencies, enter
`https://github.com/Veris-Lab/veris-capture-ios-sdk`, and choose version 1.4.0 or later.

**CocoaPods:**

```ruby
platform :ios, '15.0'
pod 'VerisCapture', :podspec => 'https://raw.githubusercontent.com/Veris-Lab/veris-capture-ios-sdk/1.4.0/VerisCapture.podspec'
```

## Setup

Add a camera usage description to `Info.plist`, or iOS closes the app when the camera opens:

```xml
<key>NSCameraUsageDescription</key>
<string>Used to confirm it is really you</string>
```

## Quick start

```swift
import VerisCaptureSDK

VerisCapture.initialise(
    config: VerisConfig(licenseKey: "veris_sandbox_xxxx", initNonce: nonceFromBackend)
) { [weak self] result in
    switch result {
    case .ready, .gracePeriod:   break
    case .subscriptionExpired:   self?.showRenewalPrompt()
    case .validationUnavailable: break      // offline on the very first launch: retry when online
    case .initError(let message): print(message)
    @unknown default:            break
    }
}

// Fetch a fresh nonce from your backend for every session.
VerisCapture.startVerification(
    from: self,
    session: VerisSessionConfig(nonce: nonceFromBackend)
) { [weak self] result in
    switch result {
    case .success(let capture):              self?.verifyWithBackend(capture.signedResult)
    case .failure(_, let reason, let retry): self?.showError(reason, canRetry: retry)
    case .cancelled:                         break
    case .subscriptionInactive:              self?.showRenewalPrompt()
    case .error(_, let message):             self?.showError(message, canRetry: true)
    @unknown default:                        self?.showError("Please try again", canRetry: true)
    }
}
```

Always verify `signedResult` on your backend. Full documentation:
[docs.verisinfra.com/capture](https://docs.verisinfra.com/capture).

## Licence

Commercial. See [LICENSE](LICENSE) and the [Veris SDK License](https://verisinfra.com/sdk-license).
