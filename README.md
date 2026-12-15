# IdsvrHaapiSdk

[![Quality](https://img.shields.io/badge/quality-production-green)](https://curity.io/resources/code-examples/status/)
[![Availability](https://img.shields.io/badge/availability-binary-blue)](https://curity.io/resources/code-examples/status/)

This distribution provides the iOS Hypermedia Authentication API (HAAPI) SDK for the Curity Identity Server. This SDK allows iOS developers to integrate this API into their applications for smarter, simpler login using native UI widgets. It allows for any login method supported by the Curity Identity Server, and strictly follows the principle of REST. The SDK is meant to make the security aspects of consuming this API easier.

For information about the license of this software, refer to [legal.md](legal.md).

## Installation

Swift Package Manager is the recommended installation method. CocoaPods installs from the release tags of this repository.

### Swift Package Manager

Add the package to the dependencies in `Package.swift`, and the product to the target's dependencies:

``` swift
dependencies: [
    .package(url: "https://github.com/curityio/ios-idsvr-haapi-sdk-dist", from: "5.8.0")
]
// ... and in the target's dependencies:
.product(name: "IdsvrHaapiSdk", package: "ios-idsvr-haapi-sdk-dist")
```

In an Xcode project, add the package with **File > Add Package Dependencies**, using the rule **Up to Next Major Version** from 5.8.0.

### CocoaPods

Add the pod to the `Podfile`, installed from a release tag of this repository:

``` ruby
platform :ios, '15.0'
use_frameworks!

target '<Your Target Name>' do
    pod 'IdsvrHaapiSdk', :git => 'https://github.com/curityio/ios-idsvr-haapi-sdk-dist.git', :tag => '<version>'
end
```

Replace `<version>` with a release tag from the [tags page](https://github.com/curityio/ios-idsvr-haapi-sdk-dist/tags), then run `pod install`. More documentation on using CocoaPods is found [here](https://cocoapods.org).

The CocoaPods trunk stops at 5.8.0, so a pod declared without `:git` never installs a newer release. A tag pins one exact version, and `pod outdated` does not report new releases: update the tag by hand.
