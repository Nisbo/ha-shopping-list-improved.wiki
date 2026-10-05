# EAN Product Database

This page describes the EAN product database in **3.2.0-BETA-11.5**.

The card can use a dedicated Home Assistant To-do list as a central product database. Learned products and category assignments are then available to every browser and device using that database.

## Create the database

1. Create a new Home Assistant To-do list.
2. Do not use the same entity as the shopping list displayed by the card.
3. Make sure the integration supports item descriptions.
4. Reserve this list exclusively for EAN product records.
5. Select it under **Card editor → EAN Scanner → To-do list used as EAN database**.

YAML example:

```yaml
ean_database_entity: todo.ean_database
```

Remove the entity from the card configuration to disable the database feature.

The standard Home Assistant Shopping List is unsuitable as an EAN database because it does not support the required item descriptions.

## Stored information

Each product is stored as one To-do item. Its description contains a JSON record with:

- Schema version
- EAN
- Product name
- Brand
- Package quantity
- Product image URL
- Assigned category
- Optional product-specific minimum stock
- Optional automatic-transfer disable flag
- Source card ID
- Source shopping-list entity
- Last update timestamp

Example:

```json
{
  "schema": 1,
  "ean": "4062139025398",
  "name": "Pepsi Lemon Zero",
  "originalName": "Pepsi Lemon Zero",
  "brand": "Pepsi",
  "quantity": "1,25 l",
  "imageUrl": "https://images.openfoodfacts.org/...",
  "category": "Getränke",
  "minimumStock": 2,
  "automaticTransferDisabled": false,
  "sourceCardId": "shopping::todo.einkaufsliste",
  "sourceEntity": "todo.einkaufsliste",
  "updatedAt": "2026-09-22T13:20:42.244Z"
}
```

The source card information is stored for reference. It does not currently restrict which card may use the product, so the database remains useful if the shopping-list entity changes.

## Learning products and categories

When a new product is found and confirmed, the card saves its product data and selected category. Future scans can reuse the stored category and normally skip the category dialog.

If the displayed product name is edited, that exact name is saved as the final shopping-list name. The original brand, package quantity, and image URL remain available separately as metadata. When a database record is used later, the card does not append its brand or package quantity again.

Different EANs may deliberately use the same final product name. For example, several brands or package sizes can all be stored as `Milk`. Scanning any of those EANs then adds or increments the same shopping-list item.

In **Shopping mode**, stock belongs to the shared list name. A barcode badge showing `2` means two EAN records are associated with that name; correcting its quantity changes the shared shopping-list quantity.

In **Inventory mode**, EAN and manual variants are tracked separately when the inventory entity supports descriptions. They can still appear as one grouped total. Correcting stock in an EAN product editor changes that EAN variant only. See [Separate variants and grouped display](Inventory-Mode#separate-variants-and-grouped-display). The EAN database itself never stores stock.

The database has priority over the local EAN file and Open Facts. A known database record therefore avoids another online product request.

## Invalid entries

The card validates database entries while loading them. Entries with unrelated text, invalid JSON, unsupported schemas, or missing required fields are ignored.

When a scan is processed, the card warns if invalid database entries were found. Other valid records remain usable.

Do not manually use this To-do list for shopping items or general tasks.

## Open the database manager

Open the card's **Admin Options**. The EAN section shows:

```text
EAN database: 10 products
```

Select the product count to open the database manager. If invalid entries exist, their count is shown as a separate red button that opens the same manager.

The manager provides:

- Live search across saved product name, original product name, brand, category, and EAN
- Sorting by product name
- Sorting by category and then product name, with category headings
- A separate **No category** group
- A list of invalid records that can be deleted

Product images are not loaded in the result list. They are loaded only after a product is opened for editing.

## Edit a product

Select a product in the database manager. You can:

- Change its final product name
- Change or remove its category
- View and correct its quantity in the current shopping list
- Configure a product-specific minimum stock
- Disable automatic transfer for that product
- Manually send a quantity to the configured ISL target without reducing local stock
- Delete the record
- Request current product data from Open Facts

EAN, original Open Facts name, brand, and package quantity are displayed as read-only information. An Open Facts refresh first shows a labeled preview containing product name, brand, package quantity, and image. **Apply and save from Open Facts** immediately updates the original name, brand, package quantity, and image while preserving the custom product name, category, and transfer settings.

**Correct stock** changes only the item quantity in the current shopping list and does not create an ISL transfer. **Send to target list** creates a transfer for the entered quantity without deducting it locally. A valid send configuration under **Sync / Transfer** is required for manual sending.

The stock-correction result is displayed immediately below the stock row, so it remains visible without scrolling to the bottom of the product editor. When entered from an item editor, stock-variant dialog, or EAN overview, **Back** returns to that originating view rather than always opening the database list.

In Inventory mode, stock correction applies to the selected EAN variant. Minimums for EAN products remain in this shared database; minimums for **Without EAN** variants are edited on their inventory items. Changing an EAN product category can affect sibling EANs sharing its name, so the card asks for confirmation when required to keep the group consistent.

The **Sync / Transfer** controls are hidden when no usable transfer list and target are configured. With valid lists but automatic removal transfer disabled, the section explains that only manual sending is available. Automatic settings appear when removal sending is active. Previously saved settings are retained.

Existing database records created by older card versions remain valid. Missing `minimumStock` and `automaticTransferDisabled` fields use the current card defaults.

The EAN itself cannot be changed. Delete the record and scan the correct EAN when the stored code is wrong.

## Shopping-list indicators

Enable **Use EAN database in search suggestions** to include unique final product names from the database in the card's normal suggestions. The suggestion search also checks original product names, brands, and complete EAN values. Several EANs deliberately mapped to the same name produce one suggestion, while the metadata of every matching record remains searchable.

With normal list filtering enabled, a visible EAN item can also be found by the original product name or brand stored for its final name. This also applies to grouped names with several EAN records.

Enable **Show EAN icon for assigned items** to display a barcode indicator beside shopping-list items with an exact final-name match. A number is shown when several EANs use that name. Selecting the indicator opens a read-only overview for all matching records. Each entry shows:

- Saved final name as its heading
- Original Open Facts product name
- EAN
- Brand
- Package quantity
- Category

The upper-right area of each product entry provides an edit action, a refresh action, and a link to the corresponding Open Facts product page. A product image appears below the actions when available. Refreshing updates original name, brand, package quantity, and image while preserving the saved final name, category, and transfer settings. The edit action opens the full product editor.

The normal item editor also displays a barcode action when its exact item name has one or more database matches. Selecting it closes the normal editor first and opens this information view. This prevents a stock change in the EAN editor from leaving another open dialog with a stale quantity.

Both options are disabled by default.

## Products received through ISL transfer

When an [ISL transfer](EAN-Transfer) reaches a card, an existing local database record has priority. If the EAN is unknown, the complete product snapshot sent by the source card is automatically stored in the receiver's configured EAN database before the target shopping list is changed.

## Minimum stock and transfer settings

Each product can override the card-wide removal behavior configured under **Sync / Transfer**:

- Leave **Minimum stock** empty to use the card standard.
- Enter a whole number from `0` upward to transfer removals when the remaining local stock reaches or falls below that value.
- Enable **No automatic transfer for this product** to suppress automatic transfer regardless of the card standard or minimum stock.

These fields affect automatic removal transfers only. Stock correction remains local, and manual sending always uses the amount entered in the product editor.

The normal Inventory-mode item editor provides a separate stock field. When a downward correction crosses an applicable minimum-stock threshold, the card asks whether one item should be sent to the target shopping list. The correction itself remains local when that question is declined. See [Inventory Mode](Inventory-Mode#editing-stock).

## Database fill mode

Fill mode lets you scan and maintain products without adding them to the shopping list:

1. Open **Admin Options**.
2. Select the EAN database product count.
3. Select **Start fill mode**.
4. Scan products or enter an EAN in the normal input field.

The database and Admin Options dialogs close, and the card displays a notice that fill mode is active.

- A new EAN is looked up and opens the product review dialog. Confirming it saves the product only to the EAN database.
- A queued unknown EAN can be retried, entered manually, deferred, or discarded through the normal queue workflow.
- A known EAN opens the editor and clearly indicates that the existing database record will be updated.
- No product is added to the shopping list while this mode is active.

Select **End fill mode** in the notice to return to normal shopping mode. Reloading the dashboard also ends fill mode because the active mode is session-only.

Queue entries remember whether they were created for normal shopping, database fill, or removal. If a database-fill scan is deferred and processed later from Admin Options, it remains a database operation and is not added to the shopping list.

## Manual editing

Product records remain normal items in the selected To-do list, but their description format must remain valid. Use the card's database manager whenever possible. Manual JSON editing is possible, but malformed records are ignored and shown as invalid entries.

## Database status

Admin Options displays the number of valid products currently loaded from the EAN database. The value counts valid records only and opens the database manager when selected. Invalid records are counted separately.
