# Monetization

## Documents

| Doc | Topic |
|-----|--------|
| [PRO_GATES.md](PRO_GATES.md) | What free vs Pro unlocks |
| [BILLING.md](BILLING.md) | Play Billing 8.x integration |
| [ADS.md](ADS.md) | AdMob + rewarded unlock (free) |

## Access rule

```text
isPro = BuildConfig.IS_PRO  OR  ProBillingManager.isProAccess
```

Pro flavor app → always Pro. Free flavor → purchase monthly / lifetime products.
