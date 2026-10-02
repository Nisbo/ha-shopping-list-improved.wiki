# List Change Script

The card can call a Home Assistant script after a successful list change made through this card. This works in Shopping, Inventory, and To-do modes and is useful for notifications or forwarding clean item data to another system.

This output is separate from the [EAN script](EAN-Script-Output). The list script reports completed list changes; the EAN script reports stages of barcode lookup, transfer, and inventory workflows. Both can run at the same time.

## Configuration

1. Create a script under **Settings → Automations & scenes → Scripts**.
2. Note its entity ID, such as `script.shopping_list_changes`.
3. Open **Card editor → Sync / Transfer**.
4. Select the script under **List changes script**.
5. Enable **Send list changes to a script**.

Equivalent card YAML:

```yaml
list_script_enabled: true
list_script_entity: script.shopping_list_changes
```

The script works without an ISL transfer list. Disabling the output keeps the selected script entity in the card configuration.

## Events

The script receives the event name in both `status` and `action`.

| Event | Meaning |
| --- | --- |
| `item_added` | A new entry was added, or a completed shopping item was reactivated. |
| `item_removed` | An entry was deleted. `quantity` is `0`; `previous_quantity` contains its old quantity. |
| `quantity_changed` | The quantity of an existing entry changed. |
| `item_renamed` | The clean item name changed. `previous_name` contains the old name. |
| `offer_only_changed` | The Shopping-list entry's **Buy only when on sale** marking changed. `previous_offer_only` contains its earlier value. |
| `inventory_corrected` | Stock was set in the Inventory correction dialog. This does not create an automatic ISL transfer. |
| `inventory_manual_transfer` | A quantity was sent manually from the correction dialog without changing local stock. |

Adding another unit of an existing item produces `quantity_changed`. Inventory stock reaching zero also produces `quantity_changed`, because the entry remains in the inventory list.

Category-only, description-only, due-date-only, completion, sorting, and visibility changes are not reported as list-change events. A combined rename and quantity edit can produce two events.

## Variables

| Variable | Description |
| --- | --- |
| `status` | Event name from the table above. |
| `action` | Same event name; EAN events may use this field for more specific context. |
| `name` | Clean name without category, quantity, sorting, or recurrence markers. |
| `category` | Assigned category, or an empty string. |
| `quantity` | Current quantity; `0` for `item_removed`. General To-do tasks use `1`. |
| `previous_quantity` | Earlier quantity when a previous item is available. |
| `previous_name` | Earlier clean name for `item_renamed`. |
| `list_entity` | Entity displayed by the card. |
| `mode` | `shopping`, `inventory`, or `todo`. |
| `ean` | Known EAN, or an empty string when there is no single EAN. |
| `is_ean` | `true` when the item has EAN identity or matching database records. |
| `offer_only` | `true` when a Shopping-list entry is marked **Buy only when on sale**; otherwise `false`. |
| `previous_offer_only` | Earlier marking for `offer_only_changed`. |
| `quantity_before` | Stock before `inventory_corrected`. |
| `quantity_after` | Stock after `inventory_corrected`. |
| `quantity_delta` | Difference between the old and new stock. |
| `transfer_quantity` | Quantity sent by `inventory_manual_transfer`. |
| `target_entity` | Destination of `inventory_manual_transfer`. |

Optional variables are omitted when they do not apply. A grouped name may match several EAN records; in that case `is_ean` can be `true` while `ean` is empty because the card does not invent one product identity.

## Notification example

Paste this into a script's **Edit in YAML** view. Replace only the alias if desired.

```yaml
alias: Shopping List Improved - List Changes
description: Shows list changes reported by the card
mode: queued
max: 50
sequence:
  - action: persistent_notification.create
    data:
      title: >-
        {% set titles = {
          'item_added': 'Item added',
          'item_removed': 'Item removed',
          'quantity_changed': 'Quantity changed',
          'item_renamed': 'Item renamed',
          'inventory_corrected': 'Inventory corrected',
          'inventory_manual_transfer': 'Inventory quantity sent'
        } %}
        {{ titles.get(status | default(''), 'Shopping List Improved') }}
      message: |-
        **Item:** {{ name | default('Unknown item', true) }}
        **Action:** `{{ status | default('unknown') }}`
        **Quantity:** {{ quantity | default('?') }}
        {% if previous_quantity is defined %}
        **Previous quantity:** {{ previous_quantity }}
        {% endif %}
        {% if previous_name is defined %}
        **Previous name:** {{ previous_name }}
        {% endif %}
        {% if quantity_before is defined %}
        **Correction:** {{ quantity_before }} → {{ quantity_after }}
        {% endif %}
        {% if transfer_quantity is defined %}
        **Transferred:** {{ transfer_quantity }} to `{{ target_entity }}`
        {% endif %}
        **Category:** {{ category | default('None', true) }}
        **List:** `{{ list_entity | default('') }}`
        **Mode:** `{{ mode | default('') }}`
        {% if ean | default('') %}
        **EAN:** `{{ ean }}`
        {% endif %}
```

Use `mode: queued` when several rapid changes must be handled in order. A manual run from the script editor has no variables from the card and therefore only tests the fallback values.

## Scope and limitations

- The script runs after a successful Home Assistant list service call made by this card.
- Direct input, quantity buttons, EAN scans, corrections, and incoming transfers use the same reporting path when they change this card's list.
- Grouped inventory changes describe the underlying variant that was changed, not a second aggregate item.
- EAN database writes and transfer-queue maintenance are not ordinary list changes.
- Changes made in another app, another card, or directly in Home Assistant are not observed by this frontend card.
- The script receives outgoing data. It is not a background listener or a bidirectional API.
- A script failure does not undo an already successful list change. Inspect the Home Assistant script trace for details.

The values sent to the script are cleaned for external use. The actual To-do summary can still contain the card's internal category and quantity markers. See [Categories](Categories#how-categories-are-stored).
