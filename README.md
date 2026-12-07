# Cashmaal for MyBill

Pakistani payments (JazzCash, EasyPaisa, Perfect Money, bank and crypto) through Cashmaal. Every IPN is re-checked against the Cashmaal verify API before an invoice is marked paid.

This is the official Cashmaal payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Cashmaal website: https://cashmaal.com
- Cashmaal API documentation: https://cashmaal.com/api

## What it does

- Signed webhook notifications

## Supported currencies

PKR and USD

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Cashmaal** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Cashmaal credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Website ID | text | Yes |
| IPN Key | password | Yes |
| Payment method | select | No |

- **Website ID** — The Web ID shown for your site in the Cashmaal dashboard.
- **IPN Key** — Set in your Cashmaal website settings. Cashmaal sends it with every IPN and it must match.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-cashmaal/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
