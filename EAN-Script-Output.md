# EAN Script Output

> Requires **3.2.0-BETA-4.1 or newer**.

The card can call one Home Assistant script during the EAN workflow. The script receives a status and product information and can provide notifications, speech, sounds, logging, inventory updates, or any other Home Assistant action.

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
| `product_deferred` | The scan was moved to Later. |
| `product_discarded` | The scan was discarded. |
| `error` | An EAN database or shopping-list operation failed. |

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

Unknown product deferred for later:

```text
scan_received
product_not_found
product_deferred
```

For speech output, the most useful statuses are usually:

```text
product_added
product_quantity_increased
product_not_found
error
```

Handling only final statuses avoids several announcements for one scan.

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
| `card_id` | Internal identity based on card mode and list entity. |
| `error` | Error text for the `error` status. |

`scan_received` is intentionally emitted before product lookup. It normally contains the EAN and scanner information but no product name. Use `product_found` or a final status when the product name is required.

## Diagnostic example: notifications for every status

This GUI-ready example creates one persistent Home Assistant notification for every status. It is useful while testing, but can produce several notifications for one scan.

```yaml
alias: Einkaufsliste EAN Diagnose
description: Zeigt alle Statusmeldungen der Improved Shopping List Card
mode: queued
max: 50

sequence:
  - action: persistent_notification.create
    data:
      title: "EAN Scanner · {{ status | default('unbekannt') }}"
      message: |-
        **Status:** `{{ status | default('unbekannt') }}`

        **EAN:** `{{ ean | default('') }}`
        {% if name | default('') %}
        **Artikel:** {{ name }}
        {% endif %}
        {% if brand | default('') %}
        **Marke:** {{ brand }}
        {% endif %}
        {% if product_quantity | default('') %}
        **Produktmenge:** {{ product_quantity }}
        {% endif %}
        {% if category | default('') %}
        **Kategorie:** {{ category }}
        {% endif %}

        **Anzahl Scans:** {{ scan_quantity | default(1) }}
        **Liste:** `{{ list_entity | default('') }}`
        {% if scanner_address | default('') %}
        **Scanner:** `{{ scanner_address }}`
        {% endif %}
        {% if error | default('') %}

        **Fehler:** {{ error }}
        {% endif %}
```

Persistent notifications are shown under the notification bell in Home Assistant.

## Practical example: important notifications only

This example ignores intermediate statuses and creates notifications only for completed additions, unknown products, and errors.

```yaml
alias: Einkaufsliste EAN Meldungen
description: Meldet nur wichtige Ergebnisse eines EAN-Scans
mode: queued
max: 50

sequence:
  - condition: template
    value_template: >-
      {{ status in [
        'product_added',
        'product_quantity_increased',
        'product_not_found',
        'error'
      ] }}

  - variables:
      status_title: >-
        {% if status == 'product_added' %}
          Artikel hinzugefügt
        {% elif status == 'product_quantity_increased' %}
          Anzahl erhöht
        {% elif status == 'product_not_found' %}
          Produkt nicht gefunden
        {% else %}
          Fehler
        {% endif %}

  - action: persistent_notification.create
    data:
      title: "EAN Scanner · {{ status_title | trim }}"
      message: |-
        {% if name | default('') %}
        **Artikel:** {{ name }}
        {% endif %}
        **EAN:** `{{ ean | default('') }}`
        {% if brand | default('') %}
        **Marke:** {{ brand }}
        {% endif %}
        {% if product_quantity | default('') %}
        **Produktmenge:** {{ product_quantity }}
        {% endif %}
        {% if category | default('') %}
        **Kategorie:** {{ category }}
        {% endif %}
        **Anzahl Scans:** {{ scan_quantity | default(1) }}
        {% if error | default('') %}

        **Fehler:** {{ error }}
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
      Artikel: {{ name if name else 'noch nicht ermittelt' }}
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
          Artikel: {{ name if name else 'unbekannt' }}
```

## Optional TTS output

Replace the example entities with the TTS provider and media player available in your Home Assistant installation.

```yaml
- if:
    - condition: template
      value_template: >-
        {{ status in ['product_added', 'product_quantity_increased', 'product_not_found', 'error'] }}
  then:
    - variables:
        spoken_message: >-
          {% if status == 'product_added' %}
            {{ name }} wurde zur Einkaufsliste hinzugefügt.
          {% elif status == 'product_quantity_increased' %}
            Die Anzahl von {{ name }} wurde erhöht.
          {% elif status == 'product_not_found' %}
            Für die EAN {{ ean }} wurde kein Produkt gefunden.
          {% else %}
            Beim Verarbeiten des Barcodes ist ein Fehler aufgetreten.
          {% endif %}

    - action: tts.speak
      target:
        entity_id: tts.piper
      data:
        media_player_entity_id: media_player.kueche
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

## Where to find the output

| Output type | Location in Home Assistant |
| --- | --- |
| Persistent notification | Notification bell |
| `logbook.log` | **Activity** page, URL path `/logbook` |
| Script errors | **Settings → System → Logs** and the script trace |
| Script execution trace | Open the script and select **Traces** |

For rapid scans, keep `mode: queued`. Other script modes can discard or restart a running announcement when another status arrives.
