# EAN Troubleshooting

> This page describes the EAN implementation in **3.2.0-BETA-4.1**.

## The scanner works in one browser but not Fully Kiosk Browser

Check the Fully Kiosk web console. A non-administrator may see warnings for direct subscriptions to `eyoyo_barcode_scanned` or `call_service` events. The card also supports the scanner integration's state-change path for normal dashboard users.

Verify that:

- Fully Kiosk Browser is current.
- The Home Assistant user can view the scanner entity and control the selected shopping list and script.
- The scanner integration updates its entity after each scan.
- The card is visible in the active dashboard view.
- Local scan processing is enabled in Admin Options on that device.
- The configured scanner address matches the event address.

## A test event says it was fired but the card does nothing

- Keep the card visible in the active browser tab.
- Enable local processing in Admin Options.
- Use the exact scanner address configured on the card.
- Make sure the card is in Shopping mode.
- Fire `eyoyo_barcode_scanned`, not an action with that name.
- Direct custom-event subscriptions can require administrator permissions. A real scanner entity update is the normal path for non-administrator dashboard users.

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

The card checks the Home Assistant EAN database, local EAN file, and then Open Food Facts. Open Food Facts can return HTTP 404 for unknown products; this is an expected lookup result.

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

Use a dedicated To-do list for the database and remove unrelated or malformed entries. The normal shopping-list entity must not also be used as the database.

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
