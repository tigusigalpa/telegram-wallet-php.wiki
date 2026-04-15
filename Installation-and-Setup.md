This guide will walk you through the process of installing and configuring the `telegram-wallet-php` SDK in your project. Whether you are using a standalone PHP application or integrating it into a Laravel project, the setup is straightforward.

## Prerequisites

Before installing the package, ensure your environment meets the following requirements:

*   **PHP Version**: 8.1 or higher.
*   **Extensions**: The `ext-json` extension must be enabled.
*   **Laravel Version**: If you are using Laravel, versions 9.x, 10.x, 11.x, 12.x, or 13.x are supported.

## Installation via Composer

The recommended way to install the SDK is through Composer. Run the following command in your project's root directory:

```bash
composer require tigusigalpa/telegram-wallet-php
```

## Standalone Configuration

If you are not using Laravel, you can initialize the `WalletPayClient` directly. The client requires your Store API Key, which you can obtain from your Wallet Pay Merchant account.

```php
<?php

use Tigusigalpa\TelegramWallet\WalletPayClient;
use GuzzleHttp\Client;

// Simple initialization using only your API key
$client = new WalletPayClient(apiKey: getenv('WALLETPAY_API_KEY'));

// Advanced initialization with a custom HTTP client and timeout
$client = new WalletPayClient(
    apiKey: getenv('WALLETPAY_API_KEY'),
    timeout: 60,
    httpClient: new Client(['verify' => true])
);
```

## Laravel Configuration

For Laravel projects, the package utilizes auto-discovery, meaning the Service Provider and Facade are registered automatically. However, you may want to publish the configuration file to customize the settings.

### Publishing the Configuration

Run the following Artisan command to publish the `walletpay.php` configuration file to your `config` directory:

```bash
php artisan vendor:publish --tag=walletpay-config
```

### Environment Variables

After publishing the configuration, add the necessary environment variables to your `.env` file:

```dotenv
WALLETPAY_API_KEY=your_store_api_key_here
WALLETPAY_WEBHOOK_PATH=/webhook/walletpay
WALLETPAY_BASE_URL=https://pay.wallet.tg
WALLETPAY_TIMEOUT=30
```

### Configuration File Details

The published `config/walletpay.php` file will look like this:

```php
<?php

return [
    'api_key' => env('WALLETPAY_API_KEY'),
    'base_url' => env('WALLETPAY_BASE_URL', 'https://pay.wallet.tg'),
    'timeout' => env('WALLETPAY_TIMEOUT', 30),
    'webhook_path' => env('WALLETPAY_WEBHOOK_PATH', '/webhook/walletpay'),
];
```

## Obtaining Your API Key

To use this SDK, you need a valid API Key from Wallet Pay. Follow these steps to get one:

1.  Log in to the [Wallet Pay Merchant account](https://pay.wallet.tg).
2.  Complete the necessary surveys and KYC/KYB checks.
3.  Create your first 'Store'.
4.  Navigate to the store settings and generate your 'API Key'.

Keep this key secure and never expose it in client-side code or public repositories.

## Next Steps

Once installed and configured, you are ready to start accepting payments. Proceed to the [Creating Orders](Creating-Orders) section to learn how to generate payment links for your users.
