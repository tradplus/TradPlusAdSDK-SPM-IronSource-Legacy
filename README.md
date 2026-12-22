# TradPlus IronSource Adapter for Swift Package Manager

This compatibility package uses the legacy IronSource repository URL required by the AppLovin MAX IronSource adapter. Version `15.20.1` uses the TradPlus IronSource adapter binary from `15.20.0` and depends on TradPlusAdSDK `15.20.1` and UnityMediationSDK `9.8.0`.

## Installation in Xcode

1. Remove the standard `TradPlusAdSDK-SPM-IronSource` package if it is already installed.
2. Choose **File → Add Package Dependencies** and enter `https://github.com/tradplus/TradPlusAdSDK-SPM-IronSource-Legacy.git`.
3. Select **Exact Version** and enter `15.20.1`.
4. Add the `TradPlusIronSourceAdapter` product to the app target. Include `-ObjC` in **Other Linker Flags**.

For projects using MAX, the matching MAX IronSource Swift package version is `908000000.0.0` (adapter `9.8.0.0.0`). Use one IronSource repository URL across the dependency graph.

## Package.swift

Add the package dependency and reference the product in your target.

```swift
.package(url: "https://github.com/tradplus/TradPlusAdSDK-SPM-IronSource-Legacy.git", exact: "15.20.1")
```

```swift
.product(name: "TradPlusIronSourceAdapter", package: "TradPlusAdSDK-SPM-IronSource-Legacy")
```
