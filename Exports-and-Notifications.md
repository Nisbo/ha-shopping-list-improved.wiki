# Exports and Notifications

These features are available in Shopping-list mode.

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

These notifications differ from [script output](List-Script-Output). Notifications create a user-facing message. Script output calls a Home Assistant script with structured variables for custom automation.
