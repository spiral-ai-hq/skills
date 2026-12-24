---
name: in-app-purchases
description: Adds in-app purchases and auto-renewable subscriptions to iOS and Android apps with StoreKit 2, Google Play Billing Library or RevenueCat, and verifies purchases on a server with the App Store Server API, App Store Server Notifications, the Google Play Developer API and Real-time developer notifications. Use when the user asks to sell consumables, non-consumables or subscriptions in an app, set up a paywall, restore purchases, handle renewals, refunds, grace periods or billing retry, acknowledge Play purchases, test with sandbox or StoreKit configuration files, or validate receipts and transactions on a backend.
---

# In-app purchases and subscriptions

Sell digital goods in iOS and Android apps, grant access only from verified transactions, and keep subscription state correct on the server.

## When to use

- New purchase flows, paywalls, restore purchases, and subscription status handling.
- Server side verification and store notifications.
- Choosing between native APIs and RevenueCat.

## When not to use

- Physical goods or services used outside the app; those use normal payment processors under store rules.
- Pricing, tax and consumer law decisions. Point the user to the store pricing pages and a qualified tax or legal advisor; this skill does not give that advice.

## Before you start

- Ask for platforms, product types (consumable, non-consumable, auto-renewable subscription), whether a backend exists, and whether the team prefers RevenueCat or native code.
- Confirm products are created in App Store Connect and Play Console, agreements and banking are complete, and product IDs match across code and stores.
- Read the current docs: Apple "StoreKit" and "App Store Server API", Google "Play Billing Library integration" and "Google Play Developer API". Store review guidelines on digital goods also change; check them.

## Workflow

### iOS with StoreKit 2

1. Load products: `let products = try await Product.products(for: ["com.example.pro.monthly"])`.
2. Purchase and verify:

```swift
let result = try await product.purchase()
switch result {
case .success(let verification):
    guard case .verified(let transaction) = verification else { return }  // reject unverified
    await grantAccess(for: transaction)
    await transaction.finish()
case .userCancelled, .pending: break
@unknown default: break
}
```

3. Start a listener at app launch for `Transaction.updates` (renewals, Ask to Buy approvals, purchases from other devices) and finish each verified transaction.
4. Derive access from `Transaction.currentEntitlements` on launch, not from local flags. Provide a Restore button that calls `AppStore.sync()`.
5. Test with a StoreKit Configuration file in Xcode, then with Sandbox testers on a device.

### Android with Play Billing Library

1. Create a `BillingClient` with a `PurchasesUpdatedListener` and pending purchases enabled, and connect with `startConnection`. Reconnect on disconnect.
2. Query with `queryProductDetailsAsync`, launch with `launchBillingFlow` using the product details (and the offer token for subscriptions).
3. In the listener, for each purchase in `PURCHASED` state: verify on the server, grant access, then acknowledge (`acknowledgePurchase`) or consume (`consumeAsync` for consumables). Purchases not acknowledged within three days are refunded automatically.
4. On launch, call `queryPurchasesAsync` to catch purchases made while the app was closed.
5. Test with license testers and an internal testing track. Check the Billing Library version requirement in Play Console; older versions stop being accepted.

### RevenueCat

1. Configure once at launch with the platform public SDK key (`Purchases.configure(withAPIKey:)` on iOS; `Purchases.configure(...)` on Android).
2. Fetch `offerings`, show packages on the paywall, call `purchase(package:)`, and gate features on `customerInfo.entitlements["pro"]?.isActive`.
3. Point the backend at RevenueCat webhooks or its REST API for status. Check the RevenueCat docs for SDK method names in the version installed.

### Server side

1. Apple: verify signed transactions (JWS) and call the App Store Server API with an API key from App Store Connect. Apple's App Store Server Library (Swift, Java, Python, Node) handles signing and verification. Subscribe to App Store Server Notifications V2. The old `verifyReceipt` endpoint is deprecated.
2. Google: call `purchases.subscriptionsv2.get` and `purchases.products.get` in the Google Play Developer API with a service account, and receive Real-time developer notifications through Cloud Pub/Sub.
3. Store one subscription record per user with status, expiry, product, original transaction or purchase token, and the environment (sandbox or production). Update it from notifications, and treat the store as the source of truth.
4. Handle grace period, billing retry, refunds and revocations by removing or keeping access as the state says.

## Checks / Common mistakes

- Granting access before verification, or trusting a client flag.
- Not finishing (iOS) or acknowledging (Android) transactions.
- Mixing sandbox and production records.
- Missing restore flow, which app review checks.
- Displaying hard coded prices; always show the localized price from the store's product object.
- Keep API keys and service account files out of the app binary and the repo.

## Output

- The client code per platform, the server verification flow, the product ID list, and the test steps run with their results.
