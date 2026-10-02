# Admin Options

The gear button opens tools for inspecting and maintaining data used by the current card. Show or hide it with `show_admin_button`.

Set `admin_button_admin_only: true` to show the button only to users whose Home Assistant account has administrator rights. The default is `false`, so existing cards keep showing the button to every user. This setting controls the button and dialog only: configured scanner processing, EAN lookup, and queue processing continue to operate for non-administrators.

```yaml
show_admin_button: true
admin_button_admin_only: true
```

Admin Options are part of the frontend card. Hiding the button is a user-interface restriction rather than a new backend permission boundary, and several values are local to the current browser.

## Browser chips

The dialog lists chips learned in this browser. You can copy them for use in the card's `chips` configuration or delete all local chips after confirmation.

Deleting browser chips does not remove standard, global, category, or dish chips because those come from configuration or files. See [Chips and Suggestions](Chips).

## Category helpers

Two text areas help turn runtime assignments into reusable configuration:

- **Dynamic categories** can be copied with or without their current items.
- **Manually assigned items** can be copied, optionally including items already present in configured categories.

Copy the generated result into the card's category configuration only after reviewing it. These tools do not automatically rewrite dashboard YAML.

## Scanner processing on this device

**Process EAN scans on this device** enables physical scanner events for this card and browser. The setting is stored locally for the card mode and list entity.

The dialog also displays the configured scanner MAC address and warns when local processing is enabled without one. The card must remain visible, and the same scanner should not be enabled in two visible cards at once. See [EAN Scanner](EAN-Scanner#enable-the-card-on-a-device).

## EAN product database

When `ean_database_entity` is configured, Admin Options shows the number of valid products and invalid records. Selecting either count opens the database manager. From there you can search, edit, refresh, or delete products and start database fill mode.

See [EAN Product Database](EAN-Product-Database) for record format and product controls.

## EAN scan queue

The dialog shows the total number of locally queued scans and separates shopping/stock-in, database/registration, removal/stock-out, and correction operations.

- **Process** reactivates deferred entries and starts the queue.
- **Clear** removes the complete queue for this card and browser.

Use **Discard** in the product review dialog when only one entry should be removed. See [EAN Scan Queue](EAN-Scan-Queue).
