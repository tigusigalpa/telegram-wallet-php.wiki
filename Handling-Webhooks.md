Webhooks are the primary mechanism by which Wallet Pay notifies your application about the status of an order. When a payment succeeds or fails, Wallet Pay sends an HTTP POST request to a URL you configure in your Merchant account.

## The Importance of Webhooks

Relying solely on the user returning to your application via the `returnUrl` is unreliable. Users might close the app, lose connection, or navigate away before the redirect happens. Webhooks ensure your system is reliably informed of the payment outcome, allowing you to update your database, grant access, or trigger other business logic.

## Configuring Your Webhook URL

Before your application can receive webhooks, you must configure the endpoint in your Wallet Pay Store settings.

1.  Log in to your [Wallet Pay Merchant account](https://pay.wallet.tg).
2.  Navigate to your Store settings.
3.  Locate the Webhook URL configuration field.
4.  Enter the full HTTPS URL of your webhook endpoint (e.g., `https://yourdomain.com/webhook/walletpay`).

**Crucial Requirements:**

*   **HTTPS is Mandatory**: Your webhook URL must use HTTPS with a valid SSL certificate issued by a trusted Certificate Authority (CA) like Let's Encrypt. Self-signed certificates will be rejected.
*   **Exact Path Matching**: The URI path you configure must match exactly what your application expects, including the presence or absence of a trailing slash.
*   **HTTP 200 Response**: Your endpoint must always return an HTTP 200 status code to acknowledge receipt of the webhook. Failure to do so will cause Wallet Pay to retry sending the notification.

## Securing Your Webhook Endpoint

Security is paramount when handling payment notifications. You must verify that incoming requests genuinely originate from Wallet Pay and have not been tampered with.

### IP Allowlisting

As an additional layer of security, you should configure your firewall to only accept requests to your webhook endpoint from Wallet Pay's official IP addresses:

*   `188.42.38.156`
*   `172.255.249.124`

### Signature Verification

Wallet Pay signs every webhook payload using HMAC-SHA256. The `telegram-wallet-php` SDK provides a `WebhookVerifier` class that handles this complex verification process for you.

The signature is calculated using the following formula:

```
stringToSign = HTTP_METHOD + "." + URI_PATH + "." + TIMESTAMP + "." + Base64(BODY)
signature    = Base64(HmacSHA256(stringToSign, API_KEY))
```

## Implementing the Webhook Handler

The `WebhookVerifier` class simplifies parsing and verifying incoming webhooks. It requires your Store API Key to validate the signature.

### Standalone PHP Example

Here is how you can implement a secure webhook handler in a standalone PHP script:

```php
<?php

use Tigusigalpa\TelegramWallet\Webhook\WebhookVerifier;
use Tigusigalpa\TelegramWallet\Enums\WebhookEventType;
use Tigusigalpa\TelegramWallet\Exceptions\InvalidWebhookSignatureException;

// Initialize the verifier with your API key
$verifier = new WebhookVerifier('YOUR_STORE_API_KEY');

try {
    // Verify the signature and parse the events in a single call
    $events = $verifier->verifyAndParse(
        $_SERVER['REQUEST_METHOD'],
        parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH),
        $_SERVER['HTTP_WALLETPAY_TIMESTAMP'],
        file_get_contents('php://input'),
        $_SERVER['HTTP_WALLETPAY_SIGNATURE']
    );
    
    foreach ($events as $event) {
        // Handle duplicate webhooks using the eventId
        if (isEventProcessed($event->eventId)) {
            continue; // Skip if already processed
        }

        if ($event->type === WebhookEventType::ORDER_PAID) {
            // Payment successful!
            $customData = json_decode($event->payload->customData, true);
            
            // Execute your business logic here:
            // - Update order status in your database
            // - Grant premium access to the user
            // - Send a confirmation message
            
            markEventAsProcessed($event->eventId);
        } elseif ($event->type === WebhookEventType::ORDER_FAILED) {
            // Payment failed (expired, cancelled, etc.)
            // Handle the failure appropriately
            markEventAsProcessed($event->eventId);
        }
    }
    
    // Always return HTTP 200 OK
    http_response_code(200);
    echo 'OK';

} catch (InvalidWebhookSignatureException $e) {
    // The signature was invalid; reject the request
    http_response_code(401);
    echo 'Invalid signature';
} catch (\Exception $e) {
    // Handle other potential errors
    http_response_code(500);
    echo 'Internal Server Error';
}

// Dummy functions for illustration
function isEventProcessed($eventId) { return false; }
function markEventAsProcessed($eventId) {}
```

### Handling Duplicate Webhooks

Network issues can cause Wallet Pay to send the same webhook notification multiple times. It is your responsibility to ensure your application handles these duplicates gracefully.

Every webhook event includes a unique `eventId`. You should store this ID in your database when you process an event. Before processing a new event, check if its `eventId` already exists in your database. If it does, simply acknowledge the webhook by returning an HTTP 200 status code without re-executing your business logic.

## Next Steps

If you are building a Laravel application, the SDK provides dedicated tools to make webhook handling even easier. Proceed to the [Laravel Integration](Laravel-Integration) section to learn about the provided Middleware and Service Provider.
