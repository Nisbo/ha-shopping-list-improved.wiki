# Chips and Suggestions

Chips are quick-add buttons for frequently used items. Suggestions appear below the text field while typing. Both use the normal add workflow, so quantities and categories are handled in the same way as manual input.

## Chip sources

The card can combine these sources:

- **Standard chips** from the `chips` option
- **Local chips** learned in this browser
- **Global chips** from `chip_file`
- **Category chips** generated from category items
- **Dish chips** generated from `dishes`

```yaml
chips: Milk, Eggs, Bread
local_chips: true
chip_merge: combined
```

`chips` may also be a YAML array. Local chips are stored only in the current browser. Clearing browser site data removes them; they are not synchronized through Home Assistant.

## Adding and deleting local chips

When local chips are enabled, the card can remember entered items. EAN products are learned only when `ean_create_chip: true` is also enabled. This applies equally to Bluetooth scans, camera scans and manually entered EANs.

A long press removes a local chip. Configured standard, global, category and dish chips cannot be deleted from the browser because their source remains in the card configuration or file.

Admin Options can copy or clear browser chips. Clearing asks for confirmation before deletion.

## Placement

`chips_position` supports:

| Value | Result |
| --- | --- |
| `auto` | Bottom on narrow screens, right side when space permits |
| `auto_panel` | Panel-oriented automatic layout with configurable width |
| `bottom` | Always below the list |
| `right` | Always to the right |
| `full` | Multi-column right-side panel layout |
| `none` | Hide all chips |

`chips_width` is used by `auto_panel` and `full`. `chip_click` chooses single or double click. Repeated chip activation increases the existing item quantity.

## Combining chips

`chip_merge` controls order and included sources:

- `combined` — standard and browser chips combined
- `standard_first` — configured chips first
- `browser_first` — browser chips first
- `global_only` — only the text-file chips
- `global_combined` — global, standard and browser chips together

Category and dish chips are added by their own options.

## Category chips

Enable `show_category_chips` to create a collapsible chip for every configured category containing items. Enable `show_category_add_all` to show an **All** action. It opens a selection dialog with every category item selected; unwanted entries can be deselected before adding.

### Automatic collapsing (3.3.0)

Set `category_chips_collapse_timeout` to automatically close expanded category chips after a period of time. This controls the quick-add category chips, not the category headings of the main list.

```yaml
show_category_chips: true
category_chips_collapse_timeout: 30
```

- The value is in whole seconds, from **0 to 3600**. **0** is the default and disables automatic collapsing.
- Expanding a category starts the countdown. Expanding another category restarts the shared countdown; when it expires, all category chips collapse.
- Categories restored as expanded after a reload also start a countdown. Background refreshes do not extend an already running countdown.
- The collapsed state is saved in this browser, including categories currently hidden by the chip search. Changing or disabling the timeout cancels the previous countdown.
- In the visual editor, find **Auto-collapse category chips (seconds)** in the **Categories** section.

With `chips_with_cat_color: true`, matching chips use category colors. Color priority is: highlighted word, category, global, standard, browser.

## Global chip file

Use one item per line:

```text
Milk
Eggs
Bread
```

```yaml
chip_file: /local/chips.txt
```

A file under `/config/www/chips.txt` is normally served as `/local/chips.txt`.

## Suggestions

Enable suggestions independently:

```yaml
allow_suggestions: true
ean_database_suggestions: true
```

Configured category items are searched by name. EAN database suggestions add unique saved product names and allow searching by original product name, brand, or complete EAN. Several EAN records with the same saved name appear as one suggestion while all of their original names and brands remain searchable.

Search ignores case and diacritics and supports multiple words. Use arrow keys and Enter or select a result directly. `allow_filter_chips` filters visible chips while typing; `allow_filter` instead filters current list entries.
