# Mage2Expert International Telephone Input – Hyvä Compatibility

Makes [Mage2Expert International Telephone Input](https://magentoexpert.co.in/extensions/int-telephone.html)
work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, admin settings, the saved country code, address
formatting and the REST API. This module only replaces its Luma (RequireJS / jQuery / LESS) storefront
script with a plain JavaScript version and CSS compiled into your Hyvä theme, so no RequireJS is loaded
on Hyvä pages.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert International Telephone Input](https://magentoexpert.co.in/extensions/int-telephone.html)
  (`mage2expert/module-int-telephone`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-int-telephone
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → International Telephone Input**:

- Country flag + dial code dropdown with country search (by name or dial code, e.g. `+44`)
- IP-based country auto-detection, default country, show/hide flags
- Per-country number masks and digit-count validation, using Hyvä's form validation on the customer
  address and registration forms, and an inline message on the contact form
- The selected country is saved with the address and pre-selected when the address is edited again
- Applies to the customer address form, account registration and Contact Us, following the
  "Apply On" settings
- Keyboard support: Arrow Down opens the list, arrow keys move between countries, Enter selects,
  Escape closes and returns focus
- Works with Hyvä's Content Security Policy (strict CSP) mode

## Checkout

Hyvä stores without Hyvä Checkout use the Luma checkout (Hyvä Luma Checkout fallback). There the base
module's own checkout integration is used unchanged.

## How it works

On Hyvä themes the base module's `config.phtml` is replaced by a plain JavaScript version fed by the
base module's own configuration view model. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
