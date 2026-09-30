# EAN Script Output

The card can call one Home Assistant script while an EAN, transfer, or inventory action is processed. The script can announce scan results, create notifications, play sounds, write Activity entries, or forward data to another integration.

The [List change script](List-Script-Output) reports completed changes to the visible list. The EAN script reports the individual stages of product lookup and EAN-related workflows. Both are optional and can run in parallel.

## Configuration

1. Create a script under **Settings → Automations & scenes → Scripts**.
2. Note its entity ID.
3. Open **Card editor → EAN Scanner**.
4. Select it under **EAN script**.
5. Enable **Run EAN script**.

Equivalent card YAML:

```yaml
ean_script_enabled: true
ean_script_entity: script.shopping_list_ean_events
```

The selected entity remains saved when output is disabled. Script errors are logged but do not stop the scan queue or undo a successful list action.

## Status reference

One scan can produce several statuses in sequence.

| Status | Meaning |
| --- | --- |
| `scan_received` | A valid scan was accepted. Product lookup has not started, so `name` is normally empty. |
| `product_found` | Product data was found in the configured database, local EAN file, or Open Food Facts. |
| `product_not_found` | No product data was found and the unknown-product dialog opened. |
| `product_review_required` | The product or category review dialog opened. |
| `product_added` | A new item was added successfully. |
| `product_quantity_increased` | The quantity of an existing item was increased. |
| `database_product_saved` | A record was saved in database fill or inventory registration mode without adding stock. |
| `product_quantity_decreased` | A removal reduced the quantity. |
| `product_removed` | A removal deleted the final shopping-list item. Inventory items remain at zero and therefore normally use `product_quantity_decreased`. |
| `product_not_in_list` | The product was resolved but the source list had no matching stock. |
| `product_deferred` | The user selected **Later**. |
| `product_discarded` | The user discarded the queued scan. |
| `inventory_corrected` | Stock was set through Inventory correction mode. Automatic ISL transfer is suppressed. |
| `transfer_sent` | An ISL transfer record was created. For a manual correction-dialog send, `action` is `inventory_manual_transfer`. |
| `transfer_completed` | A receiving card applied the transfer. |
| `inventory_undo_completed` | The inventory card restored the previous local stock. |
| `transfer_undo_cancelled` | Undo removed a transfer that had not been processed. |
| `transfer_undo_sent` | Undo created a compensating target-list action. |
| `transfer_undo_completed` | A receiving card applied that compensation. |
| `error` | A lookup, list, database, transfer, correction, or Undo operation failed. |

Typical known-product flow:

```text
scan_received → product_found → product_added
```

A new product that needs confirmation usually produces:

```text
scan_received → product_found → product_review_required → product_added
```

A transferred add produces `transfer_sent` on the sender and later `transfer_completed` on the visible receiving card. Database fill ends with `database_product_saved` instead of a list addition.

## Timing and the local queue

Every accepted scan emits `scan_received` immediately. If another product dialog is open, later scans wait in the [local EAN queue](EAN-Scan-Queue). Their lookup and result statuses are emitted when that queue entry is processed.

Repeated scans of the same EAN in the same scan mode are combined. `scan_quantity` then contains the combined amount.

## Variables

The card sends a consistent variable object. Unavailable values are empty strings.

| Variable | Description |
| --- | --- |
| `status` | Current status from the table above. |
| `ean` | Barcode, if available. |
| `name` | Resolved product or saved item name. |
| `brand` | Product brand. |
| `product_quantity` | Package quantity, such as `1,25 l`. |
| `scan_quantity` | Number of units represented by this event. |
| `category` | Resolved category. |
| `image_url` | Product image URL. |
| `list_entity` | Entity displayed by the card. |
| `scanner_address` | Bluetooth address supplied by the scanner event. |
| `scanner_source` | Event source such as `ble_direct`, `sensor_state`, camera, or manual input when supplied. |
| `scan_mode` | `shopping`, `database`, `shopping_remove`, `inventory_none`, `inventory_add`, `inventory_remove`, `inventory_register`, or `inventory_correct`. |
| `card_id` | Card identity built from mode and list entity. |
| `stock_before` | Stock before a correction or Undo, otherwise empty. |
| `stock_after` | Stock after a correction or Undo, otherwise empty. |
| `original_action` | Original action associated with an Undo or received transfer. |
| `transfer_result` | Transfer or Undo result such as `completed`, `cancelled`, `unchanged`, `reversal_sent`, or `reversal_completed`. |
| `action` | Additional context, including `inventory_corrected`, `inventory_manual_transfer`, or `inventory_undo`. |
| `error` | Error text for `error`. |

`scan_received` intentionally precedes lookup and normally has no product name. Use `product_found` or a final status when a script requires the name.

## Diagnostic notification example

Paste this into a script's **Edit in YAML** view:

```yaml
alias: Shopping List Improved - EAN Events
description: Shows EAN and inventory events reported by the card
mode: queued
max: 50
sequence:
  - action: persistent_notification.create
    data:
      title: "EAN event: {{ status | default('unknown') }}"
      message: |-
        **Status:** `{{ status | default('unknown') }}`
        {% if action | default('') %}
        **Action:** `{{ action }}`
        {% endif %}
        **EAN:** `{{ ean | default('') }}`
        {% if name | default('') %}
        **Product:** {{ name }}
        {% endif %}
        {% if brand | default('') %}
        **Brand:** {{ brand }}
        {% endif %}
        {% if product_quantity | default('') %}
        **Package quantity:** {{ product_quantity }}
        {% endif %}
        {% if category | default('') %}
        **Category:** {{ category }}
        {% endif %}
        **Quantity:** {{ scan_quantity | default(1) }}
        **Mode:** `{{ scan_mode | default('') }}`
        **List:** `{{ list_entity | default('') }}`
        {% if stock_before is number and stock_after is number %}
        **Stock:** {{ stock_before }} → {{ stock_after }}
        {% endif %}
        {% if error | default('') %}
        **Error:** {{ error }}
        {% endif %}
```

Persistent notifications appear under the Home Assistant notification bell. A manual script run contains no values from the card and only tests the fallbacks.

For normal use, add a template condition so the script reacts only to the statuses you need. `mode: queued` preserves rapid events in order.

## Other output types

- `logbook.log` creates an entry on Home Assistant's **Activity** page.
- `tts.speak` can announce selected final statuses through a configured TTS and media player.
- Integration-specific actions can forward events to MQTT, webhooks, notification services, or another application.
- Script traces are available from the script editor and are the best place to diagnose a failed action.

Use `product_added` or `product_quantity_increased` when an external action should run only after the local list update succeeded. Use `database_product_saved` for database maintenance, `inventory_corrected` for deliberate stock reconciliation, and `transfer_sent` with `action: inventory_manual_transfer` for a manual send that did not change local stock.
