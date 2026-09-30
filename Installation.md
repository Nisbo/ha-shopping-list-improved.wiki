# Installation

## Requirements

- Home Assistant **2026.6.0 or newer**
- A Home Assistant To-do entity
- HACS for the recommended installation method

The original Home Assistant Shopping List can be used in Shopping-list mode. To-do lists created directly in Home Assistant support the fields needed for due dates, EAN database records, transfer queues and inventory variant metadata. Lists provided by external integrations may support fewer fields; check the relevant integration when one of these functions is unavailable.

## Install with HACS

[![Open your Home Assistant instance and open this repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Nisbo&repository=ha-shopping-list-improved&category=plugin)

Use the button above to open the repository directly in HACS, or install it manually through the HACS interface:

1. Open **HACS → Frontend**.
2. Search for **Improved Shopping List Card**.
3. Install the repository.
4. Reload the browser page when HACS asks you to do so.
5. Add a new card to a dashboard and search for **Improved Shopping List Card**.

If the repository is not listed, add it as a custom HACS frontend repository:

```text
https://github.com/Nisbo/ha-shopping-list-improved
```

HACS normally manages this JavaScript resource automatically:

```text
/hacsfiles/ha-shopping-list-improved/ha-shopping-list-improved.js
```

## Manual installation

1. Download `ha-shopping-list-improved.js` from the selected GitHub release.
2. Copy it to Home Assistant's `/config/www/` directory.
3. Open **Settings → Dashboards → Resources**.
4. Add the following resource as a **JavaScript module**:

```text
/local/ha-shopping-list-improved.js
```

5. Reload the dashboard and add the card.

## Minimal card

The visual editor creates this configuration for you. The equivalent YAML is:

```yaml
type: custom:ha-shopping-list-improved
entity: todo.einkaufsliste
mode: shopping
```

If `entity` is omitted, the card tries to find the original Home Assistant shopping list. Selecting the entity explicitly is safer when several To-do lists exist.

## Updating

Use HACS to update an HACS installation. For a manual installation, replace the JavaScript file with the one from the new release.

If Home Assistant still displays an older card version after the resource itself has been updated, see [Home Assistant still loads an older version](Troubleshooting#home-assistant-still-loads-an-older-version).
