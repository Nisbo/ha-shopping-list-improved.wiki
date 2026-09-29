# List Change Script

> Requires **3.2.0-BETA-7.29 or newer**. This page reflects **3.2.0-BETA-7.29**.

The card can call a Home Assistant script after a successful addition, deletion, quantity change, or rename in its own list. This works in Shopping, Inventory, and To-do modes. It can provide formatted notifications or forward clean item data to an external system.

This is separate from the [EAN script](EAN-Script-Output). The list script does not emit scan-received, product-found, or review-dialog statuses. Both scripts can run in parallel and use different script entities.

## Setup in the GUI

1. Open **Settings → Automations & scenes → Scripts**.
2. Create a new empty script.
3. Open its three-dot menu and select **Edit in YAML**.
4. Replace the editor contents with the complete example below and save.
5. Open the card editor and expand **Sync / Transfer**.
6. Select the new script under **List changes script**.
7. Enable **Send list changes to a script**.

The script YAML starts with `alias:`. Do not add an outer script-ID key when using the GUI editor.

All script output is optional and disabled by default. A transfer queue is not required; the script works even when ISL transfer mode is disabled. Disabling script output retains the selected script entity.

Card YAML example:

```yaml
list_script_enabled: true
list_script_entity: script.shopping_list_improved_change_notifications
```

Use the entity ID actually assigned by Home Assistant.

## Events

| `status` | Meaning |
| --- | --- |
| `item_added` | A new list entry was added, or a completed shopping item was reactivated. |
| `item_removed` | A list entry was deleted. `quantity` is `0`; `previous_quantity` is its previous quantity. |
| `quantity_changed` | An existing entry's quantity changed, including inventory stock becoming zero. |
| `item_renamed` | The clean item name changed. `previous_name` contains the previous name. |

Adding more of an existing active item produces `quantity_changed`. Reducing inventory stock to zero keeps the entry and produces `quantity_changed`, not `item_removed`.

A combined rename and quantity edit can produce both corresponding events. Deleting a group or clearing completed entries reports each actual deleted entry separately. Category-only, description-only, due-date-only, sort-only, completion, and visibility changes are not included in these four events.

## Variables

| Variable | Description |
| --- | --- |
| `status` | One of the four event names above. |
| `name` | Clean item name without the card's category, quantity, sort, or recurrence markers. |
| `category` | Assigned category, or an empty string. |
| `quantity` | Current quantity; `0` for deletion. General To-do entries use `1`. |
| `previous_quantity` | Previous quantity for quantity changes, renames, and deletions. Not supplied for additions. |
| `previous_name` | Previous clean name for `item_renamed` only. |
| `list_entity` | The list entity configured on the card. |
| `mode` | `shopping`, `inventory`, or `todo`. |
| `ean` | Known EAN, or an empty string when no single EAN is available. |
| `is_ean` | Whether the entry has known EAN identity or associated EAN database records. |

Inventory variant metadata distinguishes EAN and manual variants even when they have the same name. An explicit **Without EAN** inventory variant remains manual. In Shopping mode, name-based EAN associations may refer to several product records: `is_ean` can be true while `ean` is empty because the card cannot pick one EAN. The script does not invent an EAN in that case. To-do entries do not require product data.

## Formatted notification example

This example creates a separate persistent Home Assistant notification for each event. Titles contain no icons or emoji. The notification body uses Markdown formatting.

```yaml
alias: Shopping List Improved - Change Notifications
description: Displays formatted notifications for list changes.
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
          'item_renamed': 'Item renamed'
        } %}
        {{ titles.get(status | default(''), 'Shopping List Improved') }}
      message: |-
        {% set event = status | default('') %}
        {% set item_name = name | default('Unknown item', true) %}
        {% if event == 'item_added' %}
        **{{ item_name }}** was added to the list.

        **Quantity:** {{ quantity | default(1) }}
        {% elif event == 'item_removed' %}
        **{{ item_name }}** was removed from the list.

        **Previous quantity:** {{ previous_quantity | default('Unknown') }}
        {% elif event == 'quantity_changed' %}
        The quantity of **{{ item_name }}** was updated.

        **Quantity:** {{ previous_quantity | default('?') }} → **{{ quantity | default('?') }}**
        {% elif event == 'item_renamed' %}
        An item was renamed.

        **Previous name:** {{ previous_name | default('Unknown') }}
        **New name:** {{ item_name }}
        **Quantity:** {{ quantity | default(1) }}
        {% else %}
        No list event was provided. Test this script by changing an item in the card.
        {% endif %}

        ---

        **Category:** {{ category | default('None', true) }}
        **List:** {{ list_entity | default('Not provided', true) }}
        **Mode:** {{ mode | default('Not provided', true) }}
        {% if ean | default('') %}
        **EAN:** {{ ean }}
        {% endif %}
```

Notifications appear in the Home Assistant notifications panel, not the system logs or Activity view. To test, add an item through the card, change its quantity, rename it, and delete it. A manual script run has no card event data and shows the fallback test message.

`mode: queued` lets successive calls finish in order. For a different integration, replace the notification action with the action supported by that integration. A script can handle only the events it needs by testing `status`.

## Scope and timing

- Events are emitted only after a successful list service call made by this card.
- Scanner bookings, direct EAN entries, ordinary inputs, stock controls, corrections, and incoming transfers use the same list-change reporting boundary when they change the list.
- Product-database and transfer-queue writes do not produce list events.
- Grouped inventory events describe the underlying variant, not an additional aggregate row.
- Changes made directly in Home Assistant, another app, or another card without script output enabled are not reported by this card.
- The script receives outgoing data only. It is not a bidirectional API or a background change monitor. External apps need their own Home Assistant integration or automation to write back to the list.
- A script failure does not undo a successful list change. Check the script trace or browser console when output is missing.

The script receives clean values; actual list names still contain the category and quantity markers needed by the card. See [Categories](Categories) for hiding category headers without removing stored category data.
