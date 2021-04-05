## Introduction

This wiki page covers the Wayfair APIs in use by the plugin in this repository.

In general, the modules that use the Wayfair APIs are found in the [src/Core/Api Services](../../tree/main/src/Core/Api/Services) directory and the [src/Services](../../tree/main/src/Services) directory. See the "Reference code" column of the chart found below.

## Auth required

Please review [the separate page for Authentication / Authorization ](https://github.com/wayfair-contribs/plentymarkets-plugin/wiki/Wayfair-API-Authentication-and-Authorization) which covers the API calls for getting the OAuth tokens required for the APIs described here.

Please note that the credentials/tokens used for the "real" Wayfair API endpoint will not work for the separate "Sandbox" endpoint.

## Official documentation

The Wayfair APIs may change over time. See [the developer documentation](https://developer.wayfair.com/docs) for the latest information.

## DryRun

As of April 2021, all released versions of the plugin in this repository use a "DryRun" flag when set to "test mode," to help users onboard to Wayfair's platform.

**The "DryRun" flag is deprecated and should NOT be used in perpetuity.**

The "DryRun" flag is a legacy implementation of "just testing," which is supported by a limited set of the Wayfair API methods (see chart below). Transactions are made with the "real" endpoint (api.wayfair.com) and the return data is exactly the same as a "real" interaction with the API, but **no changes are made on the Wayfair back-end**, so "DryRun" cannot be used to test a series of stateful transactions.

## Sandbox

As of April 2021, no released versions of the plugin in this repository use the "Sandbox" environment.

The [Sandbox environment](https://developer.wayfair.com/docs/#test-endpoint) is the current test-time implementation of Wayfair's APIs. Transactions are made with a separate endpoint (sandbox.api.wayfair.com) which uses separate data sources. Unlike the legacy "DryRun" flag, the Sandbox environment is stateful and can be used to test a much larger set of API methods (see chart below).

## APIs in Use
| Action | API Endpoint | GraphQL Mutation | GraphQL Query | Reference code | "DryRun" flag supported| Available in "Sandbox Environment"| Notes |
| -- | -- | -- | -- | -- | -- | -- | -- |
| Accept Orders | v1/graphql | [accept](https://developer.wayfair.com/docs/#accept-order-mutation) | - | [AcceptOrderService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/AcceptOrderService.php) | Yes | Yes | |
| Send ASN to Wayfair | v1/graphql | [shipment](https://developer.wayfair.com/docs/#ship-notification-mutation) | - | [ASNService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/ASNService.php) | Yes | Yes | |
| Fetch Multiple Orders from Wayfair | v1/graphql | - | _purchaseOrders_ **- deprecated - see Notes!**) | [FetchOrderService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/FetchOrderService.php) | See Notes| Yes | **Should be using [getDropshipPurchaseOrders query](https://developer.wayfair.com/docs/#dropship-order-query).** Additionally, the Supplier may need to have "sandbox" environment set up for this to work with "DryRun" |
| Fetch Order Details from Wayfair | v1/graphql | - | _purchaseOrders_ **- deprecated - see Notes!** | [PurchaseOrderService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/PurchaseOrderService.php) | See Notes| Yes | **Should be using [getDropshipPurchaseOrders query](https://developer.wayfair.com/docs/#dropship-order-query).** Additionally, the Supplier may need to have "sandbox" environment set up for this to work with "DryRun" |
| Send inventory amounts to Wayfair | v1/graphql | [save inventory](https://developer.wayfair.com/docs/#save-inventory-mutation) | - | [InventoryService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/InventoryService.php) | Yes | Yes | |
| Register a Shipment | v1/graphql | [register purchaseOrders](https://developer.wayfair.com/docs/#register-mutation) | - | [RegisterPurchaseOrderService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/RegisterPurchaseOrderService.php) | No | Yes | |
| Get Shipping Labels for Wayfair Shipping | [v1/shipping_label](https://developer.wayfair.com/docs/#shipping-label-retrieval) | - | - | [SaveOrderDocumentService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Services/SaveOrderDocumentService.php) | No | No | |
| Get a Customs Document from Wayfair | v1/customs_document/ | - | - | [SaveCustomsInvoiceService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Services/SaveCustomsInvoiceService.php) | No | No | Relatively new functionality - required for **some** orders due to "Brexit." Part of registrations, so not available under test. |
| Get Packing Slips from Wayfair | [v1/packing_slip](https://developer.wayfair.com/docs/#packing-slip-retrieval) | - | - | [SavePackingSlipService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Services/SavePackingSlipService.php) | No | No | Packing slips may not always be available/required. |