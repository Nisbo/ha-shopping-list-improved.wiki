# EAN Scanner

> Available since **3.2.0-BETA-1.0**. Some features on this page require **3.2.0-BETA-4.1 or newer**.

The card can receive barcodes from a Bluetooth scanner through Home Assistant, look up product information, and add products to the visible shopping list.

Related pages:

- [EAN product database](EAN-Product-Database)
- [EAN scan queue](EAN-Scan-Queue)
- [EAN script output](EAN-Script-Output)
- [EAN troubleshooting](EAN-Troubleshooting)

## Required integration and hardware

Scanner support was developed for the **Eyoyo EY-015P Mini 1D/2D Bluetooth Barcode Scanner** in BLE mode.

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

All scanner settings are available in the visual card editor under **EAN Scanner**.

Equivalent YAML example:

```yaml
type: custom:ha-shopping-list-improved
entity: todo.shopping_list
mode: shopping

ean_file: /local/ean.txt
show_ean_brand: true
show_ean_quantity: true
ean_create_chip: false
ean_scanner_mac: "AA:FC:87:59:04:38"
ean_database_entity: todo.ean_database
ean_script_enabled: false
ean_script_entity: script.shopping_list_ean_handler
```

| Option | Default | Description |
| --- | --- | --- |
| `ean_file` | Empty | Optional local EAN text file. |
| `show_ean_brand` | `false` | Adds the brand when it is not already contained in the product name. |
| `show_ean_quantity` | `false` | Adds the package quantity to the generated name. |
| `ean_create_chip` | `false` | Creates a local browser chip for an added scan when local chips are enabled globally. |
| `ean_scanner_mac` | Empty | Bluetooth address of the scanner accepted by this card. |
| `ean_database_entity` | Empty | Optional dedicated To-do entity used as a shared EAN product database. |
| `ean_script_enabled` | `false` | Enables Home Assistant script calls during the scan workflow. |
| `ean_script_entity` | Empty | Script receiving scan status and product variables. |

## Enable the card on a device

The scanner address selects the physical scanner, but scan processing must also be enabled locally:

1. Open the dashboard view containing the card.
2. Open the card's **Admin Options**.
3. Enable **Process EAN scans on this device**.

This switch is stored in the browser for the combination of card mode and list entity. Clearing browser data removes the switch and it must be enabled again. The scanner address remains in the card configuration.

## Scan routing

A scan is processed only when all of these conditions are met:

1. The card is in Shopping mode.
2. Scan processing is enabled locally for this card.
3. The card is connected and visible in the active dashboard view.
4. `ean_scanner_mac` is configured.
5. The event address matches the configured scanner address.
6. The barcode contains 8, 12, 13, or 14 digits.

The same scanner address can be configured on cards for different lists and dashboard views. The visible card receives the scan, so changing the view changes the destination list.

Do not keep two enabled cards with the same scanner address visible at the same time. Both could process the same scan. Avoid opening the same enabled card in two simultaneously visible tabs or windows.

Different visible cards can use different scanners when each card has its own scanner address and list entity.

## Product lookup order

The card searches for product data in this order:

1. Configured Home Assistant EAN database
2. Configured local EAN file
3. Open Food Facts

The local file supports EAN-8, UPC-12, EAN-13, and GS1-14 entries. Online lookup through Open Food Facts is currently limited to EAN-13.

Open Food Facts names are selected in this order:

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

## Test without a scanner

An administrator can fire a test event under **Settings → Developer tools → Events**.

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
