# EAN Scanner

This page describes the EAN features in **3.2.0-BETA-11.5**.

The card can look up products from EANs entered manually, scanned with the built-in phone camera over HTTPS, or received through Home Assistant from the optional Bluetooth scanner listed below. Found products can then be added to the visible shopping list.

Related pages:

- [EAN product database](EAN-Product-Database)
- [EAN scan queue](EAN-Scan-Queue)
- [EAN script output](EAN-Script-Output)
- [ISL transfer list](EAN-Transfer)
- [EAN troubleshooting](EAN-Troubleshooting)

## Required integration and hardware

Scanner support was developed for the **Eyoyo EY-015P Mini 1D/2D Bluetooth Barcode Scanner** in BLE mode.

![Eyoyo EY-015P Mini Wireless QR Barcode Scanner](https://eyoyoscan.com/cdn/shop/products/EyoyoEY-015minipocketscanner2Dbarcodereader.1_1512x.jpg)

- Scanner: [Eyoyo EY-015P Mini Wireless QR Barcode Scanner](https://eyoyoscan.com/collections/wireless-barcode-scanner-hd/products/mini-wireless-qr-barcode-scanner-ey-015p)
- Amazon Germany: [Eyoyo EY-015P](https://www.amazon.de/dp/B0B6J1JCS6?th=1)
- Eyoyo integration: <https://github.com/lyntoo/eyoyo-ey015p-ble-ha>
- Eyoyo manuals and downloads: <https://eyoyoscan.com/pages/download>
- Home Assistant Bluetooth: <https://www.home-assistant.io/integrations/bluetooth/>
- Optional ESPHome Bluetooth proxy: <https://esphome.io/components/bluetooth_proxy/>

The scanner must operate in BLE mode. Bluetooth HID keyboard mode does not produce the Home Assistant data used by the card.

## Install the scanner integration

1. Make sure the Home Assistant Bluetooth integration is configured.
2. Install the Eyoyo integration through HACS as a custom repository or follow its manual installation instructions.
3. Restart Home Assistant.
4. Put the scanner into Bluetooth BLE mode using the configuration barcode from its manual.
5. Open **Settings → Devices & services** and add the discovered scanner.
6. Scan a product and verify that Home Assistant receives it.

An ESPHome Bluetooth proxy can provide Bluetooth coverage when Home Assistant has no local Bluetooth adapter, for example in a virtual machine.

## Find the scanner address

The most reliable method is to inspect a real scan event:

1. Open **Settings → Developer tools → Events**.
2. Listen for this event type:

   ```text
   eyoyo_barcode_scanned
   ```

3. Scan any barcode.
4. Copy `data.address` from the received event.

Example:

```yaml
event_type: eyoyo_barcode_scanned
data:
  code: "4062139025398"
  source: ble_direct
  address: AA:FC:87:59:04:38
```

## Configure the card

Scanner, product-database, and script settings are available under **Card editor → EAN Scanner**. Cross-list delivery settings are grouped separately under **Card editor → Sync / Transfer**.

Equivalent YAML example:

```yaml
type: custom:ha-shopping-list-improved
entity: todo.shopping_list
mode: shopping

ean_file: /local/ean.txt
show_ean_brand: true
show_ean_quantity: true
ean_create_chip: false
ean_remove_mode: false
ean_scanner_mac: "AA:FC:87:59:04:38"
ean_database_entity: todo.ean_database
ean_script_enabled: false
ean_script_entity: script.shopping_list_ean_handler
ean_database_suggestions: false
show_ean_database_badge: false
ean_transfer_mode: disabled
ean_transfer_entity: todo.isl_transfer_list
ean_transfer_target_entity: todo.weekly_shopping
ean_transfer_actions: both
ean_transfer_remove_behavior: one_to_one
ean_transfer_default_minimum_stock:
ean_transfer_non_ean: off
```

| Option | Default | Description |
| --- | --- | --- |
| `ean_file` | Empty | Optional local EAN text file. |
| `show_ean_brand` | `false` | Adds the brand to names generated from new lookup data when it is not already contained in the product name. |
| `show_ean_quantity` | `false` | Adds the package quantity to names generated from new lookup data. |
| `ean_create_chip` | `false` | Creates a local browser chip for a product added through Bluetooth scan, camera scan, manual EAN entry, or an EAN database suggestion when local chips are enabled globally. |
| `ean_remove_mode` | `false` | Allows a one-second long press on the Add button to activate [removal mode](#removal-mode). |
| `ean_scanner_mac` | Empty | Bluetooth address of the scanner accepted by this card. |
| `ean_database_entity` | Empty | Optional dedicated To-do entity used as a shared [EAN product database](EAN-Product-Database). Create it yourself and reserve it exclusively for EAN product records. |
| `ean_script_enabled` | `false` | Enables Home Assistant script calls during the scan workflow. |
| `ean_script_entity` | Empty | Script receiving scan status and product variables. |
| `ean_database_suggestions` | `false` | Includes final names from the EAN database in search suggestions and allows matching by original product name, brand, or EAN. |
| `show_ean_database_badge` | `false` | Shows a barcode indicator beside shopping items with matching EAN records. |
| `ean_transfer_mode` | `disabled` | Controls sending and receiving through an [ISL transfer list](EAN-Transfer). |
| `ean_transfer_entity` | Empty | Dedicated To-do entity used as the ISL transfer queue. |
| `ean_transfer_target_entity` | Empty | Target list used when sending. Ignored in receive-only and disabled modes. |
| `ean_transfer_actions` | `both` | Selects which source scan modes trigger a transfer. A transferred removal decreases the source list and adds that quantity to the target list. |
| `ean_transfer_remove_behavior` | `one_to_one` | Card-wide automatic-removal behavior: transfer 1:1, use minimum stock, or disable automatic transfer. |
| `ean_transfer_default_minimum_stock` | Empty | Optional card-wide threshold for products without their own minimum stock. |
| `ean_transfer_non_ean` | `off` | Controls minus-button transfers for items without an exact EAN database assignment. |

## Enable the card on a device

The scanner address selects the physical scanner, but scan processing must also be enabled locally:

1. Open the dashboard view containing the card.
2. Open the card's **Admin Options**.
3. Enable **Process EAN scans on this device**.

This switch is stored in the browser for the combination of card mode and list entity. Clearing browser data removes the switch and it must be enabled again. The scanner address remains in the card configuration.

## Scan routing

A scan is processed only when all of these conditions are met:

1. The card is in Shopping or Inventory mode.
2. Scan processing is enabled locally for this card.
3. The card is connected and visible in the active dashboard view.
4. `ean_scanner_mac` is configured.
5. The event address matches the configured scanner address.
6. The barcode contains 8, 12, 13, or 14 digits.

The same scanner address can be configured on cards for different lists and dashboard views. The visible card receives the scan, so changing the view changes the destination list.

Do not keep two enabled cards with the same scanner address visible at the same time. Both could process the same scan. Avoid opening the same enabled card in two simultaneously visible tabs or windows.

Different visible cards can use different scanners when each card has its own scanner address and list entity.

Inventory mode adds Stock in, Stock out, Register, and Correct workflows to the same scanner transport. See [Inventory Mode](Inventory-Mode#booking-modes). Scanner control QR codes can switch these modes without touching the dashboard.

## Ways to use EAN lookup

The same product lookup is available through three input methods:

1. Scan with the configured Bluetooth scanner.
2. Enter an EAN manually in the card's normal product-name field and add it.
3. Scan a numeric EAN with the card's built-in camera scanner.

The built-in camera scanner requires a secure HTTPS connection because browsers restrict camera access on insecure pages. This also applies when the dashboard is opened in the Home Assistant app. Manual entry does not require camera access.

## Product lookup order

The card searches for product data in this order:

1. Configured [Home Assistant EAN product database](EAN-Product-Database)
2. Configured local EAN file
3. Open Facts

The Home Assistant EAN product database is a dedicated To-do list that you create yourself and reserve exclusively for EAN product records.

The local file supports EAN-8, UPC-12, EAN-13, and GS1-14 entries. Online lookup through the universal Open Facts API is currently limited to EAN-13. It can resolve records from Open Food Facts, Open Products Facts, Open Beauty Facts, and Open Pet Food Facts, including household and cleaning products that are not food.

Open Facts names are selected in this order:

1. Product name matching the Home Assistant language
2. English product name
3. Generic product name

## Product review

When a scanned product needs review, the dialog offers:

- **Add** — add the current product.
- **Later** — defer it and continue with the remaining queue.
- **Discard** — remove only this scan from the queue.

The **Brand** and **Quantity** controls rebuild the visible product name immediately. Their initial state comes from `show_ean_brand` and `show_ean_quantity`, but changes in the dialog apply only to the current product.

If the brand is already contained in the product name, the Brand control is active but locked and the card explains why it will not be appended again.

A known product with a stored category is normally added without opening the review dialog.

The product name saved in the Home Assistant EAN database is the final shopping-list name. Brand and package quantity remain available as separate metadata, but are not appended again when that database record is used. This allows several EANs to deliberately point to the same simple name, such as `Milk`.

## Removal mode

Removal mode uses a scan to reduce or remove an item from the current shopping list:

1. Enable **Enable removal mode by long press** under **Card editor → EAN Scanner**.
2. Hold the card's **Add** button for one second.
3. The button changes to **Removal active**.
4. Scan products that should be taken from the list.

The card looks up the EAN and searches for the exact resolved product name. For a database hit, this is the final name stored in the EAN database. If the shopping-list quantity is greater than one, it is reduced by one scan quantity. At quantity one, the item is removed without an additional deletion dialog. A message is shown when no item with that exact name exists.

A normal click on **Removal active** ends removal mode. Reloading the dashboard also resets the card to normal shopping mode. The Add button must be visible to activate this feature.

Product names are intentionally matched exactly. If a shopping-list item is renamed manually, removal by EAN no longer matches it until the EAN database name is changed to the same name.

## Database suggestions and indicators

Enable `ean_database_suggestions` to add unique final names from the EAN database to normal search suggestions. Suggestions can be found by final name, original product name, brand, or stored EAN. Multiple EANs with the same final name produce one suggestion and all of their original names and brands remain searchable.

Enable `show_ean_database_badge` to show a discreet barcode indicator beside shopping-list items whose exact final name has one or more database records. Selecting it opens product details, editing, Open Facts links, and refresh controls. See [EAN product database](EAN-Product-Database#shopping-list-indicators).

## Transfer actions between lists

Resolved scans, removal scans, minus-button actions, and manually requested quantities can be routed through a persistent To-do queue. Removal actions first decrease the source list and then add the quantity actually removed to the target list. Product-specific minimum stock and transfer exceptions can be maintained in the EAN database manager.

Queued transfers are processed when the receiving card becomes visible. Consecutive additions for the same product are combined into one quantity update. Different products are deliberately applied one after another and may visibly appear in sequence. See [ISL transfer list](EAN-Transfer) for the complete configuration, removal rules, and delivery safeguards.

## Test without a scanner

An administrator can fire a test event under **Settings → Developer tools → Events**. This test uses the card's protected direct-event subscription and therefore requires an administrator account. Normal scans from the physical scanner also update its Home Assistant entity and work through the regular state-change path for non-administrator dashboard users.

Event type:

```text
eyoyo_barcode_scanned
```

Event data:

```yaml
code: "4062139025398"
source: test
address: "AA:FC:87:59:04:38"
```

Use the address configured on the card and keep the target card visible. A hidden browser tab intentionally ignores the event.

Useful negative tests:

- Change one character in `address`: the card must ignore the event.
- Remove `ean_scanner_mac`: the card must ignore the event.
- Disable local processing in Admin Options: the card must ignore the event.
- Hide or leave the dashboard view: the card must ignore the event.
