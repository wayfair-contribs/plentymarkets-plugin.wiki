| Action | API Endpoint Suffix | GraphQL Mutation | GraphQL Query | Reference code | "DryRun" flag supported| Available in "Sandbox Environment"| Notes |
| -- | -- | -- | -- | -- | -- | -- | -- |
| Accept Orders | v1/graphql | [accept](https://developer.wayfair.com/docs/#accept-order-mutation) | - | [AcceptOrderService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/AcceptOrderService.php) | Yes | Yes | |
| Send ASN to Wayfair | v1/graphql | [shipment](https://developer.wayfair.com/docs/#ship-notification-mutation) | - | [ASNService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/ASNService.php) | Yes | Yes | |
| Fetch Multiple Orders from Wayfair | v1/graphql | - | _purchaseOrders_ **- deprecated - see Notes!**) | [FetchOrderService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/FetchOrderService.php) | See Notes| Yes | **Should be using [getDropshipPurchaseOrders query](https://developer.wayfair.com/docs/#dropship-order-query).** Additionally, the Supplier may need to have "sandbox" environment set up for this to work with "DryRun" |
| Fetch Order Details from Wayfair | v1/graphql | - | _purchaseOrders_ **- deprecated - see Notes!** | [PurchaseOrderService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/PurchaseOrderService.php) | See Notes| Yes | **Should be using [getDropshipPurchaseOrders query](https://developer.wayfair.com/docs/#dropship-order-query).** Additionally, the Supplier may need to have "sandbox" environment set up for this to work with "DryRun" |
| Send inventory amounts to Wayfair | v1/graphql | _save($inventory: [inventoryInput]!)_ **- deprecated - see Notes!** | - | [InventoryService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/InventoryService.php) | Yes | Yes | **Should be using [Save Inventory mutation](https://developer.wayfair.com/docs/#save-inventory-mutation).** |
| Register a Shipment | 
| Get Shipping Labels for Wayfair Shipping |
| Get Packing Slips from Wayfair |
| Get a Customs Document from Wayfair | 
| Send Logging information to Wayfair |
