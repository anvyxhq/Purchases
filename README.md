# Purchases

A StoreKit 2 wrapper for in-app purchases and subscriptions — load products, purchase, restore, and observe entitlements from SwiftUI. No third-party SDK.

[![Swift](https://img.shields.io/badge/Swift-6.2+-orange.svg)](https://swift.org)
[![Platform](https://img.shields.io/badge/iOS-17%2B-blue.svg)](https://developer.apple.com/ios/)
[![SPM](https://img.shields.io/badge/SPM-compatible-brightgreen.svg)](https://swift.org/package-manager/)

## Features

- **`PaywallModel`** — a ready-made `@Observable` paywall view model depending on
  the `PurchaseServicing` port (stub it in tests).
- **`PurchaseManager`** — an `@Observable` you bind to a paywall.
- Product loading, purchase, and `AppStore.sync()` restore.
- Live **entitlements** via `Transaction.currentEntitlements` and a background `Transaction.updates` listener.
- Verified transactions only (`VerificationResult` checked).

## Installation

```swift
.package(url: "https://github.com/anvyxhq/Purchases.git", branch: "main")
```

> The latest tagged release uses the old module names, not the `Anvyx*` names. Use the `main` branch until the next tagged release.

## Usage

```swift
import AnvyxPurchaseKit

@State private var purchases = PurchaseManager(productIDs: ["com.app.pro.yearly"])

// On appear
.task { await purchases.load() }

// Buy
try await purchases.purchase(product)

// Gate features
if purchases.hasActiveEntitlement { unlockPro() }

// Restore
try await purchases.restore()
```

## Requirements

- iOS 17+ · Swift 6.2+ (Xcode 26+) (uses the Observation framework)

## License

MIT
