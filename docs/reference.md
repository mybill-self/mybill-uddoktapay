# UddoktaPay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `uddoktapay`
- Class: `Modules\PaymentGateways\Uddoktapay\UddoktapayGateway`
- Installed path: `modules/payment-gateways/uddoktapay/UddoktapayGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_url` (text) — Panel URL. Your UddoktaPay installation, for example https://pay.example.com. Used in live mode. Test mode always uses https://sandbox.uddoktapay.com.
- `api_key` (password), required — API Key. From your UddoktaPay panel under Brand Settings. In test mode enter the sandbox key from the UddoktaPay docs. Webhooks must carry this key.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
