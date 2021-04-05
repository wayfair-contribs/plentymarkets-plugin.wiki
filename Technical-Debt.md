## Introduction

This document covers technical debt that has been identified in this repository but has not yet been resolved.

## Validate Supplier IDs when configuring Plentymarkets Warehouse mappings

The Plentymarkets user MUST manually map their Plentymarkets Warehouses to Wayfair Supplier IDs, via the "Warehouses" page in the plugin's UI. The plugin currently lacks proper validation of the Wayfair Supplier ID values, which will lead to data mismatch issues when calling the Wayfair APIs.

Expected validation:
* Supplier ID is in the acceptable format
* Supplier ID is considered "active" by Wayfair APIs
* Wayfair data for Supplier is accessible when using the current Wayfair credentials

## Properly determine the "Next Availability Date" for products

The `getAvailableDate` function found in [InventoryMapper](../../blob/main/src/Mappers/InventoryMapper.php) is used to determine when an out-of-stock product should be expected to be in-stock again.

This is the original implementation, and it lacks documentation. It is unknown if the data source (the `bestBeforeDate` field on a subset of Plentymarkets `Stock Movement` for the Plentymarkets `Variation`) is appropriate.
Additionally, the search with `VariationStockRepositoryContract` is configured to return 50 items, so it is unclear if the appropriate (most recent, still relevant) `Stock Movement` results are being considered.

## Create a dedicated Tracking Number service module 

The logic for getting Tracking Numbers is inappropriately included in [the Fetch Document modules](../../blob/main/src/Core/Api/Services/FetchDocumentService.php) and it currently exposes proprietary "Wayfair Tracking Events" instead of serving Tracking Number data to other modules. The comments in the code incorrectly describe the outputs of related functions.

This design is confusing to developers and muddles the contracts for modules in the repository. It is making high-level code dependent on low-level Wayfair implementations.

## Encrypt data placed in Plentymarkets storage

Due to the nature of the Plentymarkets storage APIs in use, the data that the plugin gets from Wayfair may be obtainable by other plugins running within the user's Plentymarkets app.
The caching of sensitive data should be reviewed in order to do it in a more secure way, such as the use of encryption.
