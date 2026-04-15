The `telegram-wallet-php` SDK uses a hierarchy of typed exceptions to communicate errors clearly and predictably. This allows you to handle specific error conditions gracefully within your application.

## Exception Hierarchy

All exceptions thrown by the SDK extend from the base `WalletPayException` class, which itself extends PHP's standard `\RuntimeException`. This design allows you to catch all SDK-related exceptions with a single `catch` block, or handle specific error types individually.

```
\RuntimeException
└── WalletPayException
    ├── InvalidApiKeyException
    ├── InvalidRequestException
    ├── InvalidWebhookSignatureException
    ├── OrderNotFoundException
    ├── RateLimitException
    └── ServerException
```

## Exception Reference

| Exception Class | HTTP Status | Description |
| :--- | :---: | :--- |
| `WalletPayException` | — | Base exception for all SDK errors. Catch this to handle any SDK-related error. |
| `InvalidApiKeyException` | 401 | Thrown when the provided API key is invalid or missing. |
| `InvalidRequestException` | 400 | Thrown when the request parameters are malformed or invalid. |
| `InvalidWebhookSignatureException` | — | Thrown by `WebhookVerifier` when the webhook signature does not match. |
| `OrderNotFoundException` | 404 | Thrown when the requested order does not exist. |
| `RateLimitException` | 429 | Thrown when the API rate limit has been exceeded. |
| `ServerException` | 500 | Thrown when an unexpected error occurs on the Wallet Pay server. |

## Handling Exceptions

### Basic Error Handling

The simplest approach is to catch the base `WalletPayException` to handle any error from the SDK:

```php
<?php

use Tigusigalpa\TelegramWallet\WalletPayClient;
use Tigusigalpa\TelegramWallet\DTO\CreateOrderRequest;
use Tigusigalpa\TelegramWallet\DTO\MoneyAmount;
use Tigusigalpa\TelegramWallet\Exceptions\WalletPayException;

$client = new WalletPayClient(apiKey: getenv('WALLETPAY_API_KEY'));

try {
    $order = $client->createOrder(new CreateOrderRequest(
        amount: new MoneyAmount('USD', '9.99'),
        description: 'Premium subscription',
        externalId: 'ORDER-' . uniqid(),
        timeoutSeconds: 3600,
        customerTelegramUserId: 123456789,
    ));
    
    echo $order->directPayLink;

} catch (WalletPayException $e) {
    // Handle any SDK-related error
    error_log('Wallet Pay error: ' . $e->getMessage());
}
```

### Granular Error Handling

For more precise control, you can catch specific exception types:

```php
<?php

use Tigusigalpa\TelegramWallet\Exceptions\InvalidApiKeyException;
use Tigusigalpa\TelegramWallet\Exceptions\InvalidRequestException;
use Tigusigalpa\TelegramWallet\Exceptions\RateLimitException;
use Tigusigalpa\TelegramWallet\Exceptions\ServerException;
use Tigusigalpa\TelegramWallet\Exceptions\WalletPayException;

try {
    $order = $client->createOrder($request);
    
} catch (InvalidApiKeyException $e) {
    // The API key is wrong — check your configuration
    error_log('Invalid API key. Please verify WALLETPAY_API_KEY.');
    
} catch (InvalidRequestException $e) {
    // Something is wrong with the request parameters
    error_log('Invalid request: ' . $e->getMessage());
    
} catch (RateLimitException $e) {
    // Too many requests — implement a retry mechanism with backoff
    error_log('Rate limit exceeded. Please retry after a delay.');
    
} catch (ServerException $e) {
    // Wallet Pay server error — not your fault, but retry later
    error_log('Wallet Pay server error: ' . $e->getMessage());
    
} catch (WalletPayException $e) {
    // Catch any other SDK-related error
    error_log('Unexpected Wallet Pay error: ' . $e->getMessage());
}
```

### Handling Webhook Signature Errors

When processing webhooks, always catch `InvalidWebhookSignatureException` to reject unauthorized requests:

```php
<?php

use Tigusigalpa\TelegramWallet\Webhook\WebhookVerifier;
use Tigusigalpa\TelegramWallet\Exceptions\InvalidWebhookSignatureException;

$verifier = new WebhookVerifier('YOUR_STORE_API_KEY');

try {
    $events = $verifier->verifyAndParse(
        $_SERVER['REQUEST_METHOD'],
        parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH),
        $_SERVER['HTTP_WALLETPAY_TIMESTAMP'],
        file_get_contents('php://input'),
        $_SERVER['HTTP_WALLETPAY_SIGNATURE']
    );
    
    // Process events...
    http_response_code(200);
    echo 'OK';

} catch (InvalidWebhookSignatureException $e) {
    // Reject the request — it may be fraudulent
    http_response_code(401);
    echo 'Unauthorized';
}
```

## Best Practices

**Logging**: Always log exceptions with sufficient context (e.g., order ID, user ID) to facilitate debugging without exposing sensitive data.

**Retry Logic**: For `RateLimitException` and `ServerException`, consider implementing an exponential backoff retry strategy rather than failing immediately.

**Idempotency**: Use the `externalId` field in `CreateOrderRequest` to safely retry order creation without creating duplicate orders.

**Fail Gracefully**: Ensure your application provides a meaningful user experience when payment errors occur, such as displaying a friendly error message and offering alternative contact options.
