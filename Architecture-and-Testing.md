This section provides an overview of the SDK's internal architecture and explains how to run the test suite.

## Project Structure

The `telegram-wallet-php` library is organized into a clean, modular structure that separates concerns and makes the codebase easy to navigate and extend.

```
telegram-wallet-php/
├── config/
│   └── walletpay.php           # Default configuration for Laravel
├── src/
│   ├── Contracts/
│   │   └── WalletPayClientInterface.php  # Interface for the client
│   ├── DTO/
│   │   ├── CreateOrderRequest.php        # DTO for creating orders
│   │   ├── MoneyAmount.php               # DTO for monetary values
│   │   ├── OrderListResponse.php         # DTO for order list responses
│   │   ├── OrderPreview.php              # DTO for order details
│   │   ├── PaymentOption.php             # DTO for payment option details
│   │   ├── WebhookEvent.php              # DTO for webhook events
│   │   └── WebhookPayload.php            # DTO for webhook payloads
│   ├── Enums/
│   │   ├── Currency.php                  # Currency enum
│   │   ├── OrderStatus.php               # Order status enum
│   │   └── WebhookEventType.php          # Webhook event type enum
│   ├── Exceptions/
│   │   ├── InvalidApiKeyException.php
│   │   ├── InvalidRequestException.php
│   │   ├── InvalidWebhookSignatureException.php
│   │   ├── OrderNotFoundException.php
│   │   ├── RateLimitException.php
│   │   ├── ServerException.php
│   │   └── WalletPayException.php        # Base exception
│   ├── Laravel/
│   │   ├── Facades/
│   │   │   └── WalletPay.php             # Laravel Facade
│   │   ├── Http/
│   │   │   └── Middleware/
│   │   │       └── VerifyWalletPayWebhook.php  # Webhook verification middleware
│   │   └── WalletPayServiceProvider.php  # Laravel Service Provider
│   ├── Webhook/
│   │   └── WebhookVerifier.php           # Webhook signature verifier
│   └── WalletPayClient.php               # Main API client
└── tests/
    ├── Feature/                          # Integration/feature tests
    └── Unit/                             # Unit tests
```

## Design Principles

The SDK is built with several key design principles in mind.

**Interface-Driven Design**: The `WalletPayClient` implements the `WalletPayClientInterface`. This makes it straightforward to mock the client in your own tests, as you can inject a mock implementation that satisfies the interface.

**Immutable DTOs**: All Data Transfer Objects use `readonly` properties (a PHP 8.1+ feature), ensuring that data received from the API cannot be accidentally mutated.

**Typed Exceptions**: Rather than throwing generic exceptions, the SDK uses a hierarchy of specific exception types. This allows consuming code to handle different error conditions precisely.

**Separation of Concerns**: The Laravel-specific code is entirely isolated within the `src/Laravel` directory. The core `WalletPayClient` and related classes have no dependency on the Laravel framework, making the package truly portable.

## Running the Tests

The SDK includes a comprehensive test suite built with PHPUnit. Before running the tests, ensure you have installed all development dependencies:

```bash
composer install
```

### Running All Tests

```bash
vendor/bin/phpunit
```

### Running Only Unit Tests

Unit tests verify the behavior of individual classes and methods in isolation, without making real HTTP requests.

```bash
vendor/bin/phpunit --testsuite Unit
```

### Running Only Feature Tests

Feature tests verify the integration between multiple components.

```bash
vendor/bin/phpunit --testsuite Feature
```

### Running Tests with Coverage

To generate an HTML coverage report:

```bash
vendor/bin/phpunit --coverage-html coverage
```

The report will be generated in the `coverage/` directory.

## Contributing to the Project

Contributions are welcome. If you have found a bug or have an idea for a new feature, please open an issue or submit a pull request.

When contributing, please follow these guidelines:

1.  **Fork** the repository on GitHub.
2.  **Create a branch** for your change (`git checkout -b fix/your-fix-description`).
3.  **Make your changes** and ensure all existing tests pass.
4.  **Write tests** for any new functionality.
5.  **Follow PSR-12** coding standards.
6.  **Open a Pull Request** with a clear description of your changes.

## Roadmap

The SDK is designed with extensibility in mind. The architecture cleanly separates the current payment functionality from future features. When Wallet Pay adds new APIs — such as spot trading, tokenized stocks, or perpetual futures — support can be added without introducing breaking changes to existing code.
