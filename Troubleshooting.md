# Troubleshooting

## The card is not available in the dashboard editor

Confirm that the JavaScript resource is installed and registered as a module. HACS normally registers `/hacsfiles/ha-shopping-list-improved/ha-shopping-list-improved.js`; a manual installation normally uses `/local/ha-shopping-list-improved.js`.

Open the browser console and look for a line containing the loaded Improved Shopping List Card version.

## Home Assistant still loads an older version

First confirm that the file itself was updated. Browser and Home Assistant frontend caching can retain an older JavaScript resource.

For temporary manual testing, add a changing query parameter to the configured resource URL:

```text
/local/ha-shopping-list-improved.js?test=2
```

For a HACS resource, keep the existing query string and append another parameter with `&`, for example:

```text
/hacsfiles/ha-shopping-list-improved/ha-shopping-list-improved.js?hacstag=123456789&test=2
```

This is a development/testing workaround. Normal users should update through HACS and reload the frontend rather than continually changing the URL.

## An item is present in Home Assistant but not visible in the card

Common causes are:

- `acknowledged: hide` hides completed entries.
- A To-do date filter excludes the item.
- The text field currently filters the list.
- The item uses a category unavailable on this card while dynamic categories are disabled.
- An inventory item is hidden with its completion checkbox and **Show hidden items** is off.

For unavailable categories, the card displays an information notice with a **Details** action. Enable dynamic categories or edit the item and assign a configured category.

## Raw names contain category or quantity markers

The card stores categories and quantities in the Home Assistant item name, for example:

```text
@Drinks@ Water (2)
```

This is expected. The card removes those markers only from its own display and structured script output. Another integration using the same To-do entity may show them.

## Plus/minus or quantity behavior is unexpected

Check the selected card mode. To-do mode has no quantities. In Inventory mode, grouped rows can represent several separately stored variants and therefore ask which variant should change. See [Inventory mode](Inventory-Mode).

## Camera scanning opens an empty or unusable dialog

Camera access requires a secure browser context. Use Home Assistant through HTTPS or a browser-recognized localhost connection. The Home Assistant Companion App does not remove the browser security requirement for the embedded frontend.

## A long edit dialog cannot be scrolled on a phone

Update to 3.2.0-BETA-9.6 or newer. Edit dialogs constrain their height to the visible screen and keep touch and wheel scrolling inside the dialog. In landscape orientation, reaching the top or bottom of the dialog no longer passes the gesture to the dashboard behind it.

## External text files do not load

Use the URL visible to the browser, normally `/local/name.txt` for `/config/www/name.txt`. Confirm the file can be opened directly from the same Home Assistant session. Browser access is what matters; the card does not read Home Assistant's filesystem directly.

## Notifications do not arrive

Confirm that the selected entity or SMTP service works in Home Assistant Developer Tools. Configure each channel separately under **Notifications**. Automatic sending requires a channel mode other than **Off**. Manual sending requires `show_message_button: true` and **Include when sending manually** for that channel.

Use **Plain text** when a Standard Notify provider displays HTML tags. For ntfy, select the dedicated ntfy entity and choose **Markdown** or **Plain text**. SMTP expects the configured service name such as `email_notification`, without the `notify.` prefix.

## EAN, database or transfer problem

Use the dedicated [EAN troubleshooting](EAN-Troubleshooting) page for lookup sources, scanner events, queue records, database requirements and failed ISL transfers.

## Diagnostic logging

Set `debug_mode: true` only while investigating a problem, reproduce it, and inspect the browser console. Disable it afterward because normal operation does not require the additional messages.
