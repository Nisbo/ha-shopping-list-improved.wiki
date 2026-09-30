# Exports and Notifications

HTML and PDF exports are available in Shopping-list mode. List notifications are available in Shopping-list and Inventory mode.

## HTML export

Enable `show_export_button` to download an interactive HTML copy of the current list. The file can be used offline. When synchronization is configured, its changes can later be sent back to Home Assistant.

```yaml
show_export_button: true
external_url: https://home.example.com
longlived_token: YOUR_TOKEN
```

If `external_url` is empty, the exporter uses the address from which the dashboard was opened. Synchronization from the exported file requires a long-lived Home Assistant access token.

Treat the token as a password. Anyone who obtains it receives the permissions of the Home Assistant user that created it. Use HTTPS when the exported file connects over a network.

## PDF export

Enable `show_export_button_pdf` to download the current list as a PDF with checkboxes:

```yaml
show_export_button_pdf: true
```

The PDF is an offline document. Checking entries inside the PDF does not synchronize them with Home Assistant.

## Manual list notification

Configure a Home Assistant notify entity and enable the message button:

```yaml
show_message_button: true
notify_entity: notify.mobile_app_phone
```

The button sends the current list. The receiving notification service must support the format produced by the card.

For an SMTP notify platform configured in `configuration.yaml`, set its configured service name in `notify_entity_smtp`, for example `email_notification`, rather than `notify.email_notification`.

## Send the list with ntfy

The official Home Assistant [ntfy integration](https://www.home-assistant.io/integrations/ntfy/) works with `ntfy.sh`, alternative public services, and private self-hosted ntfy servers. It creates a separate `notify.*` entity for every configured topic, which can be selected directly in the card.

### Add a shopping-list topic

1. Open **Settings → Devices & services → ntfy** in Home Assistant.
2. Select **Add topic**.
3. Enter an existing topic name or generate a new one, for example `family-shopping-list`.
4. Optionally give it a readable display name such as **Shopping list**.
5. Subscribe the family devices to the same topic in the ntfy app. For a private or protected topic, use the corresponding server and account on every device.

The topic adds a notify entity such as `notify.shopping_list`. Confirm its actual entity ID on the ntfy device page, then test it under **Developer tools → Actions** with `notify.send_message`.

Select that entity under **Notifications → Notify entity** in the card editor and enable **Show message button**. The equivalent YAML is:

```yaml
show_message_button: true
notify_entity: notify.shopping_list
```

Pressing the message button sends the complete current list to the topic. Every device subscribed to that topic receives the same list. The card sends formatted text; it does not upload or attach the generated PDF.

For a self-hosted ntfy server, the server URL and optional credentials belong to the Home Assistant ntfy integration. The Home Assistant user configured there needs permission to publish to the selected topic.

## Automatic notifications

```yaml
notify_on_change: true
notify_on_change_all: false
notify_on_done: false
notify_on_change_time: 5
```

- `notify_on_change` sends after an item is added, edited or removed.
- `notify_on_change_all` includes the complete list instead of only the change.
- `notify_on_done` also reports completion; this may produce many messages during shopping.
- `notify_on_change_time` delays sending so several quick edits can be combined. `0` disables the delay.

For a shared family topic, consider using only the manual message button first. Automatic notifications can otherwise generate a message for every list change. If automatic messages should contain the current complete list, enable `notify_on_change_all`.

These notifications differ from [script output](List-Script-Output). Notifications create a user-facing message. Script output calls a Home Assistant script with structured variables for custom automation.
