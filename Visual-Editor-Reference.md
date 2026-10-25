# Visual Editor Reference

This page mirrors the Home Assistant visual card editor for **3.2.0**. Open a section to see its controls, defaults, affected modes, and YAML keys. For a compact technical list and compatibility keys, use the [Configuration Reference](Configuration-Reference).

The **To-do list entity** selector (`entity`) appears above the expandable sections. If empty, the card uses Home Assistant's original Shopping List. That entity is suitable for Shopping-list mode; user-created `todo.*` entities provide the description and due-date fields used by To-do and Inventory modes.

<details>
<summary><strong>General settings</strong> — Mode, title, hint, layout, common controls, and diagnostics.</summary>

| Setting | Description | Control/default | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Mode** | Chooses Shopping list, To-do, or Inventory behavior. | Dropdown; Shopping list | All | `mode` |
| **Title** | Card title; empty hides it. | Text; empty | All | `title` |
| **Title icon** | Icon before the title. | Icon selector; empty | All | `title_icon` |
| **Hint text below input** | Optional HTML-capable text. One space keeps it visually empty. | Text; localized hint | All | `sub_text` |
| **Input row position** | Places item input above or below the list. | `top`, `bottom`; `top` | All | `input_row_position` |
| **Button row position** | Places option buttons above or below the list. | `top`, `bottom`; `bottom` | All | `option_row_position` |
| **Show input mask** | Shows the item input row. | Switch; On | All | `show_input_mask` |
| **Show add button** | Shows Submit; Enter still works when hidden. | Switch; On | All | `show_submit_button` |
| **Show QR scanner** | Opens the camera scanner; camera access requires HTTPS or another secure context. | Switch; Off | All | `show_qrscan_button` |
| **Show admin options** | Opens browser data, category, EAN database, processing, and queue tools. | Switch; On | All | `show_admin_button` |
| **Show admin button to administrators only** | Hides the button from non-administrators while configured scanner, EAN, and queue processing continues. | Switch; Off | All | `admin_button_admin_only` |
| **Bubble PopUp Card mode** | Applies behavior needed inside a Bubble Card popup. | Switch; Off | All | `bubble_card` |
| **Debug mode** | Writes extra browser-console diagnostics. | Switch; Off | All | `debug_mode` |

</details>

<details>
<summary><strong>Shopping list</strong> — Shopping-only quantity display, EAN removal mode, and dishes.</summary>

| Setting | Description | Control/default | YAML key |
| --- | --- | --- | --- |
| **Show quantity 1** | Displays quantity `1`; otherwise a single item shows only its name. | Switch; Off | `show_quantity_one` |
| **Enable offer-only marking** | Shows the item-editor control and list badge for products that should be bought only when on sale. Existing markings remain stored when disabled. | Switch; On | `shopping_offer_only_enabled` |
| **EAN removal mode by long press** | Holding Add enables EAN removal mode; a normal click or reload ends it. | Switch; Off | `ean_remove_mode` |
| **Confirm dishes before adding** | Opens a selection dialog before adding a dish. | Switch inside **Dishes**; On | `dishes_confirm_add` |
| **Dishes** | Reusable item groups. Home Assistant opens YAML/object editing for this structured value. | Object/YAML; empty | `dishes` |

See [Dishes](Dishes) for examples.

</details>

<details>
<summary><strong>To-do</strong> — Due information, filters, actions, and warning thresholds.</summary>

| Setting | Description | Control/default | YAML key |
| --- | --- | --- | --- |
| **Show next due date** | Shows the nearest future due date below the title. | Switch; On | `show_title_info` |
| **Show next-due icon** | Adds a calendar icon to title information. | Switch; On | `show_title_info_icon` |
| **Show title warning** | Shows an exclamation mark when a category contains a due item. | Switch; On | `show_title_exclamation_mark` |
| **To-do filter** | Default date filter. | `all`, `today`, `overdue`, `overdue_include_today`, `upcoming`, `dated`, `undated`; `all` | `todo_filter` |
| **Show filter menu** | Adds a temporary or browser-persistent filter menu to the card. | Switch; Off | `show_todo_filter_menu` |
| **Show next category due date** | Shows next due information below category headings. | Switch; On | `show_cat_next_due` |
| **Large category due icon** | Enlarges the category due icon. | Switch; On | `cat_double_sized_icon` |
| **Show category warning** | Marks categories containing due items. | Switch; On | `show_cat_exclamation_mark` |
| **Default action** | Action preselected in the menu and used for direct execution. | `remove`, `next`, `now`, `edit`, `delete`, `done`; `done` | `todo_default_action` |
| **Action checkbox behavior** | Maps menu/default action to click and long press. | `menu`, `click_menu_long_default`, `click_default_long_menu`; `menu` | `todo_action_behavior` |
| **Monthly warning** | Warning lead time in minutes for monthly intervals. | Number in **Warning thresholds**; `1440` | `todo_yellow_m` |
| **Daily warning** | Warning lead time for daily intervals. | Number; `120` | `todo_yellow_d` |
| **Hourly warning** | Warning lead time for hourly intervals. | Number; `10` | `todo_yellow_h` |
| **Date-only warning** | Warning lead time for due dates without a time. | Number; `120` | `todo_yellow_s` |

Default-action values mean: remove due date, set next due date, set next from now, edit, delete, or toggle completed. A long press takes about 0.6 seconds. If a direct action is unavailable, the menu opens instead. The configured action is also preselected when the menu opens; an unavailable action uses an available menu fallback. See [To-do Mode](To-do-Mode#action-checkbox-and-default-action).

</details>

<details>
<summary><strong>Inventory</strong> — Booking modes, timeout, variants, details, minimum status, and marking.</summary>

| Setting | Description | Control/default | YAML key |
| --- | --- | --- | --- |
| **Mode after loading** | Mode restored when the card or dashboard view loads. | `none`, `add`, `remove`, `register`, `correct`; `none` | `inventory_default_action` |
| **Reset after inactivity** | Returns a temporary mode to the start mode after this many seconds; `0` disables reset. | Number 0–3600; `0` | `inventory_mode_timeout` |
| **Group EAN variants** | Combines variants with the same name and category into one displayed row. | Switch; On | `inventory_group_variants` |
| **Show product details** | Shows original name, brand, package quantity, and full EAN. | Switch; On | `inventory_show_product_details` |
| **Show category minimum status** | Shows how many displayed rows/groups are below their effective minimum. | Switch; On | `inventory_show_category_minimum_status` |
| **Above minimum** | Optional green row marking. | `none`, `green`; `none` | `inventory_mark_above_minimum` |
| **At minimum** | Marking when stock equals minimum. | `none`, `orange`, `red`, `green`; `none` | `inventory_mark_at_minimum` |
| **Below minimum** | Marking when stock is below minimum. | `orange`, `red`, `none`; `orange` | `inventory_mark_below_minimum` |
| **Stock 0** | Zero-stock marking; it has priority. | `red`, `none`; `red` | `inventory_mark_zero` |

The four marking settings are inside **Stock marking**. See [Inventory Mode](Inventory-Mode) for booking, variants, group minimums, transfers, and undo.

</details>

<details>
<summary><strong>Items</strong> — Shared sorting, quantity, completion, search, and description settings.</summary>

| Setting | Description | Control/default | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Sort mode** | Alphabetical, drag-and-drop, due-date, or entity order. | `alpha`, `manual`, `due`, `none`; `alpha` | All | `sort_mode` |
| **Quantity position** | Writes new quantities before or after names. | `beginning`, `end`; `end` | Shopping, Inventory | `quantity` |
| **Show quantity box** | Shows quantity in the input row. | Switch; On | Shopping, Inventory | `show_quantity_box` |
| **Show plus/minus** | Adds row controls for quantity or stock. | Switch; On | Shopping, Inventory | `show_plus_minus` |
| **Completed items** | Shows, hides, or moves completed rows to the category end. | `show`, `hide`, `end`; `show` | Shopping, To-do | `acknowledged` |
| **Confirm deletion** | Confirms item deletion; To-do uses its action dialog. | Switch; On | Shopping, Inventory | `acknowledge_deletion` |
| **Show Clear completed** | Shows bulk removal; Inventory always protects its hidden stock records. | Switch; On | Shopping, To-do | `show_clear_button` |
| **Allow filtering** | Filters displayed rows through input; EAN items also match their original product name and brand. | Switch; Off | All | `allow_filter` |
| **Show suggestions** | Suggests category items and, when enabled separately, EAN database names, original names, brands, and EANs. | Switch; Off | All | `allow_suggestions` |
| **Include completed/hidden in search** | Extends Shopping/To-do results; Inventory uses its own hidden filter. | Switch; On | Shopping, To-do | `show_done_hidden_items_in_search` |
| **Capitalize first letter** | Capitalizes the first input character. | Switch; Off | All | `capitalize_first_letter` |
| **Show descriptions** | Shows supported descriptions; Inventory reserves them for metadata. | Switch; Off | Shopping, To-do | `show_descriptions` |

</details>

<details>
<summary><strong>EAN Scanner</strong> — Name formatting, database suggestions, scripts, scanner routing, and sources.</summary>

Manual and camera EAN recognition works without the device switch. Only incoming Bluetooth/Home Assistant scanner events must also be enabled in [Admin Options](Admin-Options) on the processing device.

| Setting | Description | Control/default | YAML key |
| --- | --- | --- | --- |
| **Append brand** | Adds the separate brand unless already present in the product name. | Switch; Off | `show_ean_brand` |
| **Append product quantity** | Adds package quantity to the generated name. | Switch; Off | `show_ean_quantity` |
| **Create EAN chips** | Creates a local chip after recognized scanner, camera, or manual EAN input when local chips are enabled. | Switch; Off | `ean_create_chip` |
| **EAN database suggestions** | Adds matching by saved name, original product name, brand, and EAN; **Show suggestions** must also be enabled. | Switch; Off | `ean_database_suggestions` |
| **Show EAN icon** | Shows a barcode badge that opens matching records. | Switch; Off | `show_ean_database_badge` |
| **Run EAN script** | Sends EAN events and product data to a script. | Switch; Off | `ean_script_enabled` |
| **EAN script** | Receiving script; see [EAN Script Output](EAN-Script-Output). | Script entity; empty | `ean_script_entity` |
| **Scanner MAC** | Limits incoming events to one Bluetooth scanner. | Text; empty | `ean_scanner_mac` |
| **EAN database** | Dedicated To-do entity supporting descriptions; do not use the visible list. | To-do entity; empty | `ean_database_entity` |
| **Local EAN file** | Optional `/local/...` file with `EAN Name` lines. | Text; empty | `ean_file` |

These controls apply to Shopping and Inventory modes.

</details>

<details>
<summary><strong>Sync / Transfer</strong> — List script and persistent transfers between cards.</summary>

ISL transfer uses a separate To-do entity as a durable queue. The destination card processes entries when open. Select controls in this section use fixed dropdowns to keep it compact.

| Setting | Description | Control/default | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Send list changes to script** | Reports successful changes made through this card. | Switch; Off | All | `list_script_enabled` |
| **List changes script** | Receives structured data; see [List Script Output](List-Script-Output). | Script entity; empty | All | `list_script_entity` |
| **Transfer mode** | Disables, sends, receives, or does both. | `disabled`, `send`, `receive`, `send_receive`; `disabled` | Shopping, Inventory | `ean_transfer_mode` |
| **Transfer list** | Dedicated To-do entity used only as queue. | To-do entity; empty | Shopping, Inventory | `ean_transfer_entity` |
| **Target list** | Destination used while sending. | To-do entity; empty | Shopping, Inventory | `ean_transfer_target_entity` |
| **Actions to transfer** | Additions, removals, or both. | `add`, `remove`, `both`; `both` | Shopping, Inventory | `ean_transfer_actions` |
| **Removal behavior** | 1:1, minimum-stock, or no automatic removal transfer. | `one_to_one`, `minimum`, `off`; `one_to_one` | Shopping, Inventory | `ean_transfer_remove_behavior` |
| **Default minimum** | Card fallback for items without their own minimum. | Number ≥0; empty | Shopping, Inventory | `ean_transfer_default_minimum_stock` |
| **Items without EAN** | 1:1, minimum, ask, or no transfer. | `one_to_one`, `minimum`, `ask`, `off`; `off` | Inventory | `ean_transfer_non_ean` |
| **Transfer grouped by name** | Sends group name/category without selected EAN metadata. | Switch; Off | Inventory | `ean_transfer_grouped_as_name` |

See [ISL Transfer](EAN-Transfer).

</details>

<details>
<summary><strong>Chips</strong> — Quick-add sources, placement, behavior, and filtering.</summary>

| Setting | Description | Control/default | YAML key |
| --- | --- | --- | --- |
| **Allow local chips** | Stores locally created chips in this browser. | Switch; On | `local_chips` |
| **Position** | Automatic/fixed placement, panel columns, or hidden. | `auto`, `auto_panel`, `bottom`, `right`, `full`, `none`; `auto` | `chips_position` |
| **Width** | Pixel width for automatic panel mode. | 100–800; `300` | `chips_width` |
| **Click behavior** | Add on click or double-click. | `single`, `dblclick`; `single` | `chip_click` |
| **Combine chips** | Source combination and priority. | `combined`, `standard_first`, `browser_first`, `global_only`, `global_combined`; `combined` | `chip_merge` |
| **Category chips** | Generates expandable chips from category items. | Switch; Off | `show_category_chips` |
| **Add all in category chip** | Opens a selection dialog for category items. | Switch; Off | `show_category_add_all` |
| **Standard chips** | Comma/semicolon-separated names. | Text; empty | `chips` |
| **Highlight words** | Chips receiving the highlight color. | Text; empty | `highlight_words` |
| **Use category colors** | Priority: highlight, category, global, standard, browser. | Switch; On | `chips_with_cat_color` |
| **Filter chips** | Filters chips while typing. | Switch; Off | `allow_filter_chips` |
| **Global chip file** | `/local/...` file, one chip per line. | Text; empty | `chip_file` |

Colors are in **Color settings**.

</details>

<details>
<summary><strong>Categories</strong> — Sources, assignment, headings, and merge order.</summary>

| Setting | Description | Control/default | YAML key |
| --- | --- | --- | --- |
| **Categories** | Local names, items, icons, and colors. | Object/YAML; empty | `categories` |
| **Show category popup** | Requests a category for new items; otherwise unknown items go to General. Known category/EAN assignments remain active. | Switch; On | `show_cat_popup` |
| **Show category count** | Inventory counts each displayed variant/group once. | Switch; On | `show_cat_count` |
| **Hide completed category count** | Shopping/To-do only; Inventory ignores it. | Switch; Off | `hide_cat_count_all_done` |
| **Dynamic categories** | Accepts categories absent from static configuration. | Switch; Off | `allow_dynamic_categories` |
| **Category display** | Grouped headings, hidden headings with category order, or hidden headings with global sorting. Assignment remains active. | `grouped`, `hidden_category_order`, `hidden_global_order`; `grouped` | `category_display` |
| **Merge mode** | Source selection, priority, and sorting. | Dropdown; `local_only` | `category_merge_mode` |
| **Global category file** | Path such as `/local/categories.txt`. | Text; empty | `category_file` |
| **Auto-collapse category chips (seconds)** | Closes all expanded quick-add category chips after the timeout; expanding a category restarts it. | 0–3600 seconds; `0` disables | `category_chips_collapse_timeout` |

<details>
<summary>Category merge values</summary>

- One source: `local_only`, `global_only`, or `dynamic_only`, optionally `_sorted`.
- Two sources: every order of two sources, such as `local_global` or `dynamic_local`.
- Three sources: every order of `local`, `global`, and `dynamic`.
- Multi-source values also provide `_sorted` (within sources) and `_sorted_total` (complete result).

The dropdown spells out each order. See [Categories](Categories#category-sources-and-merge-order).

</details>

</details>

<details>
<summary><strong>Font sizes</strong> — Title, category, row, and chip text.</summary>

| Setting | Range/default | YAML key |
| --- | --- | --- |
| Title | 8–30; `16` | `title_font_size` |
| Category | 8–30; `16` | `cat_font_size` |
| List rows | 8–30; `14` | `list_font_size` |
| Chips | 8–30; `12` | `chip_font_size` |

</details>

<details>
<summary><strong>Color settings</strong> — Chip color pickers, expert CSS overrides, and custom CSS.</summary>

**Chip colors** provides Home Assistant/browser color pickers:

| Picker | Built-in fallback | YAML key |
| --- | --- | --- |
| Local browser chips | `rgba(100,100,100,0.3)` | `chip_color_rgb` |
| Standard chips | `rgba(100,100,255,0.3)` | `chip_color_default_rgb` |
| Global chips | `rgba(100,100,100,0.3)` | `chip_color_global_rgb` |
| Dish chips | `#745E3D` | `chip_color_dish_rgb` |
| Highlighted chips | `#D9534F` | `highlight_color_rgb` |

The dialog comes from the browser/operating system. On macOS it may open in grayscale; switch to RGB or another color view if needed.

**Chip colors → Expert color settings** retains `chip_color`, `chip_color_default`, `chip_color_global`, `chip_color_dish`, and `highlight_color`. These accept CSS colors such as `red`, `#2196f3`, `#6464644D`, `rgb(...)`, `rgba(...)`, and `var(--primary-color)`. A non-empty expert value overrides its matching `*_rgb` picker. Gray text in an empty field is only a hint; leave it empty to use the picker or built-in fallback.

**Custom CSS** (`own_css`) remains below chip colors. Invalid CSS can affect the whole card.

</details>

<details>
<summary><strong>Export options</strong> — HTML/PDF output and interactive HTML connection settings.</summary>

| Setting | Description | Control/default | YAML key |
| --- | --- | --- | --- |
| **PDF export** | Downloads the current list as PDF. | Switch; Off | `show_export_button_pdf` |
| **HTML export** | Downloads an interactive HTML copy. | Switch; Off | `show_export_button` |
| **Long-lived token** | Lets interactive export reconnect; treat as a password. | Text; empty | `longlived_token` |
| **External URL** | Home Assistant URL used by export; otherwise current origin. | Text; empty | `external_url` |

These controls apply to Shopping and Inventory. See [Exports and Notifications](Exports-and-Notifications).

</details>

<details>
<summary><strong>Notifications</strong> — Standard Notify, ntfy, and email.</summary>

**Show message button** (`show_message_button`, Off) sends the full list through configured channels whose manual option is enabled.

| Channel | Entity/service | Automatic mode | Completion | Manual | Format | Delay |
| --- | --- | --- | --- | --- | --- | --- |
| **Standard Notify** | `notify_entity` (`notify.*`) | `notify_change_mode`: off/change/full/change and full | `notify_on_done` | `notify_include_manual` | `notify_format`: plain/HTML | `notify_delay` |
| **ntfy** | `ntfy_entity`, filtered to ntfy integration | `ntfy_change_mode` | `ntfy_on_done` | `ntfy_include_manual` | `ntfy_format`: plain/Markdown | `ntfy_delay` |
| **Email** | `notify_entity_smtp`, service name without `notify.` | `email_change_mode` | `email_on_done` | `email_include_manual` | Always HTML | `email_delay` |

Automatic mode and format controls are fixed dropdowns. Each delay is 0–300 seconds; later changes restart only that channel's countdown and are collected. Defaults are Off for automatic sending, Off for completion events, On for manual inclusion, and `0` delay. Standard Notify defaults to plain text; ntfy defaults to Markdown.

See [Exports and Notifications](Exports-and-Notifications) for setup and compatibility.

</details>

## Notes

- Settings for another mode may remain in YAML but are ignored until that mode is selected.
- Home Assistant uses YAML/object editing for `categories`, `dishes`, and `own_css`.
- Admin Options are runtime tools rather than card configuration. See [Admin Options](Admin-Options).
