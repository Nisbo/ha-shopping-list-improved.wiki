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

## Android Companion app downloads

Version 3.3.0 includes the export fix first provided in the 3.2.1 pre-release. Both HTML and PDF downloads keep their temporary Blob URL valid for 10 seconds so the Android app can read it asynchronously. The download starts immediately; the delay only controls cleanup. No server-side export setup is required for this fix.

## Notification channels

The card provides three independent channels. They can be enabled separately or used at the same time:

- **Standard Notify** sends through a Home Assistant `notify.*` entity, such as a Companion App or Telegram entity.
- **ntfy** uses the Home Assistant ntfy integration and supports plain text or Markdown.
- **Email** sends HTML through an SMTP notify service configured in `configuration.yaml`.

Each channel has its own automatic mode, completion switch, manual-send switch and delay. Standard Notify and ntfy also have their own output format.

### Automatic modes

| Editor choice | YAML value | Result after a list change |
| --- | --- | --- |
| Off | `off` | Do not send automatically. |
| Change only | `change` | Send only the changes collected for this notification. |
| Full list | `full` | Send the current complete list. |
| Change and full list | `change_and_full` | Send the collected changes followed by the complete list. |

The delay is configured in seconds per channel. Further changes during that time restart only that channel's countdown and are collected into the same message. A value of `0` sends immediately.

The **Also notify when completed** option includes changes that mark an item as completed. It can produce many messages while shopping.

## Manual list notification

Enable the message button with `show_message_button`. Pressing it sends the complete current list through every configured channel whose **Include when sending manually** option is enabled. The channel's automatic mode may remain **Off**.

```yaml
show_message_button: true

notify_entity: notify.mobile_app_phone
notify_include_manual: true

ntfy_entity: notify.shopping_list
ntfy_include_manual: true

notify_entity_smtp: email_notification
email_include_manual: true
```

Channels without a configured entity or service are skipped.

## Standard Notify

Example for a Home Assistant notify entity:

```yaml
notify_entity: notify.mobile_app_phone
notify_change_mode: change
notify_on_done: false
notify_include_manual: true
notify_format: plain
notify_delay: 5
```

`notify_format` accepts `plain` and `html`. Plain text removes the card's HTML formatting. Use HTML only when the selected provider supports it.

## ntfy

The official Home Assistant [ntfy integration](https://www.home-assistant.io/integrations/ntfy/) works with `ntfy.sh`, alternative public services, and private self-hosted ntfy servers. It creates a separate `notify.*` entity for every configured topic.

### Add a shopping-list topic

1. Open **Settings → Devices & services → ntfy** in Home Assistant.
2. Select **Add topic**.
3. Enter an existing topic name or generate a new one, for example `family-shopping-list`.
4. Optionally give it a readable display name such as **Shopping list**.
5. Subscribe the family devices to the same topic in the ntfy app. For a private or protected topic, use the corresponding server and account on every device.

The topic adds a notify entity such as `notify.shopping_list`. Confirm its actual entity ID on the ntfy device page, then test it under **Developer tools → Actions**.

Select that entity under **Notifications → ntfy → ntfy Notify entity**. The editor limits this field to entities from the ntfy integration.

```yaml
ntfy_entity: notify.shopping_list
ntfy_change_mode: full
ntfy_on_done: false
ntfy_include_manual: true
ntfy_format: markdown
ntfy_delay: 5
```

`ntfy_format` accepts `plain` and `markdown`. Markdown converts the card's category headings and completed-item formatting instead of sending raw HTML tags.

For a self-hosted ntfy server, the server URL and optional credentials belong to the Home Assistant ntfy integration. The Home Assistant user configured there needs permission to publish to the selected topic.

## SMTP email

For an SMTP notify platform configured in `configuration.yaml`, enter its configured service name in `notify_entity_smtp`. Use `email_notification`, for example, rather than `notify.email_notification`.

```yaml
notify_entity_smtp: email_notification
email_change_mode: change_and_full
email_on_done: false
email_include_manual: true
email_delay: 10
```

Email messages always use the card's HTML output.

## Existing notification configurations

Existing cards continue to work. These older shared settings are accepted as fallbacks until channel-specific settings are saved:

| Previous YAML key | Current effect when the newer setting is absent |
| --- | --- |
| `notify_on_change` | Enables **Change only** for Standard Notify and Email. |
| `notify_on_change_all` | Together with `notify_on_change`, selects **Change and full list**. |
| `notify_on_change_time` | Supplies the delay for Standard Notify and Email. |
| `notify_on_done` | Remains the Standard Notify completion setting and is also the Email fallback until `email_on_done` is set. |

`notify_entity`, `notify_entity_smtp`, and `notify_on_done` remain normal supported settings. They have not been renamed.

Notifications differ from [script output](List-Script-Output). Notifications create a user-facing message. Script output calls a Home Assistant script with structured variables for custom automation.
