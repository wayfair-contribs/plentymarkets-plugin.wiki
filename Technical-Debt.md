## Introduction

This document covers technical debt that has been identified in this repository but has not yet been resolved.

## Unreliable Inventory updates that fail to complete or fail to start

As mentioned in [Plugin Functionalities](../Plugin-Functionalities), the plugin MUST send regular Inventory updates to Wayfair:
* Once per day, send ALL inventory information for all Warehouses for ALL products
* Every 15 minutes, send ALL inventory information for all Warehouses for every product that has experienced an inventory change (increase, decrease, discontinuation, addition/removal of Warehouse).

**There is no record of any version of this plugin being able to meet this contract,** due to an inability to configure Plentymarkets Cron jobs appropriately, combined with occasional coding issues experienced when the Cron jobs run.

The constant efforts to resolve inventory issues are evident when reviewing [the version history of this repository](../../releases):
 * Version 1.1.1 was determined to be failing due to out-of-memory issues on the Plentymarkets side when the request payload was being built up.
  * Version 1.1.2 and later chunked inventory information to attempt to overcome this.
 * Some versions of the plugin used the incorrect Plentymarkets APIs such that they were looking for changes to Product data instead of changes to Inventory data.
   * Plentymarkets deprecated/removed the API that was in use by early versions of the plugin.
 * Some versions of the plugin failed to page through the data returned from Plentymarkets APIs and therefore could only provide Wayfair with the inventory data for 50 product variations or fewer.
 * Some versions of the plugin sent inventory amounts only for Warehouses that had experienced changes, so stock numbers for Products were suddenly much lower than they should have been.
     * This included Products suddenly having no inventory at all, because it went out of stock in a single Warehouse.

Even when the inventory sync mechanism was working in a testing environment with a small amount of inventory, it was hindered by another outstanding issue where the user was required to initiate their "first inventory sync" for the following reasons:
* The "full" inventory had to be run in a "daily" Cron job container in order for the Plentymarkets system to allow it to complete fully
    * The Plentymarkets code review team rejected an update where the "full" inventory was run as needed inside the "periodic" Cron job, due to the time constraints.
* The periodic "updates" should be paused/blocked before the first full inventory syncs and during any subsequent "full" inventory syncs. These updates provide no value until the "full" inventory has completed, as they are a "diff" from what Wayfair already knows about the inventory.
    * Properly blocking/unblocking the Cron jobs via data in the Plentymarkets data storage proved quite difficult, and the plugin often gets "stuck" waiting for some inventory sync to complete, long after the most recent sync has completed or failed.

A symptom of this technical debt was publicized at earlier date via [this issue report](https://github.com/wayfair-contribs/plentymarkets-plugin/issues/207).

## Properly assign the Warehouse for an order, or do not attempt it at all.

The plugin currently attempts to assign a Plentymarkets Warehouse for new Plentymarkets Orders that are created from Wayfair Order data. The logic in use (*first* Plentymarkets Warehouse that is mapped to the incoming Wayfair supplier ID) predates most updates that have been made to the plugin since version 1.1.2 and therefore is not always choosing the most appropriate Plentymarkets Warehouse. Without manual intervention, this also creates artificial load on a single Warehouse when multiple Warehouses are mapped to a single Wayfair Supplier ID.

**It may make sense to abandon automatic Warehouse assignments if possible, and force the Plentymarkets user to do the assignment.**

The factors required for proper assignment include but are not limited to:
* Warehouse has mapped to the incoming Wayfair Supplier ID by the user in the UI
* Warehouse has appropriate stock level for the ordered item(s) and/or is expected to have the right amount of stock for the ordered item(s) sooner than other Warehouses
* Distance between Warehouse and destination is acceptable
* Considerations for cross-border commerce between Warehouse and customer

## Validate Supplier IDs when configuring Plentymarkets Warehouse mappings

The Plentymarkets user MUST manually map their Plentymarkets Warehouses to Wayfair Supplier IDs, via the "Warehouses" page in the plugin's UI. The plugin currently lacks proper validation of the Wayfair Supplier ID values, which will lead to data mismatch issues when calling the Wayfair APIs.

Expected validation:
* Supplier ID is in the acceptable format
* Supplier ID is considered "active" by Wayfair APIs
* Wayfair data for Supplier is accessible when using the current Wayfair credentials

## Properly determine the "Next Availability Date" for products

The `getAvailableDate` function found in [InventoryMapper](../../blob/main/src/Mappers/InventoryMapper.php) is used to determine when a product should be expected to be brought back in-stock once the on-hand quantity is sold through.

This is the original implementation, and it lacks documentation. It is unknown if the data source (the `bestBeforeDate` field on a subset of Plentymarkets `Stock Movement` for the Plentymarkets `Variation`) is appropriate.
Additionally, the search with `VariationStockRepositoryContract` is configured to return 50 items, so it is unclear if the appropriate (most recent, still relevant) `Stock Movement` results are being considered.

## Create a dedicated Tracking Number service module 

The logic for getting Tracking Numbers is inappropriately included in [the Fetch Document modules](../../blob/main/src/Core/Api/Services/FetchDocumentService.php) and it currently exposes proprietary "Wayfair Tracking Events" instead of serving Tracking Number data to other modules. The comments in the code incorrectly describe the outputs of related functions.

This design is confusing to developers and muddles the contracts for modules in the repository. It is making high-level code dependent on low-level Wayfair implementations.

## Encrypt data placed in Plentymarkets storage

Due to the nature of the Plentymarkets storage APIs in use, the data that the plugin gets from Wayfair may be obtainable by other plugins running within the user's Plentymarkets app.
The caching of sensitive data should be reviewed in order to do it in a more secure way, such as the use of encryption.

## Reenable fetching "isCancelled" field for Purchase Orders

Due to a temporary bug in the Wayfair API, querying for Purchase Orders could fail if the "isCancelled" field was included in the fetched data.
Purchase Order queries should be updated to start fetching "isCancelled" again, so that the cancellation of a Wayfair Purchase Order may be handled in the Plentymarkets environment.

## The field "quantityOnOrder" in Inventory Updates is using incorrect data source

The Wayfair field "quantityOnOrder" for Inventory Updates is an optional indicator to Wayfair for "the amount of stock that the supplier expects to be getting into their warehouse(s) soon." The plugin in Plentymarkets is currently using the Plentymarkets field "reservedStock" to set "quantityOnOrder" but "reservedStock" is "stock that the supplier has already promised to sell to someone else." Therefore, "quantityOnOrder" is always going to be incorrect. If there is a reasonable way to determine "coming soon stock amounts" in Plentymarkets, such a value should be used for "quantityOnOrder" but otherwise the plugin should stop including "quantityOnOrder" in inventory information sent to Wayfair. 