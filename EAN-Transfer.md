# ISL Transfer List

> Requires **3.2.0-BETA-6.1 or newer**.

The ISL transfer list lets one Improved Shopping List card send resolved EAN scan actions to another shopping-list card. A dedicated Home Assistant To-do list acts as a persistent queue, so the sending and receiving cards do not have to be visible at the same time.

Typical uses include:

- Scan products on one dashboard and add them to a shopping list shown on another dashboard.
- Send removal scans from an inventory-oriented card to another shopping list.
- Let one card receive external transfers while sending its own scans to a different list.

## Create the transfer list

1. Create a new Home Assistant To-do list.
2. Make sure it supports item descriptions.
3. Reserve it exclusively for ISL transfer records.
4. Do not use it as a shopping list or EAN product database.
5. Select the same entity as **ISL transfer list** on every participating card.

The standard Home Assistant Shopping List is unsuitable because it does not support the required descriptions.

## Card configuration

All options are available under **Card editor → EAN Scanner**.

```yaml
ean_transfer_mode: send_receive
ean_transfer_entity: todo.isl_transfer_list
ean_transfer_target_entity: todo.weekly_shopping
ean_transfer_actions: both
```

| Option | Default | Description |
| --- | --- | --- |
| `ean_transfer_mode` | `disabled` | `disabled`, `send`, `receive`, or `send_receive`. |
| `ean_transfer_entity` | Empty | Dedicated To-do entity used as the persistent transfer queue. |
| `ean_transfer_target_entity` | Empty | Shopping-list entity that receives scans sent by this card. Used only by `send` and `send_receive`; ignored in other modes. |
| `ean_transfer_actions` | `both` | `add`, `remove`, or `both`. Controls which scan actions are sent. |

The receiving destination does not need a separate setting. A receiving card accepts only records whose destination matches its own configured `entity`.

The source card, target shopping list, EAN database, and transfer list must use appropriate separate entities. In particular, the transfer list must not be the card's shopping-list entity or EAN database.

## Transfer modes

- **Disabled** — no transfers are sent or received.
- **Send scans** — normal add scans are written to the transfer list instead of changing the sender's shopping list. A removal scan first decreases the sender's local list and then sends the actually removed quantity as an add operation for the target list.
- **Receive scans** — transfers addressed to the card's shopping-list entity are processed when the card is visible.
- **Send and receive scans** — the card can receive transfers for its own list while sending its own scans to another target list.

Actions excluded by **Scan actions to transfer** continue to run locally. Database fill mode always remains local and never creates transfer records.

## Sending workflow

Before a transfer is created, the sending card completes normal product resolution:

1. Check its Home Assistant EAN database.
2. Check the optional local EAN file.
3. Query Open Food Facts when needed.
4. Ask for a name or category when user review is required.
5. Save the confirmed product locally when an EAN database is configured.
6. Write the resolved action and complete product snapshot to the transfer list.

Unknown or incomplete products therefore remain in the sender's local [EAN scan queue](EAN-Scan-Queue) until they are confirmed. The database fill mode is not transferred.

Each transfer contains a unique ID, timestamp, source and destination entities, source operation, destination operation, EAN, scan quantity, status, and a product snapshot containing the final name, original name, brand, package quantity, image URL, and category.

## Receiving workflow

A receiving card processes matching records in creation order while it is connected and visible.

Product priority is:

1. The receiver's own EAN database entry for that EAN.
2. The product snapshot sent with the transfer.
3. A retained failed record when neither source provides valid product data.

If the receiver already knows the EAN, its own final name and category take precedence. If the EAN is unknown, the sent snapshot is used and is automatically saved in the receiver's configured EAN database before the shopping list is changed. When no EAN database is configured, the snapshot is used only for that transfer.

A complete transferred product does not open a second review dialog on the receiving card.

A normal transferred add scan adds the target item or increases its quantity. A transferred removal scan behaves as an inventory withdrawal: the exact resolved product is first decreased or removed on the sending card. Only after that succeeds is the actually removed quantity released as `shopping_add` for the target list. If the sender has fewer items than a collected scan quantity requests, only the quantity that was actually removed is transferred. If the item does not exist on the source list, no target transfer is performed.

## Duplicate protection and confirmation

The transfer queue uses several safeguards:

- Every operation has a unique `transferId`.
- The sender reuses that ID when a locally queued scan is retried.
- A removal transfer is created as `source_pending`; the receiver ignores it until the source list was changed successfully.
- The receiver claims a released `pending` entry with a unique token and reads it back before changing the target list.
- Processed IDs are retained locally as an additional safeguard.
- After changing the target list, the receiver writes `completed` and verifies it.
- Only then is the transfer item deleted and its absence checked.

If target processing fails, the transfer remains with status `failed`. If the target was changed but completion or deletion cannot be confirmed, the record is not automatically executed again and the card displays an error. Inspect the dedicated transfer To-do list before retrying or deleting such an entry.

A frontend card and Home Assistant To-do services cannot provide a fully atomic exactly-once transaction. A browser or Home Assistant failure in the very small interval between changing the target list and saving `completed` can leave an ambiguous record. The conservative status handling avoids automatic retries in that situation, but the affected shopping list and transfer record should be checked manually.

## Visibility and multiple receivers

The receiving card must be visible to process its queue. A transfer remains stored until a matching receiver becomes active.

The claim check substantially reduces duplicate processing when the same receiver is open more than once. For the most predictable behavior, keep only one visible receiving card for a particular target list. The source scanner's local enable switch and scanner MAC still control which card initially accepts a physical scan.

## Troubleshooting

See [EAN troubleshooting](EAN-Troubleshooting#isl-transfer-list) for configuration and failed-record checks.
