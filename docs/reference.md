# Cashmaal integration reference

Package version 1.0.1. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `cashmaal`
- Class: `Modules\PaymentGateways\Cashmaal\CashmaalGateway`
- Installed path: `modules/payment-gateways/cashmaal/CashmaalGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `web_id` (text), required — Website ID. The Web ID shown for your site in the Cashmaal dashboard.
- `ipn_key` (password), required — IPN Key. Set in your Cashmaal website settings. Cashmaal sends it with every IPN and it must match.
- `pay_method` (select) — Payment method

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
