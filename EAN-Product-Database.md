# EAN Product Database

> Requires **3.2.0-BETA-2.1 or newer**. Script output described on related pages requires **3.2.0-BETA-4.1 or newer**.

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
- Source card ID
- Source shopping-list entity
- Last update timestamp

Example:

```json
{
  "schema": 1,
  "ean": "4062139025398",
  "name": "Pepsi Lemon Zero",
  "brand": "Pepsi",
  "quantity": "1,25 l",
  "imageUrl": "https://images.openfoodfacts.org/...",
  "category": "Getränke",
  "sourceCardId": "shopping::todo.einkaufsliste",
  "sourceEntity": "todo.einkaufsliste",
  "updatedAt": "2026-09-22T13:20:42.244Z"
}
```

The source card information is stored for reference. It does not currently restrict which card may use the product, so the database remains useful if the shopping-list entity changes.

## Learning products and categories

When a new product is found and confirmed, the card saves its product data and selected category. Future scans can reuse the stored category and normally skip the category dialog.

If the displayed product name is edited, the custom base name is saved while the original brand, package quantity, and image URL remain available separately.

The database has priority over the local EAN file and Open Food Facts. A known database record therefore avoids another online product request.

## Invalid entries

The card validates database entries while loading them. Entries with unrelated text, invalid JSON, unsupported schemas, or missing required fields are ignored.

When a scan is processed, the card warns if invalid database entries were found. Other valid records remain usable.

Do not manually use this To-do list for shopping items or general tasks.

## Editing or removing a product

Product records are normal items in the selected To-do list, but their description format must remain valid. The safest way to correct a product is:

1. Remove the incorrect record from the EAN database list.
2. Scan the product again.
3. Enter the desired name and category in the card.

Manual JSON editing is possible but malformed records will be ignored.

## Database status

Admin Options displays the number of valid products currently loaded from the EAN database. The value counts valid records only.
