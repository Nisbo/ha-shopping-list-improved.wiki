# ISL Transfer List

This page describes ISL transfer in **3.2.0-BETA-11.2**.

The ISL transfer list lets one Improved Shopping List card send resolved shopping actions to another shopping-list card. A dedicated Home Assistant To-do list acts as a persistent queue, so the sending and receiving cards do not have to be visible at the same time.

Typical uses include:

- Scan products on one dashboard and add them to a shopping list shown on another dashboard.
- Send removals from an inventory-oriented list to a shopping list.
- Let one card receive transfers for its own list while sending its scans to a different list.
- Manually send a quantity from the EAN database manager without changing the local stock.

## Create the transfer list

1. Create a new Home Assistant To-do list.
2. Make sure it supports item descriptions.
3. Reserve it exclusively for ISL transfer records.
4. Do not use it as a shopping list or EAN product database.
5. Select the same entity as **ISL transfer list** on every participating card.

The standard Home Assistant Shopping List is unsuitable because it does not support the required descriptions.

## Card configuration

All options are available under **Card editor → Sync / Transfer**.

```yaml
ean_transfer_mode: send_receive
ean_transfer_entity: todo.isl_transfer_list
ean_transfer_target_entity: todo.weekly_shopping
ean_transfer_actions: both
ean_transfer_remove_behavior: one_to_one
ean_transfer_default_minimum_stock:
ean_transfer_non_ean: off
ean_transfer_grouped_as_name: false
```

| Option | Default | Description |
| --- | --- | --- |
| `ean_transfer_mode` | `disabled` | `disabled`, `send`, `receive`, or `send_receive`. |
| `ean_transfer_entity` | Empty | Dedicated To-do entity used as the persistent transfer queue. |
| `ean_transfer_target_entity` | Empty | Shopping-list entity that receives actions sent by this card. Used by `send` and `send_receive`; ignored in other modes. |
| `ean_transfer_actions` | `both` | `add`, `remove`, or `both`. Controls which scan actions are sent. |
| `ean_transfer_remove_behavior` | `one_to_one` | `one_to_one`, `minimum`, or `off`. Defines the card default for automatic removal transfers. |
| `ean_transfer_default_minimum_stock` | Empty | Optional card-wide threshold used when removal behavior is `minimum` and a product has no own threshold. |
| `ean_transfer_non_ean` | `off` | `one_to_one`, `minimum`, `ask`, or `off`. Controls removal transfers for manual inventory variants without EAN. |
| `ean_transfer_grouped_as_name` | `false` | Sends grouped inventory removals with the shared name and category instead of one variant's EAN and product data. |

Home Assistant may not visually select a missing value in every select field. The labels include the effective defaults. Saving the editor writes the selected values to the card configuration.

The receiving destination does not need a separate setting. A receiving card accepts only records whose destination exactly matches its own configured `entity`.

The source list, target shopping list, EAN database, and transfer list must use appropriate separate entities. The target may not be the source card's current list, transfer list, or EAN database.

## Transfer modes

- **Disabled** — no transfers are sent or received.
- **Send scans** — enabled scan actions are written to the transfer list. Normal add scans go to the target instead of the sender's current shopping list. A removal first changes the sender's current list and then transfers the quantity actually removed.
- **Receive scans** — matching transfers are processed when the card is connected and visible.
- **Send and receive scans** — the card receives transfers for its own list and can send its own actions to another target list.

Actions excluded by **Scan actions to transfer** continue to run locally. Database fill mode always remains local and never creates transfer records.

## Sending workflow

Before an EAN transfer is created, the sender completes normal product resolution:

1. Check its Home Assistant EAN database.
2. Check the optional local EAN file.
3. Query Open Food Facts when needed.
4. Ask for a name or category when user review is required.
5. Save the confirmed product when an EAN database is configured.
6. Write the resolved action and complete product snapshot to the transfer list.

Unknown or incomplete products therefore remain in the sender's local [EAN scan queue](EAN-Scan-Queue) until they are confirmed.

Each transfer contains a unique ID, timestamp, source and destination entities, source operation, destination operation, EAN when available, quantity, status, and a product snapshot containing final name, original name, brand, package quantity, image URL, and category.

## Removal transfers

The card supports three default behaviors for removals:

- **Transfer 1:1** — every quantity actually removed is sent to the target.
- **Minimum stock** — a removal is sent when the remaining local quantity reaches or falls below the applicable threshold.
- **No automatic transfer** — removals are local unless the EAN product has its own minimum-stock value.

Product settings in the EAN database take priority over the card default:

- A product-specific **Minimum stock** overrides the card's default behavior and threshold.
- **No automatic transfer for this product** disables automatic transfer even when the card default would send it.
- An empty product minimum uses the card default.

For the card-wide **Minimum stock** behavior, products without a product-specific minimum use `ean_transfer_default_minimum_stock`. If that field is empty, those products are not transferred automatically.

The source list is always changed first. Only the quantity actually removed is released to the target. If the source contains fewer items than requested, only the removed quantity is transferred. If no exact source item exists, nothing is sent.

Inventory stock corrections are reconciliation actions and never create an automatic ISL transfer, even when the new value is below a minimum. The correction dialog states this explicitly. If a usable target is configured, it also provides **Quantity to transfer manually (without changing stock)** as a separate action.

## Minus button and items without EAN

The normal minus button can also create removal transfers:

- With one exact product-name match in the EAN database, that EAN record is used.
- With several matching EAN records, the card asks which product should be used.
- Without a matching EAN record, `ean_transfer_non_ean` controls the manual-variant policy: 1:1, minimum stock, ask, or no transfer.

In **Inventory mode**, a manual **Without EAN** variant can now have its own minimum stock, stored with its inventory item. With `ean_transfer_non_ean: minimum`, a removal is transferred when that variant reaches or falls below its minimum. An empty variant minimum uses `ean_transfer_default_minimum_stock`; without either threshold, this policy sends nothing.

EAN variant removals use the selected EAN product and its own minimum unless the group has a shared group minimum. Plus/minus on a group still asks which variant to book, and the selected variant's stock changes independently.

### Grouped inventory items

Inventory variants with the same saved name and category can use a shared group minimum. This threshold is compared with their combined remaining stock. When it triggers, the outgoing transfer uses the shared saved name and category and omits EAN, original product name, brand, package quantity, and image. This avoids presenting one arbitrary variant as the product that must be replenished.

Enable **Always transfer grouped items by name** (`ean_transfer_grouped_as_name: true`) to use this neutral group identity for all grouped removal transfers, including 1:1 transfers. When disabled, transfers that are not caused by a shared group minimum retain the selected variant's EAN and product snapshot.

A regular Shopping-mode target combines received additions by the saved name. It does not recreate the source inventory's separate variant stocks.

## Product controls in the EAN database

Open **Admin Options → EAN database** and edit a product to access transfer-related controls:

- **Stock in this list** shows the selected EAN variant in Inventory mode, or the shared quantity matched by the saved name in Shopping mode.
- **Correct stock** changes the local quantity without creating a transfer.
- **Minimum stock** overrides the card standard for this product.
- **No automatic transfer for this product** disables automatic removal transfer.
- **Quantity to transfer manually (without deduction)** sends an amount to the configured target while leaving the local list unchanged.

Older EAN database records remain valid. Missing transfer fields use the current card defaults.

## Receiving workflow

A receiving card processes matching records after it becomes connected and visible.

Product priority is:

1. The receiver's own EAN database entry for that EAN.
2. The product snapshot sent with the transfer.

If the receiver already knows the EAN, its saved final name and category take precedence. If the EAN is unknown, the sent snapshot is used and is automatically saved in the receiver's configured EAN database before the shopping list is changed. Without a configured EAN database, the snapshot is used only for that transfer.

A complete transferred product does not open another product-review dialog. Existing active target items are increased. A matching completed target item is reactivated with the transferred quantity.

### Categories on the receiving card

Transferred products keep their resolved category. If that category is not configured on the receiving card and dynamic categories are disabled, the item is still added to the target To-do entity but is intentionally not displayed in the normal category list.

The card shows a discreet information notice with the number of hidden items and a **Details** action. The details dialog is scrollable and lets you open the item editor. Enable dynamic categories or assign one of the receiver's configured categories to make the item visible.

When transfers may introduce categories that are not already configured on the target card, enable dynamic categories on that card or plan to review this notice.

### Processing when the target card is opened

Transfers remain in the dedicated To-do queue while the target card is hidden or closed. Opening the dashboard view starts processing automatically.

- Consecutive transfers for the same product are combined into one target-list quantity update.
- Different products are applied one after another in creation order and may visibly appear in the card one by one.
- Sequential processing is intentional. Each different product requires its own confirmed Home Assistant To-do update; parallel writes could overwrite one another or change the order.
- Cleanup of the individual transfer records can continue briefly after the target quantity is already visible.

## Duplicate protection and confirmation

The transfer queue uses several safeguards:

- Every operation has a unique `transferId`.
- A locally queued scan reuses its ID when retried.
- A removal transfer starts as `source_pending`; the receiver ignores it until the source change succeeds.
- The receiver claims a released `pending` entry with a unique token and reads it back before changing the target list.
- Consecutive identical additions may share one target update, but every original transfer ID is still confirmed and cleaned up separately.
- Processed IDs are retained locally as an additional safeguard.
- After the target confirms the expected quantity, records are marked `completed`, verified, and removed.

If target processing fails, the transfer remains with status `failed`. If the target changed but completion or deletion cannot be confirmed, the record is protected from automatic execution again and the card displays an error. Inspect the target shopping list and transfer To-do list before changing or deleting such an entry.

A frontend card and Home Assistant To-do services cannot provide a fully atomic exactly-once transaction. A browser or Home Assistant failure in the very small interval between changing the target and recording completion can leave an ambiguous record. The conservative status handling reduces duplicate processing, but the affected target and transfer entry should be checked manually.

## Undoing an inventory booking

Inventory mode offers **Undo** for 30 seconds after the latest local stock-in or stock-out booking. See [Inventory Mode](Inventory-Mode#undo-the-last-booking) for the complete user workflow.

Transfer handling depends on the original record:

- A record still confirmed as `source_pending` or `pending` is removed from the transfer list before local stock is restored.
- A record that is processing, failed, completed, or no longer present is treated as uncertain because the target may already have changed.
- In an uncertain case, **Correct stock + target list** restores local stock and creates a compensation record with destination operation `shopping_remove`.
- **Correct stock only** restores local stock without changing the destination.
- **Do not undo** leaves both sides unchanged.

The compensation record is a correction generated by Undo. It is allowed even when normal scan actions are configured as **Remove only** because `ean_transfer_actions` controls new automatic scan actions, not the reversal of an earlier transfer.

The destination card needs `receive` or `send_receive` mode and must become visible to apply the compensation. The sending inventory card does not require normal add transfers to be enabled for this correction.

## Visibility and multiple receivers

The receiving card must be visible to process its queue. A transfer remains stored until a matching receiver becomes active.

The claim check substantially reduces duplicate processing when the same receiver is open more than once. For predictable behavior, keep only one visible receiving card for a particular target list. The source scanner's local enable switch and scanner MAC still control which card initially accepts a physical scan.

## Script output

The optional [List change script](List-Script-Output) is also configured under **Sync / Transfer**, independently of the transfer mode. It reports actual successful changes to this card's own list, including changes applied by an incoming transfer. Writing or deleting transfer-queue records is not a list-change event.

The existing [EAN script](EAN-Script-Output) continues to report scan and transfer workflow statuses. Both outputs can be enabled together.

## Troubleshooting

See [EAN troubleshooting](EAN-Troubleshooting#isl-transfers-are-not-processed) for configuration and failed-record checks.
