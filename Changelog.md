This page tracks the changes made to the `telegram-wallet-php` SDK across versions, as well as any relevant changes to the underlying Telegram Wallet Pay API.

## SDK Changelog

### v1.0.0 — Initial Release

The first stable release of the `telegram-wallet-php` SDK, providing full coverage of the Telegram Wallet Pay API v1.2.0.

**Features included:**

*   `WalletPayClient` with methods for `createOrder`, `getOrderPreview`, `getOrderList`, and `getOrderAmount`.
*   Full set of DTOs: `CreateOrderRequest`, `MoneyAmount`, `OrderPreview`, `WebhookEvent`, `WebhookPayload`, `PaymentOption`.
*   Enums for `OrderStatus`, `WebhookEventType`, and `Currency`.
*   `WebhookVerifier` class with `verify`, `verifyAndThrow`, `parseWebhookEvents`, and `verifyAndParse` methods.
*   Typed exception hierarchy based on `WalletPayException`.
*   Laravel Service Provider, Facade, and `VerifyWalletPayWebhook` Middleware.
*   PHPUnit test suite covering both unit and feature scenarios.
*   PSR-12 compliant codebase.

---

## Wallet Pay API Changelog

The following changes were made to the Telegram Wallet Pay API itself. These are reflected in the SDK's design.

| Date | Change |
| :--- | :--- |
| 2024/08/08 | `payLink` in `OrderPreview` is marked as **deprecated**. Its behavior is now identical to `directPayLink`. Use `directPayLink` instead. |
| 2023/08/08 | Added the `directPayLink` field to the `OrderPreview` object. This link format is required for use in Telegram Web Apps. |
| 2023/12/15 | Added the `autoConversionCurrency` field to the `CreateOrderRequest` object, enabling automatic currency conversion. |

---

## Upgrade Guide

### Upgrading from `payLink` to `directPayLink`

If you are migrating from an older integration that used the `payLink` field, you should update your code to use `directPayLink` instead. The `payLink` field is deprecated and may be removed in a future API version.

**Before:**
```php
echo $order->payLink;
```

**After:**
```php
echo $order->directPayLink;
```

The `directPayLink` format is also required when using the Telegram Web App `openTelegramLink()` function, making it the correct choice for all integration types.
