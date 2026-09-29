# EAN Script Output

> Requires **3.2.0-BETA-4.1 or newer**. Database-fill and removal statuses require **3.2.0-BETA-4.4**. Inventory Undo statuses require **3.2.0-BETA-7.16**. This page reflects **3.2.0-BETA-7.29**.

The card can call one Home Assistant script during the EAN workflow. The script receives status and product information for notifications, speech, sounds, logging, or other Home Assistant actions.

A separate [List change script](List-Script-Output) under **Sync / Transfer** reports ordinary list additions, removals, quantity changes, and renames. Both outputs can run in parallel; the EAN script remains available in shopping and inventory workflows.

Everything on this page is optional:

- Script output can remain disabled.
- The selected script remains saved while output is disabled.
- A script may handle only one status or several statuses.
- Notifications, Activity entries, TTS, sounds, and additional actions can be used independently.
- Script errors are logged by the card but do not stop the shopping list or scan queue.

## Create a script in the Home Assistant GUI

1. Open **Settings → Automations & scenes → Scripts**.
2. Create a new empty script.
3. Open the script's three-dot menu and select **Edit in YAML**.
4. Paste one of the examples below.
5. Save the script.
6. Note the generated entity ID, for example `script.einkaufsliste_ean_test`.
7. Open the shopping card editor and expand **EAN Scanner**.
8. Select the script under **EAN script**.
9. Enable **Run EAN script**.

When editing one script in the Home Assistant GUI, the YAML starts with `alias:`. Do **not** add a top-level key such as `shopping_list_ean_handler:`. That additional key is used only when editing `scripts.yaml` directly.

Card YAML example:

```yaml
ean_script_enabled: true
ean_script_entity: script.einkaufsliste_ean_test
```

## Status reference

One physical scan can generate several statuses.

| Status | Meaning |
| --- | --- |
| `scan_received` | A valid scan was accepted. Product lookup has not started, so the name is normally empty. |
| `product_found` | Product data was found in the Home Assistant database, local EAN file, or Open Food Facts. |
| `product_not_found` | No product data was found and the unknown-product dialog was opened. |
| `product_review_required` | The product/category review dialog was opened. |
| `product_added` | A new shopping-list item was added successfully. |
| `product_quantity_increased` | The item already existed and its shopping-list quantity was increased. |
| `database_product_saved` | A product was created or updated successfully in database fill mode. Nothing was added to the shopping list. |
| `product_quantity_decreased` | Removal mode found the item and reduced its shopping-list quantity. |
| `product_removed` | Removal mode removed the final remaining shopping-list item. |
| `product_not_in_list` | Removal mode found the EAN product but no shopping-list item with the exact stored name. |
| `product_deferred` | The scan was moved to Later. |
| `product_discarded` | The scan was discarded. |
| `transfer_sent` | The resolved scan was saved successfully in the ISL transfer list. |
| `transfer_completed` | A receiving card applied the transferred action to its shopping list. |
| `inventory_undo_completed` | The sending inventory card restored the previous local stock. |
| `transfer_undo_cancelled` | Undo removed the original transfer before a receiver processed it. |
| `transfer_undo_sent` | Undo sent a compensation removal because the original transfer may already have been processed. |
| `transfer_undo_completed` | A receiving card applied the compensation removal to its target list. |
| `error` | An EAN database, transfer, or shopping-list operation failed. |

Typical new-product flow:

```text
scan_received
product_found
product_review_required
product_added
```

Typical flow for a product already on the shopping list:

```text
scan_received
product_found
product_quantity_increased
```

Database fill or update:

```text
scan_received
product_found
product_review_required
database_product_saved
```

Removal with more than one item remaining:

```text
scan_received
product_found
product_quantity_decreased
```

Removal of the final item:

```text
scan_received
product_found
product_removed
```

Unknown product deferred for later:

```text
scan_received
product_not_found
product_deferred
```

Transferred add scan:

```text
scan_received
product_found
transfer_sent        # sending card
transfer_completed   # receiving card, when script output is configured there
```

Inventory removal followed by Undo while the original transfer is still waiting:

```text
product_quantity_decreased
transfer_sent
transfer_undo_cancelled
inventory_undo_completed
```

Inventory removal followed by Undo after target processing:

```text
product_quantity_decreased
transfer_sent
transfer_completed
transfer_undo_sent       # inventory card
inventory_undo_completed # inventory card
transfer_undo_completed  # target card when visible
```

For speech output, the most useful statuses are usually:

```text
product_review_required
product_added
product_quantity_increased
database_product_saved
product_quantity_decreased
product_removed
product_not_in_list
product_not_found
error
```

`product_review_required` is useful for announcing that the user must check the shopping-list card and complete the open dialog. Handling only these actionable or final statuses avoids several announcements for one scan.

## Status timing while the queue is open

Every accepted scan emits `scan_received` immediately. If a product dialog is already open, later scans are added to the queue. Their lookup and subsequent statuses are emitted only when the card starts processing that queue entry. Repeated scans of the same EAN are combined and increase `scan_quantity`.

Example:

```text
Scan Pepsi       → scan_received → product_found → product_review_required
Scan Coca-Cola   → scan_received → waits in the queue
Confirm Pepsi    → product_added
Process Coca-Cola → product_found → ...
```

## Variables

The card always sends the same variable names. Values that are not available at the current stage are empty strings.

| Variable | Description |
| --- | --- |
| `status` | Current status from the table above. |
| `ean` | Scanned barcode. |
| `name` | Product name when already known. |
| `brand` | Product brand when available. |
| `product_quantity` | Package quantity such as `1,25 l`. |
| `scan_quantity` | Number of times the EAN is currently being processed. |
| `category` | Selected or learned category when available. |
| `image_url` | Product image URL when available. |
| `list_entity` | Shopping-list entity used by the card. |
| `scanner_address` | Bluetooth address received with the scan. |
| `scanner_source` | Scanner source such as `ble_direct` or `sensor_state`. |
| `scan_mode` | Mode assigned when the scan entered the queue, including shopping, database, removal, and inventory modes. |
| `card_id` | Internal identity based on card mode and list entity. |
| `stock_before` | Stock before an Undo operation, otherwise empty. |
| `stock_after` | Stock after an Undo operation, otherwise empty. |
| `original_action` | Original booking or transfer action associated with an Undo. |
| `transfer_result` | Undo transfer result such as `none`, `cancelled`, `unchanged`, `reversal_sent`, or `reversal_completed`. |
| `action` | Additional error context; `inventory_undo` identifies an Undo error. |
| `error` | Error text for the `error` status. |

`scan_received` is intentionally emitted before product lookup. It normally contains the EAN and scanner information but no product name. Use `product_found` or a final status when the product name is required.

## Diagnostic example: notifications for every status

This GUI-ready example creates one persistent Home Assistant notification for every status. It is useful while testing, but can produce several notifications for one scan.

```yaml
alias: Shopping List EAN Diagnostics
description: Shows all status messages from Improved Shopping List Card
mode: queued
max: 50

sequence:
  - action: persistent_notification.create
    data:
      title: "EAN Scanner · {{ status | default('unknown') }}"
      message: |-
        **Status:** `{{ status | default('unknown') }}`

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

        **Scan quantity:** {{ scan_quantity | default(1) }}
        **List:** `{{ list_entity | default('') }}`
        {% if scanner_address | default('') %}
        **Scanner:** `{{ scanner_address }}`
        {% endif %}
        {% if error | default('') %}

        **Error:** {{ error }}
        {% endif %}
```

Persistent notifications are shown under the notification bell in Home Assistant.

## Practical example: important notifications only

This example ignores informational intermediate statuses and creates notifications only when an action is required or a final result is available.

```yaml
alias: Shopping List EAN Notifications
description: Reports actionable and final EAN scan results
mode: queued
max: 50

sequence:
  - condition: template
    value_template: >-
      {{ status in [
        'product_added',
        'product_quantity_increased',
        'database_product_saved',
        'product_quantity_decreased',
        'product_removed',
        'product_not_in_list',
        'product_review_required',
        'product_not_found',
        'error'
      ] }}

  - variables:
      status_title: >-
        {% if status == 'product_added' %}
          Product added
        {% elif status == 'product_quantity_increased' %}
          Quantity increased
        {% elif status == 'database_product_saved' %}
          Database product saved
        {% elif status == 'product_quantity_decreased' %}
          Quantity decreased
        {% elif status == 'product_removed' %}
          Product removed
        {% elif status == 'product_not_in_list' %}
          Product not in list
        {% elif status == 'product_review_required' %}
          Product review required
        {% elif status == 'product_not_found' %}
          Product not found
        {% else %}
          Error
        {% endif %}

  - action: persistent_notification.create
    data:
      title: "EAN Scanner · {{ status_title | trim }}"
      message: |-
        {% if name | default('') %}
        **Product:** {{ name }}
        {% endif %}
        **EAN:** `{{ ean | default('') }}`
        {% if brand | default('') %}
        **Brand:** {{ brand }}
        {% endif %}
        {% if product_quantity | default('') %}
        **Package quantity:** {{ product_quantity }}
        {% endif %}
        {% if category | default('') %}
        **Category:** {{ category }}
        {% endif %}
        **Scan quantity:** {{ scan_quantity | default(1) }}
        **Scan mode:** `{{ scan_mode | default('shopping') }}`
        {% if error | default('') %}

        **Error:** {{ error }}
        {% endif %}
```

## Optional Activity entry

`logbook.log` creates a custom entry under **Activity** in Home Assistant. It does not write to **Settings → System → Logs**.

Add this action to a script if Activity entries are useful:

```yaml
- action: logbook.log
  data:
    name: EAN Scanner
    message: >-
      Status: {{ status }},
      EAN: {{ ean }},
      Product: {{ name if name else 'not determined yet' }}
```

If `scan_received` should not be logged, wrap it in a condition:

```yaml
- if:
    - condition: template
      value_template: "{{ status != 'scan_received' }}"
  then:
    - action: logbook.log
      data:
        name: EAN Scanner
        message: >-
          Status: {{ status }},
          EAN: {{ ean }},
          Product: {{ name if name else 'unknown' }}
```

## Optional TTS output

Replace the example entities with the TTS provider and media player available in your Home Assistant installation.

```yaml
- if:
    - condition: template
      value_template: >-
        {{ status in ['product_added', 'product_quantity_increased', 'product_review_required', 'product_not_found', 'error'] }}
  then:
    - variables:
        spoken_message: >-
          {% if status == 'product_added' %}
            {{ name }} was added to the shopping list.
          {% elif status == 'product_quantity_increased' %}
            The quantity of {{ name }} was increased.
          {% elif status == 'product_review_required' %}
            Product review required. Please check the shopping list card.
          {% elif status == 'product_not_found' %}
            No product was found for EAN {{ ean }}. Please check the shopping list card.
          {% else %}
            An error occurred while processing the barcode.
          {% endif %}

    - action: tts.speak
      target:
        entity_id: tts.piper
      data:
        media_player_entity_id: media_player.kitchen
        message: "{{ spoken_message | trim }}"
```

Alexa integrations provide their own Speak or Announce actions. Replace the `tts.speak` action with the action exposed by the installed Alexa integration.

## Use the script for inventory or other actions

The selected script is not limited to feedback. It can use the same variables to:

- Add or update an item in another To-do list
- Update counters, text helpers, or template entities
- Call an inventory service
- Start another script or automation
- Send data to MQTT, a webhook, or another integration

Use `product_added` when an action should run only after the shopping-list operation succeeded. Use `product_found` when the product should be processed before the user confirms it.

Use `database_product_saved` for actions that should run only after database maintenance succeeds. Use `product_quantity_decreased` and `product_removed` for inventory or removal feedback. `product_not_in_list` is useful for a warning when the scanned product cannot be removed from the current shopping list.

Use `inventory_undo_completed` for confirmation that local stock was restored. `transfer_undo_cancelled`, `transfer_undo_sent`, and `transfer_undo_completed` distinguish the three transfer stages of an Undo operation. A script may ignore all of them when no Undo notification is required.

## Where to find the output

| Output type | Location in Home Assistant |
| --- | --- |
| Persistent notification | Notification bell |
| `logbook.log` | **Activity** page, URL path `/logbook` |
| Script errors | **Settings → System → Logs** and the script trace |
| Script execution trace | Open the script and select **Traces** |

For rapid scans, keep `mode: queued`. Other script modes can discard or restart a running announcement when another status arrives.
