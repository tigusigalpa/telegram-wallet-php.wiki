Beyond creating payment orders, the `telegram-wallet-php` SDK provides methods for retrieving and reconciling orders. This section covers how to check the status of individual orders and retrieve lists of orders for reporting and reconciliation purposes.

## Retrieving a Single Order

The `getOrderPreview` method allows you to fetch the current state of a specific order using its Wallet Pay internal order ID.

```php
<?php

use Tigusigalpa\TelegramWallet\WalletPayClient;
use Tigusigalpa\TelegramWallet\Exceptions\OrderNotFoundException;
use Tigusigalpa\TelegramWallet\Exceptions\WalletPayException;

$client = new WalletPayClient(apiKey: getenv('WALLETPAY_API_KEY'));

try {
    // The $orderId is the 'id' field from the OrderPreview DTO
    $order = $client->getOrderPreview('2703383946854401');
    
    echo "Order Status: " . $order->status->value . PHP_EOL;
    echo "Amount: " . $order->amount->amount . " " . $order->amount->currencyCode . PHP_EOL;
    
    if ($order->completedDateTime !== null) {
        echo "Completed at: " . $order->completedDateTime->format('Y-m-d H:i:s') . PHP_EOL;
    }
    
} catch (OrderNotFoundException $e) {
    echo "Order not found.";
} catch (WalletPayException $e) {
    echo "Error: " . $e->getMessage();
}
```

### In Laravel

Using the Facade, the same operation looks like this:

```php
use Tigusigalpa\TelegramWallet\Laravel\Facades\WalletPay;

$order = WalletPay::getOrderPreview('2703383946854401');

return response()->json([
    'status' => $order->status->value,
    'amount' => $order->amount->amount,
    'currency' => $order->amount->currencyCode,
]);
```

## Listing Orders

For reconciliation and reporting, you can retrieve a paginated list of all orders created by your store. The `getOrderList` method returns orders sorted by creation time in ascending order.

The `$offset` parameter specifies how many orders to skip from the beginning of the list, and `$count` specifies how many orders to return. The maximum number of orders that can be retrieved in a single call is 10,000.

```php
<?php

use Tigusigalpa\TelegramWallet\WalletPayClient;
use Tigusigalpa\TelegramWallet\Enums\OrderStatus;

$client = new WalletPayClient(apiKey: getenv('WALLETPAY_API_KEY'));

// Retrieve the first 100 orders
$orders = $client->getOrderList(offset: 0, count: 100);

foreach ($orders as $order) {
    echo "Order #{$order->number}: {$order->status->value}" . PHP_EOL;
}
```

### Paginating Through All Orders

To retrieve all orders, you can implement a simple pagination loop:

```php
<?php

$offset = 0;
$count = 100;
$allOrders = [];

do {
    $orders = $client->getOrderList(offset: $offset, count: $count);
    $allOrders = array_merge($allOrders, $orders);
    $offset += count($orders);
} while (count($orders) === $count);

echo "Total orders retrieved: " . count($allOrders);
```

## Getting the Total Order Count

If you simply need to know the total number of orders your store has created, use the `getOrderAmount` method:

```php
$totalOrders = $client->getOrderAmount();
echo "Your store has created {$totalOrders} orders.";
```

## Checking Order Status Programmatically

You can use the `OrderStatus` enum to check the status of an order in a type-safe manner:

```php
use Tigusigalpa\TelegramWallet\Enums\OrderStatus;

$order = $client->getOrderPreview('2703383946854401');

switch ($order->status) {
    case OrderStatus::ACTIVE:
        echo "Awaiting payment.";
        break;
    case OrderStatus::PAID:
        echo "Payment received!";
        break;
    case OrderStatus::EXPIRED:
        echo "Order has expired.";
        break;
    case OrderStatus::CANCELLED:
        echo "Order was cancelled.";
        break;
}
```

## Important Notes on Funds

After a successful payment, the funds are credited to your store's Assets and are held for **48 hours** by default. This is a Wallet Pay policy. After this holding period expires, you can withdraw the funds to your Wallet account balance.

For refunds, you must currently process them manually from your Wallet account. The Wallet Pay team has indicated that refund functionality will be available directly in the Merchant account in the future.
