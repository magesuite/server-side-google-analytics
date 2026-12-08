# MageSuite_ServerSideGoogleAnalytics

## Overview

- Module: `MageSuite_ServerSideGoogleAnalytics`
- Namespace: `MageSuite\ServerSideGoogleAnalytics`
- Package: `creativestyle/magesuite-server-side-google-analytics`
- GitLab repo: `magesuite/server-side-google-analytics`
- Project: reusable MageSuite module (MGS-4388); used on the iPet project (IPET)
- Depends on (none declared in `module.xml` sequence):
  - `MageSuite_Queue` (composer only): `MageSuite\Queue\Service\Publisher` and `HandlerInterface` for async sending
  - `Magento_Sales`: order events, `sales_order` column
  - `Magento_GoogleAnalytics` (not declared): plugin target that suppresses client-side order tracking
  - `MagePal_GoogleAnalytics4` (not declared, not installed in this project): optional plugin target
  - `Magento_Tax`: price display type config
- Admin config: MageSuite tab, section `server_side_google_analytics`, groups `general`, `product`
- ACL: `MageSuite_ServerSideGoogleAnalytics::configuration`
- Config reader: `Helper/Configuration.php`

## Summary

Sends e-commerce `purchase` and `refund` events for orders to Google Analytics from the server through the Universal Analytics Measurement Protocol v1 (`/collect`), asynchronously via the MageSuite queue, instead of relying on the browser on the checkout success page. It stores the visitor's GA client ID from the `_ga` cookie on the order, sends order totals, products (SKU, name, qty, price, brand, configurable custom dimensions) and the customer's previous order count as `cd1`, and disables the client-side order tracking of Magento_GoogleAnalytics and MagePal GA4 on the success page to avoid duplicates.

## Features

### 1. GA client ID on the order (MGS-4388)

- Entry: `Observer/SaveUserIdInOrder.php` on `sales_order_place_before` (`etc/events.xml`, global)
- Config: `server_side_google_analytics/general/enabled` (no default in `config.xml`, so off)
- DB: `sales_order.ga_user_id` varchar(255)
- Logic:
  - `Model/GetUserId.php`: `<id>.<timestamp>` from the `_ga` cookie when its version part is `GA1`; otherwise a random ID + current time
- Gotchas:
  - the observer is global, so admin-created and API orders get a random or admin-cookie ID and are tracked as purchases too
  - orders placed while the module was disabled have no `ga_user_id` and are never sent, neither purchase nor refund

### 2. Purchase and refund events via queue (MGS-4388)

- Entry: `etc/events.xml` (global):
  - `Observer/AddPurchaseEventToQueue.php` on `sales_model_service_quote_submit_success`
  - `Observer/AddRefundEventToQueueCreditmemo.php` on `sales_order_creditmemo_refund`
  - `Observer/AddRefundEventToQueueOrderCancelation.php` on `order_cancel_after`
- Consumer: messages go to `magesuite.consumer` (MageSuite_Queue) with handlers `Model/Queue/PurchaseEventHandler.php` / `RefundEventHandler.php`, payload is the order ID
- Config: `general/account_number` (tracking ID `UA-...`), `general/sandbox_mode` (default scope only, sends to `/debug/collect`), `general/debug_mode` (default scope only, logs request params and HTTP status via `Psr\Log\LoggerInterface::debug`)
- Logic:
  - `Model/Event/AbstractBuilder.php` builds params `t=event`, `cid`, `ti`, `ta`, `tr` (grand total), `ts` (shipping, excl. or incl. tax per `tax/display/type`), `tt`, `cu`, `pa`, `tcc`, plus product params of up to 200 visible items
  - `PurchaseBuilder` adds `uip` (order remote IP), `dp=/checkout/onepage/success/`, `cd1` = count of other non-canceled orders with the same customer email (`Model/ResourceModel/GetNumberOfOrders.php`)
  - `Model/Client.php` POSTs to `https://www.google-analytics.com/collect`; a non-200 status throws, the handler catches `\Exception` and logs it as critical (no retry)
- Gotchas:
  - Measurement Protocol v1 belongs to Universal Analytics, which Google stopped processing in 2023; GA4 properties (`G-...`) are not supported by this client
  - refund sends the whole order totals and all items, also for partial credit memos; an order that is cancelled and also refunded sends two refunds
  - `Client` sets no connection or request timeout on the Magento curl client
  - `MageSuite\InstantPurchaseServerSideGa` plugs into `PurchaseBuilder::create()` to add a dimension; keep the method name and the `DataObject` return

### 3. Product parameters (MGS-4388)

- Entry: `Model/CompositeProductDataProvider.php`, preference for `Model/ProductDataProviderInterface.php` (`etc/di.xml`); providers `default_parameters`, `price`, `brand`, `custom_dimension` are merged with `array_merge_recursive`
- Config: `product/brand_attribute` (default `brand`, default scope only), `product/custom_dimension` (serialized rows `dimension_index` 1–200 + `product_attribute`, admin `Block/Adminhtml/Form/Field/CustomDimension.php`)
- Logic:
  - `prNid`, `prNnm`, `prNqt` from the order item; `prNpr` = item price excl. or incl. tax per `tax/display/type`
  - `prNcdM` = attribute value (option label for source attributes), cut to 150 chars
- Gotchas:
  - `Model/ProductDataProvider/Brand.php` checks an undefined `$productBrand`, so `prNbr` is never sent
  - `Model/ProductDataProvider/CustomDimension.php` cuts long values with `substr($string, ...)` (undefined variable), which throws a `TypeError` under `strict_types` for values over 150 chars; `TypeError` is not caught by the queue handlers' `catch (\Exception)`
  - other providers can be added through the `productDataProviders` argument in `di.xml`

### 4. Disable client-side order tracking

- Why: avoid counting the purchase twice when the server sends it
- Entry: `etc/frontend/di.xml`, sortOrder 10:
  - `Plugin/Magento/GoogleAnalytics/Block/Ga/DisableOrderTracking.php`: `around` `Magento\GoogleAnalytics\Block\Ga::getOrdersTrackingCode()`, returns nothing when enabled
  - `Plugin/MagePal/GoogleAnalytics4/Helper/Data/DisableOnSuccessPage.php`: `after` `MagePal\GoogleAnalytics4\Helper\Data::isEnabled()`, `false` on `checkout_onepage_success`
- Gotchas:
  - GTM-based or other GA4 integrations (e.g. MagePal Google Tag Manager, Magento_GoogleGtag) are not suppressed

## Known inaccuracies

- `etc/changelog.xml` 1.0.7 cites `IPET-2249` (margin calculation); the commit is `IPET-2215`
- `etc/module.xml` has no `<sequence>` although the module uses `MageSuite_Queue`, `Magento_Sales` and plugs into `Magento_GoogleAnalytics`

## Tests

- `Test/Integration/Model/Event/PurchaseBuilderTest.php`, `RefundBuilderTest.php`: built parameter arrays for a fixture order
- `Test/Integration/Model/ResourceModel/GetNumberOfOrdersTest.php`, `Test/Integration/Observer/SaveUserIdInOrderTest.php`
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-server-side-google-analytics/Test/Integration/` (run as in `mgs-cli`)
- Not covered: brand and custom dimension providers, `Client`, queue handlers, the frontend plugins
