# Improved Shopping List Card

> Wiki updated for **Improved Shopping List Card 3.2.0-BETA-11.2**.

This wiki documents **Improved Shopping List Card**, a custom Home Assistant Lovelace card for shopping lists, general To-do lists, and lightweight inventory lists.

The card uses a Home Assistant `todo` entity as its list. It does not replace the entity: changes made by the card are stored in Home Assistant and can also be seen by other clients. Some card-specific information is encoded in item names or descriptions, so another client may display more technical text than this card does.

## Choose a mode

| Mode | Use it for | Main features |
| --- | --- | --- |
| [Shopping list](Shopping-List-Mode) | Groceries and reusable lists with quantities | Quantity controls, categories, chips, suggestions, EAN lookup, exports and notifications |
| [To-do](To-do-Mode) | Tasks and appointments | Due dates, recurrence, due warnings and date filters |
| [Inventory](Inventory-Mode) | Tracking stock | Stock-in, stock-out, correction and registration modes, minimum stock and EAN variants |

Product, EAN and inventory functions apply only where they make sense. A normal To-do task never needs an EAN product record.

## Start here

1. [Install the card](Installation).
2. Add it to a dashboard and select a To-do entity in the [card configuration](Card-Configuration).
3. Choose the appropriate mode.
4. Add optional features such as [categories](Categories), [chips](Chips), or [EAN scanning](EAN-Scanner).

Most settings are available in Home Assistant's visual card editor. Complex lists such as categories, dishes and custom CSS use the editor's YAML field. The [Visual Editor Reference](Visual-Editor-Reference) presents every visible setting in the same sections as the editor. The [Configuration Reference](Configuration-Reference) provides the compact technical YAML overview.

## Feature guides

- [Categories](Categories)
- [Chips and suggestions](Chips)
- [Dishes](Dishes)
- [Exports and notifications](Exports-and-Notifications)
- [EAN scanner and manual EAN input](EAN-Scanner)
- [EAN product database](EAN-Product-Database)
- [EAN scan queue](EAN-Scan-Queue)
- [ISL transfer list](EAN-Transfer)
- [EAN script output](EAN-Script-Output)
- [List change script](List-Script-Output)
- [Languages](Languages)
- [Admin Options](Admin-Options)
- [Troubleshooting](Troubleshooting)
