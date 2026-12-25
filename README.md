# UddoktaPay for MyBill

bKash, Nagad, Rocket, Upay and bank payments through your UddoktaPay panel. Every payment is verified with your panel before the invoice is marked paid.

This is the official UddoktaPay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- UddoktaPay website: https://uddoktapay.com
- UddoktaPay API documentation: https://uddoktapay.readme.io/reference/overview

## What it does

- Signed webhook notifications

## Supported currencies

BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **UddoktaPay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the UddoktaPay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Panel URL | text | No |
| API Key | password | Yes |

- **Panel URL** — Your UddoktaPay installation, for example https://pay.example.com. Used in live mode. Test mode always uses https://sandbox.uddoktapay.com.
- **API Key** — From your UddoktaPay panel under Brand Settings. In test mode enter the sandbox key from the UddoktaPay docs. Webhooks must carry this key.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-uddoktapay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
