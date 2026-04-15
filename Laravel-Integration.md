The `telegram-wallet-php` SDK provides first-class support for Laravel, making it incredibly easy to integrate Telegram Wallet Pay into your applications. This section details the specific features and tools available for Laravel developers.

## Service Provider and Auto-Discovery

When you install the package via Composer, Laravel's package auto-discovery feature automatically registers the `WalletPayServiceProvider`. This means you don't need to manually add the provider to your `config/app.php` file.

However, if you have disabled auto-discovery or prefer manual registration, you can add the provider to the `providers` array in `config/app.php`:

```php
// config/app.php
'providers' => [
    // ... other providers
    Tigusigalpa\TelegramWallet\Laravel\WalletPayServiceProvider::class,
],
```

## The WalletPay Facade

The SDK includes a Facade that provides a clean, static interface to the `WalletPayClient`. This allows you to interact with the API without needing to manually instantiate the client or inject it into your controllers.

To use the Facade, you can alias it in your `config/app.php` file (though auto-discovery usually handles this as well):

```php
// config/app.php
'aliases' => [
    // ... other aliases
    'WalletPay' => Tigusigalpa\TelegramWallet\Laravel\Facades\WalletPay::class,
],
```

### Using the Facade

With the Facade registered, you can call methods on the `WalletPayClient` statically:

```php
use Tigusigalpa\TelegramWallet\Laravel\Facades\WalletPay;
use Tigusigalpa\TelegramWallet\DTO\CreateOrderRequest;
use Tigusigalpa\TelegramWallet\DTO\MoneyAmount;

$order = WalletPay::createOrder(new CreateOrderRequest(
    amount: new MoneyAmount('USD', '9.99'),
    description: 'Premium subscription',
    externalId: 'SUB-' . $user->id . '-' . time(),
    timeoutSeconds: 3600,
    customerTelegramUserId: $user->telegram_id,
    autoConversionCurrency: 'USDT',
    returnUrl: 'https://t.me/YourBot/YourApp',
    customData: json_encode(['user_id' => $user->id])
));

return response()->json(['pay_url' => $order->directPayLink]);
```

## Webhook Middleware

Handling webhooks securely is crucial. The SDK provides a dedicated middleware, `VerifyWalletPayWebhook`, that automatically verifies the HMAC-SHA256 signature of incoming webhook requests.

### Registering the Middleware

To use the middleware, you must register it in your `app/Http/Kernel.php` file. Add it to the `$middlewareAliases` array:

```php
// app/Http/Kernel.php
protected $middlewareAliases = [
    // ... other middleware
    'walletpay.webhook' => \Tigusigalpa\TelegramWallet\Laravel\Http\Middleware\VerifyWalletPayWebhook::class,
];
```

### Applying the Middleware to Routes

Once registered, you can apply the `walletpay.webhook` middleware to the route that handles your Wallet Pay webhooks. This ensures that only requests with a valid signature reach your controller logic.

```php
// routes/api.php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\Log;
use Tigusigalpa\TelegramWallet\Webhook\WebhookVerifier;

Route::post('/webhook/walletpay', function (Request $request, WebhookVerifier $verifier) {
    // The middleware has already verified the signature
    // Now, parse the events from the request body
    $events = $verifier->parseWebhookEvents($request->getContent());
    
    foreach ($events as $event) {
        Log::info('Payment webhook received', [
            'event_id' => $event->eventId,
            'type' => $event->type->value,
        ]);
        
        // Implement your business logic here
        // (e.g., update order status, grant access)
    }
    
    // Always return a 200 OK response
    return response('OK', 200);
})->middleware('walletpay.webhook');
```

## Full Controller Example

For a more structured approach, you can encapsulate your payment creation and webhook handling logic within a dedicated controller.

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Tigusigalpa\TelegramWallet\Laravel\Facades\WalletPay;
use Tigusigalpa\TelegramWallet\DTO\CreateOrderRequest;
use Tigusigalpa\TelegramWallet\DTO\MoneyAmount;
use Tigusigalpa\TelegramWallet\Webhook\WebhookVerifier;
use Tigusigalpa\TelegramWallet\Enums\WebhookEventType;

class PaymentController extends Controller
{
    public function create(Request $request)
    {
        $user = $request->user();

        $order = WalletPay::createOrder(new CreateOrderRequest(
            amount: new MoneyAmount('USD', '9.99'),
            description: 'Premium subscription',
            externalId: 'SUB-' . $user->id . '-' . time(),
            timeoutSeconds: 3600,
            customerTelegramUserId: $user->telegram_id,
            autoConversionCurrency: 'USDT',
            returnUrl: 'https://t.me/YourBot/YourApp',
            customData: json_encode(['user_id' => $user->id])
        ));

        return response()->json(['pay_url' => $order->directPayLink]);
    }

    public function webhook(Request $request, WebhookVerifier $verifier)
    {
        // The 'walletpay.webhook' middleware ensures the signature is valid
        $events = $verifier->parseWebhookEvents($request->getContent());

        foreach ($events as $event) {
            // Implement idempotency check here
            // if (EventProcessed::where('event_id', $event->eventId)->exists()) { continue; }

            if ($event->type === WebhookEventType::ORDER_PAID) {
                $customData = json_decode($event->payload->customData, true);
                $userId = $customData['user_id'] ?? null;

                if ($userId) {
                    Log::info("Payment successful for user: {$userId}");
                    // Grant premium access, update database, etc.
                }
            } elseif ($event->type === WebhookEventType::ORDER_FAILED) {
                Log::warning("Payment failed for event: {$event->eventId}");
                // Handle failure
            }

            // Mark event as processed
            // EventProcessed::create(['event_id' => $event->eventId]);
        }

        return response('OK', 200);
    }
}
```

Remember to apply the middleware to the webhook route in your `routes/api.php` file:

```php
Route::post('/webhook/walletpay', [PaymentController::class, 'webhook'])->middleware('walletpay.webhook');
```

## Next Steps

For a comprehensive list of all available methods, DTOs, and Enums, refer to the [API Reference](API-Reference) section.
