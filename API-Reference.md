This section provides a comprehensive overview of the methods, Data Transfer Objects (DTOs), and Enums available in the `telegram-wallet-php` SDK.

## WalletPayClient Methods

The `WalletPayClient` (and its corresponding Laravel Facade) exposes the following methods for interacting with the Telegram Wallet Pay API.

| Method | Description | Return Type |
| :--- | :--- | :--- |
| `createOrder(CreateOrderRequest $request)` | Creates a new payment order. | `OrderPreview` |
| `getOrderPreview(string $orderId)` | Retrieves the current status and details of a specific order. | `OrderPreview` |
| `getOrderList(int $offset, int $count)` | Returns a paginated list of your store's orders. | `array` of `OrderPreview` |
| `getOrderAmount()` | Gets the total number of orders created by your store. | `int` |

## Data Transfer Objects (DTOs)

The SDK uses DTOs to ensure type safety and provide a structured way to handle data sent to and received from the API.

### `CreateOrderRequest`

Used when calling `createOrder()`.

| Property | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `amount` | `MoneyAmount` | Yes | The amount to charge. |
| `description` | `string` | Yes | A description of the purchase (5-100 characters). |
| `externalId` | `string` | Yes | Your unique identifier for the order (idempotency key). |
| `timeoutSeconds` | `int` | Yes | How long the order remains valid (30s to 10 days). |
| `customerTelegramUserId` | `int` | Yes | The Telegram User ID authorized to pay. |
| `autoConversionCurrency` | `string` | No | Convert payment to `TON`, `USDT`, `BTC`, or `NOT` (+1% fee). |
| `returnUrl` | `string` | No | URL to redirect the user after a successful payment. |
| `failReturnUrl` | `string` | No | URL to redirect the user if the payment fails. |
| `customData` | `string` | No | Metadata associated with the order, returned in webhooks. |

### `MoneyAmount`

Represents a monetary value.

| Property | Type | Description |
| :--- | :--- | :--- |
| `currencyCode` | `string` | The currency code (e.g., `USD`, `EUR`, `TON`). |
| `amount` | `string` | The amount as a string to preserve precision (e.g., `9.99`). |

### `OrderPreview`

Returned by `createOrder()` and `getOrderPreview()`.

| Property | Type | Description |
| :--- | :--- | :--- |
| `id` | `int` | The Wallet Pay internal order ID. |
| `status` | `OrderStatus` | The current status of the order (`ACTIVE`, `PAID`, `EXPIRED`, `CANCELLED`). |
| `number` | `string` | A human-readable order number. |
| `amount` | `MoneyAmount` | The requested payment amount. |
| `createdDateTime` | `DateTimeImmutable` | When the order was created. |
| `expirationDateTime` | `DateTimeImmutable` | When the order will expire. |
| `directPayLink` | `string` | The URL to present to the user for payment. |
| `autoConversionCurrency` | `?string` | The requested auto-conversion currency, if any. |
| `completedDateTime` | `?DateTimeImmutable` | When the order was completed (if applicable). |
| `payLink` | `?string` | (Deprecated) Use `directPayLink` instead. |

### `WebhookEvent`

Represents a single event received via a webhook.

| Property | Type | Description |
| :--- | :--- | :--- |
| `eventDateTime` | `DateTimeImmutable` | When the event occurred. |
| `eventId` | `int` | A unique identifier for the event (use for idempotency). |
| `type` | `WebhookEventType` | The type of event (`ORDER_PAID`, `ORDER_FAILED`). |
| `payload` | `WebhookPayload` | The detailed payload of the event. |

### `WebhookPayload`

Contains the details of an order within a webhook event.

| Property | Type | Description |
| :--- | :--- | :--- |
| `id` | `int` | The Wallet Pay internal order ID. |
| `number` | `string` | A human-readable order number. |
| `externalId` | `string` | Your unique identifier for the order. |
| `status` | `?OrderStatus` | The status of the order (absent for paid orders). |
| `customData` | `?string` | The metadata you provided when creating the order. |
| `orderAmount` | `MoneyAmount` | The requested payment amount. |
| `selectedPaymentOption` | `?PaymentOption` | The payment option chosen by the user (absent for failed orders). |
| `orderCompletedDateTime` | `DateTimeImmutable` | When the order was completed. |

### `PaymentOption`

Details about the specific payment method used.

| Property | Type | Description |
| :--- | :--- | :--- |
| `amount` | `MoneyAmount` | The actual amount paid in the selected cryptocurrency. |
| `amountFee` | `MoneyAmount` | The fee charged for the transaction. |
| `amountNet` | `MoneyAmount` | The net amount credited to your account. |
| `exchangeRate` | `string` | The exchange rate applied, if applicable. |

## Enums

The SDK uses Enums to represent fixed sets of values, ensuring type safety.

### `OrderStatus`

Represents the possible states of an order.

*   `ACTIVE`: Waiting for payment.
*   `PAID`: Payment received successfully.
*   `EXPIRED`: The order's timeout period elapsed.
*   `CANCELLED`: The order was cancelled by the user or system.

### `WebhookEventType`

Represents the types of events that trigger a webhook.

*   `ORDER_PAID`: The payment was successful.
*   `ORDER_FAILED`: The payment failed (e.g., expired, cancelled).

### `Currency`

While not strictly enforced as an Enum in all DTOs (to allow for future additions by Wallet Pay), the documentation notes the following common currencies:

*   **For Pricing**: `USD`, `EUR`
*   **For Receiving (Auto-Conversion)**: `TON`, `USDT`, `BTC`, `NOT`
