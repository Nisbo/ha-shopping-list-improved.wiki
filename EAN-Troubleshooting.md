# EAN Troubleshooting

This page covers EAN, Inventory, and ISL transfer behavior in **3.2.0-BETA-11.5**. For general installation and display problems, see [Troubleshooting](Troubleshooting).

## A physical scanner works but a test event does not

Normal scanner operation can use the scanner entity's `state_changed` event. A manually fired `eyoyo_barcode_scanned` event does not update that entity, and the direct custom-event subscription requires an administrator account.

For a test event, verify that:

- the dashboard user is an administrator;
- the card is visible in the active browser tab;
- **Process EAN scans on this device** is enabled in Admin Options;
- the configured scanner address exactly matches `data.address`;
- the card is in Shopping or Inventory mode.

Fire an event with event type `eyoyo_barcode_scanned`; do not call a service with that name.

## A red scanner warning is shown

Local scan processing is enabled but no scanner address is configured. Enter the address under **Card editor → EAN Scanner** or disable scan processing for that browser.

To find the address, listen for `eyoyo_barcode_scanned` under **Settings → Developer tools → Events**, scan a product, and copy `data.address`.

## A product is processed twice

Check for two visible receivers:

- the same dashboard is open in two visible windows;
- two visible cards use the same scanner address;
- local processing is enabled for both cards.

Only one visible card should process a particular scanner at a time.

## A product is not found

Lookup order is:

1. Home Assistant EAN product database;
2. local EAN file;
3. Open Facts.

An Open Facts response without a product can simply mean that the EAN is unknown. The dialog offers **Try again**, **Enter manually**, **Later**, and **Discard**. Temporary online failures are not stored as permanent missing products.

## A deferred product returns later

**Later** deliberately keeps the scan in the browser queue. Use **Discard** for only that entry or **Clear** in Admin Options for the complete local queue. A dashboard reload keeps deferred scans but does not automatically reopen them.

## The EAN database contains invalid entries

The selected To-do entity contains an item whose description is not a valid EAN database record. The card ignores that item and continues to load valid products.

Use a dedicated To-do list that supports descriptions. Open **Admin Options → EAN database**, select the invalid-entry count, and inspect or delete the affected records. Do not use the same entity as the visible shopping list.

## A saved product name changes unexpectedly

The name stored in the EAN database is the final list name. Brand and package quantity remain metadata and are not appended again when that saved record is used.

Open the database manager, edit the product, and save exactly the name that should appear. Refreshing from Open Facts updates its original metadata while preserving the custom saved name and category.

## Brand cannot be toggled in the review dialog

When the product name already contains the brand, the card locks that option to prevent duplication. For example, `Pepsi Lemon Zero` is kept instead of producing `Pepsi Lemon Zero – Pepsi`.

## Removal cannot find the product

Removal uses the exact saved product name. Verify that:

- the EAN resolves successfully;
- the EAN database name matches the current list name;
- the item was not renamed independently after it was added;
- the correct source list is open;
- the selected EAN variant has stock in Inventory mode.

The card intentionally does not guess between differently named products.

## No chip is created after EAN input

Both settings must be enabled:

1. local chip creation under **Chips**;
2. **Create chips for EAN products** under **EAN Scanner**.

The EAN-specific option applies to Bluetooth scans, camera scans, manual EAN input, and EAN database suggestions.

## The script is not called

Verify the relevant script output separately:

- **Run EAN script** and a valid `script.*` entity for EAN workflow statuses;
- **Send list changes to a script** and its own valid entity for completed list changes.

Check the Home Assistant script trace and the browser console. A script error does not reverse a successful list operation.

`scan_received` normally has no product name because it is emitted before lookup. Use `product_found` or a final status when the name is required. `logbook.log` writes to **Activity**, not **Settings → System → Logs**.

## ISL transfers are not processed

Verify that:

- all participating cards use the same dedicated transfer To-do entity;
- that entity supports descriptions and is not also used as a product database or shopping list;
- the sender uses `send` or `send_receive` and has a valid target;
- the selected transfer actions include the current action;
- the receiver uses `receive` or `send_receive`;
- the receiver card's `entity` exactly matches the transfer destination;
- the receiver is visible.

Transfers wait while the receiver is closed. Consecutive additions for one product are combined; different products are intentionally written one after another so Home Assistant can confirm every change.

Records in `source_pending` have not confirmed their source removal. A `failed`, `processing`, or `completed` record is not executed as fresh work. Before manually changing an ambiguous record, inspect both the target list and the transfer list.

## A transferred item exists but is not visible

Its category may not be configured on the receiving card while dynamic categories are disabled. The transfer has still succeeded.

Use the information notice above the list to open the hidden-item details. Enable dynamic categories or edit the item and assign a configured category. When transfers may introduce new categories, enabling dynamic categories on the receiver avoids this situation.

## Correcting stock did not send anything

This is intentional. **Correct** mode and the stock-correction dialog reconcile local stock and suppress automatic ISL transfer, even when the new value is below a minimum.

When a usable transfer target is configured, use **Quantity to transfer manually (without changing stock)** in the same dialog if an item should also be sent.

## A grouped minimum behaves differently from an EAN minimum

A shared group minimum is compared with the combined stock of all variants in that group. A product-specific EAN minimum is compared with that EAN variant unless a shared group minimum exists.

Changing the shared minimum writes it to every current member. Moving or separating members can therefore require confirmation. See [Inventory Mode](Inventory-Mode#shared-minimum-stock-for-a-group).

## Undo asks how to handle the target list

The original transfer is already processing or no longer present, so the card cannot prove whether the target changed.

- **Correct stock + target list** restores local stock and queues a compensating target removal.
- **Correct stock only** restores local stock and leaves the target untouched.
- **Do not undo** leaves both lists unchanged.

The target card must have receiving enabled and become visible to apply a compensation record. Undo is available for 30 seconds after the latest local stock-in or stock-out booking and disappears after another booking, a mode change, or a reload.

## A barcode badge shows several EANs

Several database records use the same saved item name. Shopping mode represents them as one shared list quantity. Inventory mode can track the variants separately and show them as one grouped total. Open the barcode badge or the Inventory variant dialog to see the individual records.
