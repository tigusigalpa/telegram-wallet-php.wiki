Integrating a payment system requires careful attention to security. This page outlines the best practices you should follow when using the `telegram-wallet-php` SDK to ensure your application and your users' funds are protected.

## Protecting Your API Key

Your Wallet Pay Store API Key is the most sensitive credential in your integration. Anyone who possesses it can create orders on behalf of your store.

**Never hard-code your API key** directly in your source code. This is especially important if your code is stored in a version control system like Git, as the key could be exposed in your commit history.

Instead, always load your API key from environment variables:

```php
// Correct: Load from environment
$client = new WalletPayClient(apiKey: getenv('WALLETPAY_API_KEY'));

// Incorrect: Never do this
$client = new WalletPayClient(apiKey: 'sk_live_abc123...');
```

For Laravel applications, use the `.env` file and ensure it is listed in your `.gitignore`:

```dotenv
# .env
WALLETPAY_API_KEY=your_store_api_key_here
```

## Always Verify Webhook Signatures

Every incoming webhook request must have its signature verified before you process it. Failing to do so could allow malicious actors to send fake payment notifications to your endpoint, potentially granting access or fulfilling orders without actual payment.

The `WebhookVerifier` class handles this for you. Use the `verifyAndParse` method, which both verifies the signature and throws an `InvalidWebhookSignatureException` if the signature is invalid:

```php
use Tigusigalpa\TelegramWallet\Webhook\WebhookVerifier;
use Tigusigalpa\TelegramWallet\Exceptions\InvalidWebhookSignatureException;

$verifier = new WebhookVerifier(getenv('WALLETPAY_API_KEY'));

try {
    $events = $verifier->verifyAndParse(
        $_SERVER['REQUEST_METHOD'],
        parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH),
        $_SERVER['HTTP_WALLETPAY_TIMESTAMP'],
        file_get_contents('php://input'),
        $_SERVER['HTTP_WALLETPAY_SIGNATURE']
    );
    // Process events safely
} catch (InvalidWebhookSignatureException $e) {
    http_response_code(401);
    exit;
}
```

If you are using Laravel, the provided `VerifyWalletPayWebhook` middleware handles this automatically for any route it is applied to.

## Implement Idempotency

Wallet Pay may send the same webhook notification more than once due to network retries. Without idempotency checks, your application could process the same payment event multiple times, leading to issues such as granting premium access multiple times or sending duplicate confirmation emails.

Every `WebhookEvent` contains a unique `eventId`. Store this ID in your database when you successfully process an event. Before processing any new event, check if its `eventId` already exists.

```php
foreach ($events as $event) {
    // Check if this event has already been processed
    if (ProcessedWebhookEvent::where('event_id', $event->eventId)->exists()) {
        continue; // Skip — already handled
    }
    
    // Process the event
    if ($event->type === WebhookEventType::ORDER_PAID) {
        // ... your business logic ...
    }
    
    // Record the event as processed
    ProcessedWebhookEvent::create(['event_id' => $event->eventId]);
}
```

## Restrict Webhook Access by IP

As an additional layer of defense, configure your server's firewall or application-level IP filtering to only accept requests to your webhook endpoint from Wallet Pay's official IP addresses:

*   `188.42.38.156`
*   `172.255.249.124`

This significantly reduces the attack surface of your webhook endpoint.

## Use HTTPS

Your webhook URL must use HTTPS with a certificate from a trusted Certificate Authority (CA). Self-signed certificates are not accepted by Wallet Pay. Services like [Let's Encrypt](https://letsencrypt.org/) provide free, trusted SSL certificates.

Additionally, ensure that all communication between your application and the Wallet Pay API is over HTTPS, which the SDK enforces by default.

## Validate `customData` Carefully

The `customData` field allows you to attach arbitrary metadata to an order. When you receive this data back in a webhook, treat it as untrusted user input. Always validate and sanitize the contents before using it in your business logic.

```php
$customData = json_decode($event->payload->customData, true);

// Validate that expected keys exist and have the correct types
if (!isset($customData['user_id']) || !is_int($customData['user_id'])) {
    // Invalid custom data — log and handle appropriately
    return;
}

$userId = (int) $customData['user_id'];
```

## Restrict the `customerTelegramUserId`

Always specify the `customerTelegramUserId` when creating an order. This ensures that only the intended user can open the payment page, preventing payment links from being shared or used by unauthorized individuals.
