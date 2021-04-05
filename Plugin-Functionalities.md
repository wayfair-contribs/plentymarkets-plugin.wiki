## Introduction
This page outlines the current functionalities of the plugin, as a complement to the User Guide <sub>[EN](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide_en.md) / [DE](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide_de.md)</sub>.

## Functionality chart
| Function | Type | Frequency | Code reference |
| -- | -- | -- | -- |
| Send the full<sup>1</sup> Plentymarkets inventory<sup>2</sup> to Wayfair | **Manual<sup>3</sup>** + Scheduled | **At startup<sup>3</sup>**, then once per day | [FullInventorySyncCron](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Cron/FullInventorySyncCron.php) |
| Send recent changes<sup>4</sup> of Plentymarkets inventory<sup>2</sup> to Wayfair | Scheduled | 15 minutes | [InventorySyncCron](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Cron/InventorySyncCron.php) |
| Fetch new Wayfair orders and create corresponding Plentymarkets orders | Scheduled | 15 Minutes | [OrderImportCron](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Cron/OrderImportCron.php) |
| Accept orders for which there are Plentymarkets orders | Scheduled | 15 Minutes | [OrderAcceptCron](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Cron/OrderAcceptCron.php) |
| Register Shipment with Wayfair | Triggered | - | [ShipmentRegisterService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Services/ShipmentRegisterService.php) |
| Send Shipment Notifications (ASNs) to Wayfair | Triggered | - | [ASNService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/ASNService.php) |
| Send Tracking Numbers<sup>5</sup> to Wayfair | Triggered | - | [ASNService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/ASNService.php) |
| Put Wayfair-provided<sup>6</sup> Shipping Labels on Plentymarkets Orders | Triggered | - | [ShipmentRegisterService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Services/ShipmentRegisterService.php) |
| Put Wayfair-provided Packing Slips<sup>7</sup> on Plentymarkets Orders | Triggered | - | [CreateOrderService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Services/CreateOrderService.php) |

### Notes

**1.** The large size of the inventory necessitates segmenting the data for collection and sending rather than sending it as one payload.

**2.** The supplier controls which Plentymarkets items should be actively listed for sale on Wayfair by using the plugin's settings <sub>[EN](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide/en/initial_setup.md#5-making-items-available-for-sale-on-wayfair) / [DE](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide/de/initial_setup.md#5-artikel-auf-wayfair-zum-verkauf-anbieten)</sub>.

**3.** See [Issue #19](../../issues/119) - due to limitations when using the Plentymarkets plugin framework, **the requisite initial inventory synchronization must be performed manually by the Plentymarkets user,** via a visit to the Inventory page of the plugin's front end. <sub>[EN](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide/en/initial_setup.md#8-first-inventory-synchronization) / [DE](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide/de/initial_setup.md#8-ersten-inventar-synchronisation)</sub>.

**4.** "Inventory changes" are any of these events happening since the last time Wayfair got an update from the plugin:
* Increase in amount of inventory for Product / Variation
* Decrease in amount of inventory for Product / Variation
* New Product / Variation
* Product / Variation removed

**5.** Tracking numbers are sent to Wayfair only for orders that are "shipped on the Supplier's account." Wayfair will provide tracking numbers for the shipments Wayfair sends.

**6.** Shipping Labels are provided by Wayfair only for orders that use the "Wayfair Shipping" option. Orders that are "shipped on the Supplier's account" will not have any Wayfair-generated Shipping Labels.

**7.** Use of Packing Slips is generally not required by Wayfair. Packing Slips may not be available for all orders.