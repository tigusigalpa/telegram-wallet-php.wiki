The core functionality of the `telegram-wallet-php` SDK revolves around creating payment orders. This process generates a unique payment link that you can present to your users, allowing them to complete transactions seamlessly within Telegram.

## The Order Lifecycle

Before diving into the code, it's essential to understand the lifecycle of an order in Wallet Pay. An order can be in one of the following states:

| Status | Description |
| :--- | :--- |
| `ACTIVE` | The order has been created and is awaiting payment from the user. |
| `PAID` | The payment has been successfully received and confirmed. |
| `EXPIRED` | The order's timeout period has elapsed without payment. |
| `CANCELLED` | The order was cancelled either by the user or the system. |

## Creating a Payment Order

To create an order, you will use the `createOrder` method of the `WalletPayClient`. This method requires a `CreateOrderRequest` Data Transfer Object (DTO), which encapsulates all the necessary parameters for the transaction.

### Required Parameters

When constructing a `CreateOrderRequest`, the following parameters are mandatory:

*   **`amount`**: A `MoneyAmount` object specifying the currency and value.
*   **`description`**: A brief description of the purchase (5-100 characters).
*   **`externalId`**: Your system's unique identifier for the order. This acts as an idempotency key.
*   **`timeoutSeconds`**: The duration (in seconds) the order remains valid (between 30 seconds and 10 days).
*   **`customerTelegramUserId`**: The Telegram User ID of the customer authorized to pay for this order.

### Optional Parameters

You can also provide optional parameters to customize the payment experience:

*   **`autoConversionCurrency`**: The cryptocurrency you wish to receive (e.g., `TON`, `USDT`, `BTC`, `NOT`). If the user pays in a different currency, it will be automatically converted (subject to a 1% fee).
*   **`returnUrl`**: The URL to redirect the user to after a successful payment.
*   **`failReturnUrl`**: The URL to redirect the user to if the payment fails.
*   **`customData`**: Any metadata you want to associate with the order. This data will be returned in webhooks.

### Example: Standalone PHP

Here is a complete example of creating an order using the standalone client:

```php
<?php

use Tigusigalpa\TelegramWallet\WalletPayClient;
use Tigusigalpa\TelegramWallet\DTO\CreateOrderRequest;
use Tigusigalpa\TelegramWallet\DTO\MoneyAmount;

// Initialize the client
$client = new WalletPayClient(apiKey: 'YOUR_STORE_API_KEY');

// Construct the order request
$request = new CreateOrderRequest(
    amount: new MoneyAmount('USD', '9.99'),
    description: 'Premium subscription for 1 month',
    externalId: 'ORDER-' . uniqid(),
    timeoutSeconds: 3600, // 1 hour
    customerTelegramUserId: 123456789,
    autoConversionCurrency: 'USDT',
    returnUrl: 'https://t.me/YourBot/YourApp',
    customData: json_encode(['user_id' => 42])
);

// Create the order
$order = $client->createOrder($request);

// The resulting object is an OrderPreview DTO
// You can now present the directPayLink to your user
echo "Please pay here: " . $order->directPayLink;
```

### Example: Laravel Integration

If you are using Laravel, the process is even more streamlined using the provided Facade:

```php
use Tigusigalpa\TelegramWallet\Laravel\Facades\WalletPay;
use Tigusigalpa\TelegramWallet\DTO\CreateOrderRequest;
use Tigusigalpa\TelegramWallet\DTO\MoneyAmount;

public function createSubscription(Request $request)
{
    $user = $request->user();

    $orderRequest = new CreateOrderRequest(
        amount: new MoneyAmount('USD', '9.99'),
        description: 'Premium subscription',
        externalId: 'SUB-' . $user->id . '-' . time(),
        timeoutSeconds: 3600,
        customerTelegramUserId: $user->telegram_id,
        autoConversionCurrency: 'USDT',
        returnUrl: 'https://t.me/YourBot/YourApp',
        customData: json_encode(['user_id' => $user->id])
    );

    $order = WalletPay::createOrder($orderRequest);

    return response()->json([
        'pay_url' => $order->directPayLink
    ]);
}
```

## Understanding the Response

The `createOrder` method returns an `OrderPreview` DTO. This object contains crucial information about the newly created order, most notably the `directPayLink`.

### The `directPayLink`

The `directPayLink` is the URL you must present to your user. When they click this link, they will be directed to the Wallet Pay interface within Telegram to complete the transaction.

**Important Considerations:**

*   **Idempotency**: The `externalId` serves as an idempotency key. If you attempt to create an order with an `externalId` that already exists, the API will return the existing order instead of creating a new one.
*   **User Restriction**: Only the Telegram user specified by `customerTelegramUserId` can open the payment page. This prevents users from sharing payment links.
*   **Auto-Conversion Fees**: If you utilize `autoConversionCurrency`, be aware that a 1% fee applies, and there are minimum order amounts required for conversion (e.g., $1.30 generally, or $3 for BTC).

## Next Steps

After creating an order and presenting the payment link to the user, your application needs a way to know when the payment is complete. Proceed to the [Handling Webhooks](Handling-Webhooks) section to learn how to securely receive payment notifications.
