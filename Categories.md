# Categories

Categories group list entries, assign colors and icons, and provide the source for optional category chips and suggestions.

## Local categories

Define local categories in **Card editor → Categories → Categories**. Home Assistant opens the YAML editor for this field.

```yaml
categories:
  - name: Fruit
    icon: mdi:food-apple
    bgcolor: "#2e7d32"
    color: white
    items:
      - Apples
      - Bananas
      - Pears
  - name: Household
    icon: mdi:broom
    bgcolor: "#315f7d"
    items:
      - Dish soap
      - Sponge
```

`name` and `items` are required for automatic assignment. `icon`, `bgcolor`, and text `color` are optional. Matching is case-insensitive. When an entered name matches a configured item, the category is assigned automatically.

## Manual assignment and dynamic categories

If no configured item matches and `show_cat_popup` is enabled, the card asks for a category when an item is added. Open an existing item to move it later.

With `allow_dynamic_categories: true`, the editor can create a category that is not in the local/global configuration. Dynamic categories also make externally created items such as `@Drinks@ Water` visible. A dynamic category remains available while at least one item uses it.

When dynamic categories are disabled, an item whose stored category is not available remains in the Home Assistant entity but is hidden by the card. A discreet notice reports these hidden items. **Details** opens a scrollable list so each item can be edited and moved to an available category.

This is relevant for items received through [ISL transfer](EAN-Transfer): enable dynamic categories on the receiver or configure all categories that a sender may use.

## How categories are stored

The category is stored in the item summary:

```text
@Drinks@ Water (2)
```

The card displays `Water` under the `Drinks` heading. Other cards or external integrations can show the raw marker. Hiding category headings does not remove it from the Home Assistant item.

## Category display

`category_display` controls the visible list without changing assignments:

| Value | Result |
| --- | --- |
| `grouped` | Category headings and their colors are shown. This is the default. |
| `hidden_category_order` | Headings are hidden; category order is retained. |
| `hidden_global_order` | Headings are hidden; all visible items are sorted as one list. |

```yaml
category_display: hidden_category_order
```

When headings are hidden, header colors and header counters are naturally not visible. Category assignment, suggestions and category-colored chips continue to work.

## Category sources and merge order

The card has three category sources:

- **Local** — `categories` in this card configuration
- **Global** — a text file selected with `category_file`
- **Dynamic** — categories found or created while `allow_dynamic_categories` is enabled

`category_merge_mode` selects the sources and their priority. Common values are:

```yaml
category_merge_mode: local_only
category_merge_mode: local_global
category_merge_mode: local_global_dynamic
```

The names from left to right define priority. A suffix `_sorted` sorts each source while retaining source priority. `_sorted_total` combines the sources and sorts the whole result. The visual editor offers every valid combination.

## Global category file

Set a frontend-accessible file path, for example:

```yaml
category_file: /local/categories.txt
```

The file uses one bracketed category block at a time. Items are comma-separated:

```ini
[Fruit]
icon = mdi:food-apple
bgcolor = #2e7d32
items = Apples, Bananas, Pears

[Household]
icon = mdi:broom
bgcolor = #315f7d
items = Dish soap, Sponge
```

The global-file format supports `icon`, `bgcolor`, and `items`. The optional local-category text color is configured only in card YAML with `color`.

The browser must be able to request the URL. Files below `/config/www/` are normally available below `/local/`.

## Category information

- `show_cat_count` displays a category counter.
- `hide_cat_count_all_done` hides a completed category's counter.
- In Inventory mode, the normal total counts displayed groups/variants once; the minimum-stock status can additionally show how many displayed inventory units are below their effective minimum.
- In To-do mode, `show_cat_next_due` and `show_cat_exclamation_mark` show due information in the heading.
- `cat_double_sized_icon` enlarges the icon when due information is displayed.

Inventory variants group only when saved name and category match. Moving a grouped inventory row therefore asks for confirmation before all member records are changed. See [Inventory mode](Inventory-Mode#separate-variants-and-grouped-display).
