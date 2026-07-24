# Google Play Billing

## Dependency

- Artifact: `com.android.billingclient:billing` **8.3.x** (Java artifact; `billing-ktx` needs Kotlin 2.2+)
- Library minSdk: **23** (app uses **26** — OK)
- Catalog: `gradle/libs.versions.toml` → `billing`

## Manager

`ua.tiar.m3ueditor.billing.ProBillingManager`

- `enablePendingPurchases(PendingPurchasesParams.enableOneTimeProducts())`
- `enableAutoServiceReconnection()`
- `queryProductDetailsAsync` → `QueryProductDetailsResult.productDetailsList`
- Purchases require `offerToken` for SUBS and INAPP
- Ignore `Purchase.isSuspended` for entitlement

## Products

`ProProducts` — monthly subscription + lifetime in-app (ids/base plans/tags as configured in Play Console).

## UI

Settings → Support → plan cards (`ProUpgradeSection`) launch `launchPurchase`.

## Migration notes

Removed no-arg `enablePendingPurchases()`. Callback shape for product details changed in PBL 8. See Google’s migrate-to-v8 guide if touching this code again.
