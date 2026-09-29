# Categories

> The category-display options below require **3.2.0-BETA-7.28 or newer**. This page reflects **3.2.0-BETA-7.29**. Other category features will be documented separately.

## Category display

Open **Card editor → Categories → Category display** to choose how category headers are shown:

| Value | Display |
| --- | --- |
| `grouped` | Grouped with headers (default). |
| `hidden_category_order` | Hide headers and preserve category order. Items remain in their category sequence. |
| `hidden_global_order` | Hide headers and sort the complete list using the configured item sorting. |

Example:

```yaml
category_display: hidden_category_order
```

This changes the presentation only. Category assignments remain available for sorting, suggestions, chips, and other category-based behavior. Without visible headers, their category colors are no longer visible on those headers; this option does not add category coloring to every item. Existing chip-color settings remain independent.

The stored category markers, such as `@Dairy@ Cheese`, remain in the Home Assistant item names. Hiding a category header does not strip those markers for external list synchronization. The optional [List change script](List-Script-Output) receives clean names and separate category values for outgoing automation.

## Categories received through transfer

Transferred items may use categories not configured on the receiving card. Enable dynamic categories unless you ensure all transferred categories already exist there.

When dynamic categories are disabled, these items remain stored but are intentionally hidden. The information notice provides scrollable **Details**, where an affected item can be opened and assigned an available category. Hiding category headers is a display setting; it does not enable unavailable dynamic categories.

See [ISL transfer categories](EAN-Transfer#categories-on-the-receiving-card).

## Inventory groups

Inventory variants form a visual group only when their saved name and category match. Keep related EAN products in one category. Group category changes require confirmation because multiple variants and shared EAN database records may be affected.

See [Inventory mode](Inventory-Mode#separate-variants-and-grouped-display).
