# Inventory Mode

> Requires **3.2.0-BETA-7.0 or newer**. This page reflects **3.2.0-BETA-7.16**.

Inventory mode uses a Home Assistant To-do entity as a simple stock list. It keeps products at quantity zero, provides dedicated stock-in and stock-out controls, and can connect removals to another shopping list through the [ISL transfer list](EAN-Transfer).

Inventory mode remains a frontend card feature. The Home Assistant To-do list stores the item names and quantities; the optional [EAN product database](EAN-Product-Database) stores barcode metadata, categories, and minimum-stock settings.

## Configuration

Select **Inventory** as the card mode under **Card editor → General settings**.

```yaml
type: custom:ha-shopping-list-improved
entity: todo.inventory
mode: inventory
inventory_default_action: none
inventory_highlight_zero: true
```

Inventory-specific options are under **Card editor → Items**:

| Option | Default | Description |
| --- | --- | --- |
| `inventory_default_action` | `none` | Booking mode selected whenever the card loads: `none`, `add`, `remove`, or `register`. |
| `inventory_highlight_zero` | `true` | Marks zero-stock items with red quantity text and a narrow red border. |

The settings affect Inventory mode only. Shopping and general To-do cards ignore them.

## Booking modes

The mode bar at the top of the inventory card provides three booking modes:

- **Stock in** — scans, EAN entries, suggestions, and normal item input increase stock.
- **Stock out** — the same input methods reduce stock. Stock never becomes negative.
- **Register** — scans and EAN entries create or update the EAN product record and add a missing inventory item with stock zero. Existing stock is not changed.

Select an active mode again to return to **No booking active**. When no mode is active, the Add button asks you to select a mode first.

The selected start mode is restored from `inventory_default_action` whenever the card loads. A reload does not preserve a temporary mode selected during the previous session.

### Scanner control codes

Open the QR-code button in the mode bar to display control codes for changing the mode without touching the dashboard:

```text
ISL:INVENTORY:ADD
ISL:INVENTORY:REMOVE
ISL:INVENTORY:REGISTER
```

Scan one of these codes with the scanner configured for the card. The card must be visible and locally enabled for scanner processing, just like a product scan.

## Stock representation

Stock is stored in the normal item name using the card's configured quantity position. Inventory mode always writes the quantity, including zero:

```text
Mustard (0)
3× Milk
```

Items remain in the Home Assistant To-do list at stock zero. The card does not automatically delete or complete them.

The completion checkbox is used to hide an inventory item. Use the eye button in the inventory toolbar to show hidden items and restore them.

Inventory mode hides the normal **Clear completed** action because hidden inventory records must not be removed accidentally.

## Filters and shortcuts

The inventory toolbar provides:

- **All** — all visible inventory items.
- **Stock 0** — items with no stock.
- **Stock 0–1** — items with zero or one unit.
- **≤ minimum stock** — items at or below their applicable product or card minimum.
- **Show hidden items** — temporarily includes items hidden with the checkbox.
- **EAN-DB** — opens the configured EAN database manager.
- **Scan queue** — displays queued scans, quantities, modes, and timestamps and provides Process and Clear actions.

The minimum-stock filter uses product-specific values from the EAN database when present and otherwise the configured card default.

## Editing stock

Open the normal item editor to change the item name, category, and stock in one place. The stock field has dedicated minus and plus buttons and also accepts a whole number from zero upward.

An item with an exact EAN database name match shows a barcode button in the editor. The number beside it is the count of matching EAN records. Selecting it closes the item editor first and then opens the EAN information view, preventing two editors from showing different stock values.

The same separated quantity control is available in Shopping mode, where the minimum quantity is one. Use Delete to remove a shopping-list item completely.

The EAN database product editor also provides **Stock in this list → Correct stock**. Its result message appears directly below the stock row. This correction changes local stock without automatically creating a normal 1:1 transfer.

When a correction in the normal inventory item editor crosses a configured minimum-stock threshold, the card asks whether one item should be sent to the configured target list. Declining keeps the correction local.

## Multiple EANs with one product name

Several EAN records may deliberately use the same final product name. The card then shows one inventory item and one combined stock value for that name.

For example, if two milk EANs are both saved as `Milk`, the badge may show a barcode with `2`. Scanning either EAN changes the same `Milk` stock. A manual stock correction therefore applies to both EAN assignments together; there are not two separate hidden stock values.

Use the barcode information view to inspect each assigned EAN and its original name, brand, package quantity, category, image, and Open Food Facts link.

## Minimum stock and shopping-list transfer

Inventory removals can use the [ISL transfer list](EAN-Transfer) to add the removed quantity to another shopping list.

Available policies include:

- Transfer every actual removal 1:1.
- Transfer when the remaining stock reaches or falls below a minimum.
- Disable automatic transfer globally or for one product.
- Ask or transfer 1:1 for items without an EAN assignment.

The source stock is changed locally. The target addition waits in the dedicated transfer To-do list until the receiving card becomes visible.

If transferred items use categories that are not configured on the receiving card and dynamic categories are disabled, the items still exist in the target To-do list but are intentionally hidden. The card displays a discreet information notice with a Details action. Enable dynamic categories or edit the affected item and assign an available category.

## Undo the last booking

After a successful stock-in or stock-out operation, the fixed status field shows the stock change and an **Undo** action for 30 seconds.

Undo is available only:

- In the card and browser tab that performed the booking.
- Until another inventory booking is performed.
- Until the booking mode changes.
- Until the card reloads.

Registration and deliberate stock corrections from an editor are not included.

If the booking created a transfer:

- A transfer that is still unclaimed in the transfer list is deleted before local stock is restored.
- If the transfer is processing or is no longer present, the card cannot know with certainty whether the target has already changed. It offers **Correct stock + target list**, **Correct stock only**, and **Do not undo**.
- Correcting the target creates a `shopping_remove` compensation transfer. The receiving card applies it when visible.
- A failure to create the compensation transfer does not discard the local undo. The card reports that local stock was restored but target correction failed.

The target card needs transfer receiving enabled. It does not need Send and receive mode merely to process an undo compensation.

## Script output

Undo operations use the optional EAN script configured on the card. Relevant statuses are:

```text
inventory_undo_completed
transfer_undo_cancelled
transfer_undo_sent
transfer_undo_completed
```

See [EAN script output](EAN-Script-Output) for the complete status and variable reference.

## Important limitations

- Inventory state is stored in a Home Assistant To-do list, not in a dedicated inventory backend.
- Product matching uses the exact final product name. Renaming only the list item can break its EAN association.
- The frontend card must be visible to receive scanner input and process incoming transfers.
- Different products waiting in the transfer list are processed sequentially and may visibly update one after another.
- Inventory history is limited to the temporary last-booking undo. A persistent audit history requires the planned backend integration.
