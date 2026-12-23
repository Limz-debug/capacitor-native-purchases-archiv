# Modifications

Based on Cap-go/capacitor-native-purchases 8.9.6 (commit 085c482dc0b8be0c407e56b909b801164a9ba5ed), MPL-2.0.

- `android/src/main/java/ee/forgr/nativepurchases/NativePurchasesPlugin.java`: Android subscription replacement.
  New optional `purchaseProduct()` options `oldPurchaseToken`, `oldProductId` and `replacementMode`.
  - If `oldPurchaseToken` or `oldProductId` is set, all three values are required (`replacementMode` must be a known mode)
    and the purchase must be a subscription; otherwise the call is rejected before the billing flow opens.
  - A `replacementMode` given alone is ignored and the call proceeds as a normal purchase.
- `src/definitions.ts`: typings and docs for the three options above.
- `README.md`: added a note at the top that this is a modified version; the generated `purchaseProduct()` signature
  now lists the three options above.
- `MODIFICATIONS.md`: added (this file).

No other files are changed from upstream 8.9.6. The license (`LICENSE`, MPL-2.0) is unchanged.
