# EAN Troubleshooting

> This page describes the EAN and inventory implementation in **3.2.0-BETA-7.16**.

## A real scanner works but a manually fired test event does not

Normal scanner operation for non-administrator users uses the Home Assistant `state_changed` event from the scanner entity. A manually fired `eyoyo_barcode_scanned` test event does not update that entity. The card's direct custom-event subscription is protected by Home Assistant and is therefore available only to administrator users.

Verify that:

- The test is performed with an administrator account.
- The card is visible in the active dashboard view.
- Local scan processing is enabled in Admin Options on that device.
- The configured scanner address matches the event address.

The optional admin-only `call_service` subscription is unrelated to scanner transport. It lets the card refresh sooner when the selected To-do entity is changed through Home Assistant service calls. Normal list display, list actions, physical scanner operation, and non-administrator use do not depend on it.

## A test event says it was fired but the card does nothing

- Keep the card visible in the active browser tab.
- Enable local processing in Admin Options.
- Use the exact scanner address configured on the card.
- Make sure the card is in Shopping mode.
- Fire `eyoyo_barcode_scanned`, not an action with that name.
- The direct custom-event test requires administrator permissions. A real scanner entity update is the normal path for non-administrator dashboard users.

## The card shows a red scanner warning

Local scan processing is enabled but `ean_scanner_mac` is missing. Configure the scanner address in the card editor or YAML and save the card again.

## Find the scanner address

Listen to `eyoyo_barcode_scanned` under **Settings → Developer tools → Events**, scan a product, and copy `data.address`.

The address is not necessarily displayed as an attribute in the normal device or entity dialog.

## The same product is added twice

Check for multiple visible receivers:

- The same dashboard may be open in two visible windows.
- Two visible cards may have the same scanner address.
- Scan processing may be enabled for both cards.

Only one visible card should process a particular scanner address at a time.

## A product is not found

The card checks the configured [Home Assistant EAN product database](EAN-Product-Database), local EAN file, and then Open Food Facts. The Home Assistant database is a dedicated To-do list that you create and reserve for EAN product records. Open Food Facts can return HTTP 404 for unknown products; this is an expected lookup result.

The unknown-product dialog provides:

- **Try again**
- **Enter manually**
- **Later**
- **Discard**

Temporary Open Food Facts failures are not cached as permanent missing products.

## A deferred product keeps returning

Selecting **Later** intentionally keeps the scan in the local queue. Use **Discard** to remove only that product, or use **Clear** in Admin Options to delete the complete queue.

Refreshing the dashboard does not automatically reopen deferred products. Use **Process** in Admin Options when they should be reviewed again.

## The EAN database reports invalid entries

The selected To-do list contains one or more entries whose descriptions are not valid EAN database JSON records. These entries are ignored.

Use a dedicated [Home Assistant EAN product database](EAN-Product-Database) and remove unrelated or malformed entries. The normal shopping-list entity must not also be used as the database.

Open **Admin Options** and select the red invalid-entry count to inspect and delete invalid records.

## A stored product gets brand or quantity appended again

Since **3.2.0-BETA-4.5**, the product name stored in the EAN database is treated as the final shopping-list name. Brand and package quantity remain metadata and are not appended again for database records.

Open **Admin Options → EAN database**, select the product, and save the exact name that should appear in the shopping list.

## Removal mode cannot find a product

Removal mode deliberately searches for the exact product name returned by EAN lookup. For a database hit, this is the final name stored in the EAN database. Check that:

- The EAN can be resolved by the configured EAN database, local EAN file, or Open Food Facts.
- The resolved product name exactly matches the shopping-list item name.
- The shopping-list item was not renamed after being added.
- The correct shopping-list card is currently visible.

Brand and package quantity metadata are not alternative names. The card does not guess which differently named item should be removed.

## The list stays filtered after a removal scan

Update to **3.2.0-BETA-4.6 or newer**. The card clears the temporary EAN filter and immediately renders the full list again after processing a removal.

## Brand is locked in the product dialog

If Open Food Facts returns a product name such as `Pepsi Lemon Zero` and the brand `Pepsi`, the brand is already present in the name. The Brand control is active but locked because appending it would produce a duplicate.

## No local chip is created

Both conditions must be true:

1. Local chips are enabled globally.
2. **Create chips for scanned products** (`ean_create_chip`) is enabled under EAN Scanner.

The EAN-specific option is disabled by default.

## The configured script is not called

Verify that:

- **Run EAN script** is enabled.
- A valid `script.*` entity is selected.
- The dashboard user has permission to run that script.
- The script still exists under **Settings → Automations & scenes → Scripts**.
- The script trace does not show a YAML or action error.

The card logs script-call failures in the browser console without stopping scan processing.

## `scan_received` has no product name

This is expected. `scan_received` is emitted before product lookup. Use `product_found`, `product_added`, or `product_quantity_increased` when the product name is required.

## `logbook.log` does not appear in System Logs

`logbook.log` writes to **Activity**, not **Settings → System → Logs**. Open the Activity page or `/logbook`.

Use persistent notifications during testing when highly visible output is preferred.


## ISL transfer list

If scans are not transferred, verify that:

- Every participating card uses the same dedicated `ean_transfer_entity`.
- The transfer entity is a To-do list that supports descriptions.
- It is not also used as a shopping list or EAN database.
- A sender has `ean_transfer_mode: send` or `send_receive`.
- A sender has a valid `ean_transfer_target_entity` different from its own shopping list.
- `ean_transfer_actions` includes the current add or removal action.
- A receiver has `ean_transfer_mode: receive` or `send_receive`.
- The receiver card's own `entity` exactly matches the transfer destination.
- The receiving card is visible.

When a receiver is opened with several waiting entries, consecutive transfers for the same product are combined into one quantity change. Different products are intentionally processed one after another and can appear visibly in sequence. This prevents parallel Home Assistant To-do writes from overwriting one another.

If a matching target item is completed, receiving an addition reactivates it. If the item is active, its current quantity is increased.

Entries with `source_pending`, `failed`, `processing`, or `completed` in their JSON description are deliberately not executed as new pending work. `source_pending` means the removal transfer has not yet confirmed the local source-list change. Check the target shopping list before changing or deleting an ambiguous record. A completed record that remains in the queue means the target action succeeded but deletion could not be confirmed.

The transfer list is persistent, but its processing is still performed by a visible frontend card. It does not replace a backend integration.

## A transferred item exists in Home Assistant but is not visible

The item may use a category that is not configured on the receiving card while dynamic categories are disabled. The card intentionally keeps such items out of the visible category list and displays an information notice above the list.

Select **Details** in that notice to inspect the hidden items. Enable dynamic categories or edit an affected item and assign a category configured on the receiving card.

The transfer has still succeeded. Do not send it again merely because the item is hidden.

## Undo asks how to handle the target list

This appears when the original transfer is already processing or no longer exists in the transfer To-do list. The card cannot prove whether the target list has already changed.

- **Correct stock + target list** restores local stock and queues a compensation removal for the target.
- **Correct stock only** restores local stock and leaves the target unchanged.
- **Do not undo** changes neither list.

The target card must have receiving enabled and become visible before a compensation transfer can be processed. If target correction fails, the local stock restoration remains in place and the card reports the partial result.

## The Undo action disappeared

Undo is deliberately temporary and local to the current card instance. It disappears after 30 seconds, another inventory booking, a booking-mode change, or a card reload. Registration and deliberate stock corrections are not offered as last-booking Undo actions.

## A barcode badge shows more than one EAN

Several EAN database records use the same final product name. They intentionally share one shopping-list or inventory item and therefore one combined quantity. Changing that item's stock affects every EAN assignment with the same final name.
