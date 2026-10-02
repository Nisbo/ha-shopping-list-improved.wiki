# Inventory Mode

This page describes Inventory mode in **3.2.0-BETA-11.2**.

Inventory mode uses a Home Assistant To-do entity as a simple stock list. It keeps products at quantity zero, provides dedicated stock-in and stock-out controls, and can connect removals to another shopping list through the [ISL transfer list](EAN-Transfer).

Inventory mode remains a frontend card feature. The Home Assistant To-do list stores the item names and quantities; the optional [EAN product database](EAN-Product-Database) stores barcode metadata, categories, and minimum-stock settings.

## Configuration

Select **Inventory** as the card mode under **Card editor → General settings**.

```yaml
type: custom:ha-shopping-list-improved
entity: todo.inventory
mode: inventory
inventory_default_action: none
inventory_mode_timeout: 0
inventory_group_variants: true
inventory_show_product_details: true
inventory_show_category_minimum_status: true
inventory_mark_above_minimum: none
inventory_mark_at_minimum: none
inventory_mark_below_minimum: orange
inventory_mark_zero: red
```

Inventory-specific options are under **Card editor → Items**:

| Option | Default | Description |
| --- | --- | --- |
| `inventory_default_action` | `none` | Booking mode selected whenever the card loads: `none`, `add`, `remove`, `register`, or `correct`. |
| `inventory_mode_timeout` | `0` | Seconds before a temporary mode returns to the start mode. `0` disables automatic reset. |
| `inventory_group_variants` | `true` | Visually groups separately stored EAN and manual variants with the same name and category. The toolbar switch temporarily changes this view. |
| `inventory_show_product_details` | `true` | Shows original product name, brand, package quantity and full EAN below the saved name. |
| `inventory_show_category_minimum_status` | `true` | Adds the number of displayed rows/groups below their effective minimum to category headings. |
| `inventory_mark_above_minimum` | `none` | Mark stock above its minimum with `green` or use `none`. |
| `inventory_mark_at_minimum` | `none` | Mark stock equal to its minimum with `orange`, `red`, `green`, or `none`. |
| `inventory_mark_below_minimum` | `orange` | Mark stock below its minimum with `orange`, `red`, or `none`. |
| `inventory_mark_zero` | `red` | Mark zero stock with `red` or use `none`. Zero-stock marking takes priority over minimum-stock marking. |

The settings affect Inventory mode only. Shopping and general To-do cards ignore them.

`inventory_highlight_zero` remains accepted for older configurations. New configurations should use `inventory_mark_zero`.

## Booking modes

The mode bar at the top of the inventory card provides four booking modes:

- **Stock in** — scans, EAN entries, suggestions, and normal item input increase stock.
- **Stock out** — the same input methods reduce stock. Stock never becomes negative.
- **Register** — scans and EAN entries create or update the EAN product record and add a missing inventory item with stock zero. Existing stock is not changed.
- **Correct** — scans and EAN entries open a stock dialog. Enter the counted stock directly. A correction never creates an automatic ISL transfer. The dialog can optionally send a separate quantity to the configured target without changing stock and can open the normal item/EAN editor.

Select an active mode again to return to **No booking active**. When no mode is active, the Add button asks you to select a mode first.

The selected start mode is restored from `inventory_default_action` whenever the card loads or the dashboard view is opened again. A temporary mode is not retained when leaving and returning to the view.

Set `inventory_mode_timeout` to return a temporary mode to the start mode after inactivity. The remaining seconds appear in the active mode button. Every successful booking restarts the countdown. The configured start mode itself has no countdown because there is nothing to reset. Use `0` to disable the timeout.

### Scanner control codes

Open the QR-code button in the mode bar to display control codes for changing the mode without touching the dashboard:

```text
ISL:INVENTORY:ADD
ISL:INVENTORY:REMOVE
ISL:INVENTORY:REGISTER
ISL:INVENTORY:CORRECT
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
- **< minimum stock** — items strictly below their applicable minimum.
- **Show hidden items** — temporarily includes items hidden with the checkbox.
- **EAN-DB** — opens the configured EAN database manager.
- **Scan queue** — displays queued scans, quantities, modes, and timestamps and provides Process and Clear actions.

EAN variants use their product minimum from the EAN database; manual variants use the minimum stored with their inventory item. An empty individual minimum falls back to the configured card threshold. A grouped item with a shared group minimum compares its combined stock with that value. Without a shared group minimum, the filter checks the individual variants and a grouped row matches when at least one variant matches.

The scan-queue button displays the number of pending entries in parentheses when the queue is not empty.

The grouping switch changes the display only. It does not merge or delete the underlying inventory entries.

With `inventory_show_category_minimum_status: true`, a category with affected rows shows an additional note such as **2 below minimum**. The normal category number counts the rows currently displayed: a grouped `Milk` row counts once even when it contains three variants. The minimum note also counts a displayed group once. With a shared group minimum it compares combined stock and counts that physical group only once in either view. Without a shared minimum, a grouped row counts once when at least one member is below its own effective minimum; in ungrouped view those variants are counted separately. No minimum note is shown when the count is zero or the option is disabled.

## Editing stock

Open an item to change its name, category, and stock. A single variant provides a stock field with minus and plus buttons and direct numeric entry.

A grouped item instead shows **Total stock** and **Manage variant stock**. Open the variant dialog to see the original product name, brand, package quantity, and full EAN for each variant, plus a **Without EAN** entry. Each variant has its own stock controls. The minus and plus buttons are ordinary bookings and use the configured transfer rules.

The editor title distinguishes **Edit EAN item**, **Edit item**, **[GROUPED]**, and **[GROUP MEMBER]**. A grouped row uses **Edit item [GROUPED]**, including groups containing both EAN and manual variants.

For an EAN variant, **Minimum stock (optional)** is a read-only display beside **Edit EAN product**. The value comes from the shared EAN database, or from the card default when no product value is set. Clicking the display or button opens the EAN product editor. For a manual variant, edit the minimum directly in the normal editor or variant dialog. Empty means the card default, or no minimum when the card threshold is empty.

The barcode button opens the EAN information view. It closes the current editor first, preventing stale stock fields. **Back** from the EAN product editor returns to the view that opened it: the item editor, variant dialog, or EAN overview. When opened from the database manager, Back returns to the database list.

Direct stock corrections reconcile a count rather than book an ordinary removal. When a downward correction in the normal inventory editor crosses an applicable minimum threshold, the card can ask whether one item should be sent to the target list. Declining keeps the corrected stock local.

The dedicated **Correct** booking mode always suppresses automatic ISL transfer, including when the corrected value is below a minimum. Its dialog states this explicitly. **Quantity to transfer manually (without changing stock)** remains available when a usable transfer list and target are configured. Successful corrections send `inventory_corrected` to the List change script and, for an EAN scan, to the EAN script. Manual sends use `inventory_manual_transfer`.

The EAN product editor also provides **Stock in this list → Correct stock**. It corrects only that EAN variant in Inventory mode, without an automatic ISL transfer. The result appears immediately below the stock row. In Shopping mode, the correction applies to the shared list item matched by the saved name.

The separated quantity control is also available in Shopping mode, where the minimum quantity is one. Use Delete to remove a shopping-list item completely.

## Separate variants and grouped display

Separate variant tracking requires an inventory To-do entity that supports item descriptions.

Several EANs can deliberately use the same saved name, such as `Milk`. In Inventory mode they have separate stock entries. A manual **Without EAN** entry can exist alongside them.

For example:

| Variant | Stock |
| --- | --- |
| Aldi milk EAN | 1 |
| Lidl milk EAN | 2 |
| Without EAN | 3 |
| Grouped display: Milk | 6 |

The group is a visual summary of entries sharing both name and category. Scanning a known EAN changes its own stock, not the other variants. Plus/minus on a grouped row asks which variant to book; **Without EAN** is always offered. In ungrouped view, the controls book the selected variant directly. Product details show complete EAN values instead of shortened suffixes.

Hiding one variant does not hide its siblings. The hidden-item toggle controls whether hidden variants are included in the displayed view.

A group category change asks for confirmation before changing the related inventory variants and EAN records. Deleting a group also asks before deleting its separate entries. Keep the same category for variants intended to form one group; differing categories produce separate groups. The EAN editor warns about conflicting product categories and confirms changes affecting other EANs with the same saved name. A shared EAN database can also affect other cards.

Stock is stored in each inventory item's name. Its description stores the EAN identity and, for manual variants, an optional minimum:

```json
{"schema":1,"type":"isl_inventory_variant","ean":"4062139025398"}
```

```json
{"schema":1,"type":"isl_inventory_variant","ean":null,"minimumStock":2}
```

### Shared minimum stock for a group

A group containing at least two variants can have one **Group minimum stock (optional)**. It is edited on the grouped item and compared with the combined stock of every EAN and manual variant in that name/category group.

For example, three milk variants with stocks `2`, `0`, and `1` have a combined stock of `3`. With a group minimum of `2`, the group is above its minimum even though one individual variant is empty.

The same group value is stored in the inventory metadata of every current member:

```json
{"schema":1,"type":"isl_inventory_variant","ean":"4061462043048","groupMinimumStock":2}
```

- Leaving the group minimum empty uses the individual product/manual minimums and card default.
- Moving or renaming variants keeps the value consistent. If two groups with different values are combined, the card asks which value to retain.
- When fewer than two variants remain in a group, the shared value is removed and individual minimum rules apply again.
- The shared value belongs to this inventory list. It is not written to the shared EAN product database.

The EAN database stores product metadata and EAN minimums, not stock. Reusing it across shopping and inventory cards does not share their stock.

Existing inventory items without valid variant metadata are treated as manual **Without EAN** entries; the card does not guess which EAN their previous stock belonged to. Do not replace the inventory metadata with free-form descriptions.

Shopping mode still combines items by their saved name. A barcode badge showing `2` there indicates two associated product records, not separate tracked stocks. An inventory grouped total and its stock variants are a different concept.

## Minimum stock and shopping-list transfer

Inventory removals can use the [ISL transfer list](EAN-Transfer) to add the removed quantity to another shopping list.

Available policies include:

- Transfer every actual removal 1:1.
- Transfer when the remaining stock reaches or falls below a minimum.
- Use a shared group minimum based on the combined stock of grouped variants.
- Disable automatic transfer globally or for one product.
- Use 1:1, minimum stock, confirmation, or no automatic transfer for manual variants without EAN.

The source stock is changed locally. The target addition waits in the dedicated transfer To-do list until the receiving card becomes visible.

When a shared group minimum triggers a transfer, the card sends the shared item name and category without a specific EAN. The optional **Always transfer grouped items by name** setting applies the same neutral group identity to other grouped transfers as well. See [ISL transfer list](EAN-Transfer#grouped-inventory-items).

If transferred items use categories that are not configured on the receiving card and dynamic categories are disabled, the items still exist in the target To-do list but are intentionally hidden. The card displays a discreet information notice with a Details action. Enable dynamic categories or edit the affected item and assign an available category.

## Undo the last booking

After a successful stock-in or stock-out operation, the fixed status field shows the stock change and an **Undo** action for 30 seconds.

Undo is available only:

- In the card and browser tab that performed the booking.
- Until another inventory booking is performed.
- Until the booking mode changes.
- Until the card reloads.

Registration and deliberate stock corrections, including the Correct booking mode, are not included.

If the booking created a transfer:

- A transfer that is still unclaimed in the transfer list is deleted before local stock is restored.
- If the transfer is processing or is no longer present, the card cannot know with certainty whether the target has already changed. It offers **Correct stock + target list**, **Correct stock only**, and **Do not undo**.
- Correcting the target creates a `shopping_remove` compensation transfer. The receiving card applies it when visible.
- A failure to create the compensation transfer does not discard the local undo. The card reports that local stock was restored but target correction failed.

The target card needs transfer receiving enabled. It does not need Send and receive mode merely to process an undo compensation.

## Script output

Inventory operations can use both optional scripts. A correction reports `inventory_corrected` to the EAN script and List change script. A manual send reports `transfer_sent` with `action: inventory_manual_transfer` to the EAN script, and `inventory_manual_transfer` to the List change script. Undo-related EAN statuses are:

```text
inventory_undo_completed
transfer_undo_cancelled
transfer_undo_sent
transfer_undo_completed
```

See [EAN script output](EAN-Script-Output) for the complete status and variable reference.

The separate [List change script](List-Script-Output), configured under **Sync / Transfer**, reports successful adds, deletions, quantity changes, and renames. Both scripts can run in parallel. In grouped inventory view, list events refer to the actual variant entries rather than the visual total.

## Important limitations

- Inventory state is stored in a Home Assistant To-do list, not in a dedicated inventory backend.
- Keep product names and categories consistent when sharing the EAN database. Existing manual entries are not automatically reassigned to an EAN.
- Separate variant tracking requires To-do item descriptions. It is not available with the original Home Assistant Shopping List.
- The frontend card must be visible to receive scanner input and process incoming transfers.
- Different products waiting in the transfer list are processed sequentially and may visibly update one after another.
- Inventory history is limited to the temporary last-booking undo. A persistent audit history requires the planned backend integration.
