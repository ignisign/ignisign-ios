# ignisign-ios

[![CI Status](https://img.shields.io/travis/Nigdelian/ignisign-ios.svg?style=flat)](https://travis-ci.org/Nigdelian/ignisign-ios)
[![Version](https://img.shields.io/cocoapods/v/ignisign-ios.svg?style=flat)](https://cocoapods.org/pods/ignisign-ios)
[![License](https://img.shields.io/cocoapods/l/ignisign-ios.svg?style=flat)](https://cocoapods.org/pods/ignisign-ios)
[![Platform](https://img.shields.io/cocoapods/p/ignisign-ios.svg?style=flat)](https://cocoapods.org/pods/ignisign-ios)

## Example

To run the example project, clone the repo, and run `pod install` from the Example directory first.

## Requirements

## Installation

ignisign-ios is available through [CocoaPods](https://cocoapods.org). To install
it, simply add the following line to your Podfile:

```ruby
pod 'ignisign-ios'
```


Main class: `Pods/Development Pods/Ignisign`

- Contains structs for various initialization parameters.
- debugPrint function for conditional display.
- To use Ignisign from a ViewController (example in SignContractViewController):
  1. Define an instance of Ignisign as a webview
  2. Define an instance of WKWebViewConfiguration, which will allow listening inside the webview.
  3. Define an instance of IgnisignSignatureSessionDimensions
  4. Define an instance of IgnisignJSSignatureSessionsDisplayOptions
  5. Define an instance of IgnisignInitParams
  6. Call setValues
  7. Call initSignatureSession
  8. The ViewController must extend IgnisignJS_SignatureSession_Callbacks to implement the session callbacks.

Retrieving contracts: 
- IgnisignAPI class for fetching.
- The base URL is defined in Config.
- Display is done in the ListContractsViewController view
- A detail if the view is modified, all views added to the "cell" must be on self.contentView and not on self.view, otherwise interactions do not work.
- A pull to refresh allows updating the list with potential new contracts.

## Security Best Practices

This SDK implements several security measures to protect sensitive data:

### App Transport Security (ATS)
- **Example app only**: `Example/ignisign-ios/Info.plist` allows insecure HTTP for `localhost` and does not set `NSAllowsArbitraryLoads`. This SDK does not ship that plist.
- **Sign URL**: use `https`. ATS is configured by the host app's Info.plist, not by this SDK.

### WebView Security
- **Bridge origin validation**: postMessage events are only relayed from `https://*.ignisign.io` origins (and the origin of a custom `ignisignClientSignUrl`, port included); the native handler additionally requires the message to come from the main frame on one of those origins
- **OPEN_URL validation**: `https://*.ignisign.io` URLs (and the configured sign URL origin) load in the WebView; other `http(s)` URLs open in Safari; `javascript:`, `data:`, `file:` and other schemes are dropped
- **Navigation policy**: top-level and new-window navigations stay on the same IgniSign origins; other `http(s)` links open in Safari, other schemes are blocked (`about:` and `blob:` stay allowed); sub-frames are not filtered so embedded viewers and identity-provider flows keep working
- **Crash prevention**: force-unwrapped optionals replaced with safe optional handling

### Secure Logging
- **Debug logging disabled by default**: The `debug` flag is set to `false` in production
- **No sensitive data in logs**: Authentication tokens, secrets, and personal data are never logged
- **⚠️ Development**: Only enable debug logging during development, never in production builds

### Token Handling
- **Signer secret**: The signer secret is returned once and must be stored securely by the integrator.
- **Sign URL**: `getUrlSessionLink` places the session token and the signer secret in the query string.
- **HTTPS required**: use an `https` sign URL; ATS is configured by your app's Info.plist, not by this SDK

### Reporting Security Issues

If you discover a security vulnerability, please email security@ignisign.io instead of using the public issue tracker.

