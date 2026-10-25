# Configuration Reference

This reference covers **Improved Shopping List Card 3.2.0**. It lists the current visual-editor fields and the YAML-only compatibility keys retained for existing cards.

All options are optional except the practical need for a usable `todo.*` entity. Defaults shown here are the effective card defaults when the key is omitted. Options for another mode are accepted but have no useful effect there.

```yaml
type: custom:ha-shopping-list-improved
entity: todo.einkaufsliste
mode: shopping
```

## Required entity

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `entity` | `entity ID` | auto-detected | All | — | If no Entity is selected, Home Assistant's default shopping list will be used automatically. However, this list does not have a due date function and should therefore only be used in 'Shopping List' mode, not in 'To-Do List' mode. |

## General

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `mode` | `string` | `shopping` | All | `shopping`, `todo`, `inventory` | Sets how the card is used. Shopping List provides quantities, categories and shopping features without due dates. To-do manages tasks with due dates and recurrence but hides quantity, plus/minus and export controls. Inventory tracks stock in a To-do list, keeps entries at stock 0, and adds booking modes. The original Home Assistant Shopping List does not support due dates. |
| `title` | `string` | empty | All | — | The title for the card. Leave empty to hide it |
| `title_icon` | `icon` | empty | All | — | Displays the selected icon before the title. |
| `show_title_info` | `boolean` | `true` | To-do | — | Displays the next due date of all items from all categories under the title when in ToDo mode, provided a title is set. Expired items are not shown here; they are indicated by an exclamation mark to the right of the name. |
| `show_title_info_icon` | `boolean` | `true` | To-do | — | Displays a calendar icon before the due date as a visual highlight. |
| `show_title_exclamation_mark` | `boolean` | `true` | To-do | — | Shows an exclamation mark in the title while in To-Do mode if there are due items in any category. |
| `input_row_position` | `string` | `top` | All | `top`, `bottom` | Determines whether the input mask (quantity, item, button) is displayed above or below the entries. |
| `option_row_position` | `string` | `bottom` | All | `top`, `bottom` | Determines whether the buttons (message, clear, export) are displayed top or bottom. |
| `show_quantity_box` | `boolean` | `true` | Shopping, Inventory | — | Shows the small quantity input box (top left) or hides it. |
| `show_input_mask` | `boolean` | `true` | All | — | Shows the full input mask (quantity + text + add button). Useful to restrict input to predefined chips. |
| `show_submit_button` | `boolean` | `true` | All | — | Shows the Add button. If hidden, press Enter to add an item. |
| `show_qrscan_button` | `boolean` | `false` | All | — | Displays the QR scanner button. Allows scanning one or multiple items at once via QR code. For multiple items, each item must be on a separate line. Quantities can be specified in parentheses, e.g., 'Bananas (6)'. You must access Home Assistant via a https:// connection. |
| `show_admin_button` | `boolean` | `true` | All | — | Displays an admin options button, which opens a dialog to copy browser chips, dynamic categories, and manually assigned items. |
| `admin_button_admin_only` | `boolean` | `false` | All | — | Shows the Admin button only to Home Assistant administrators. This hides access to the dialog for other users but does not stop configured scanner, EAN, or queue processing. |
| `show_message_button` | `boolean` | `false` | Shopping, Inventory | — | Displays a message button that sends the complete list through every configured notification channel whose manual-send option is enabled. |
| `show_clear_button` | `boolean` | `true` | All | — | Displays a button to clear all completed items from the list. |
| `sub_text` | `string` | `localized hint` | All | — | Text shown below the input field for tips or explanations. HTML is allowed. Use a single space to hide the field. |
| `bubble_card` | `boolean` | `false` | All | — | Enable this option if you want to use the card in the Bubble PopUp Card. In the Bubble Card, `background_update: true` and `close_by_clicking_outside: false` must be set for the card to function correctly. |
| `debug_mode` | `boolean` | `false` | All | — | Writes additional diagnostic messages to the browser console. Should stay disabled during normal use. |

## Items

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `inventory_default_action` | `string` | `none` | Inventory | `none`, `add`, `remove`, `register`, `correct` | Inventory booking mode selected whenever the card is loaded. |
| `inventory_mode_timeout` | `number` (0–3600) | `0` | Inventory | — | Seconds before a temporary booking mode returns to the configured start mode; 0 disables it. |
| `sort_mode` | `string` | `alpha` | All | `alpha`, `manual`, `due`, `none` | Controls how items are sorted: alphabetically, manually via drag-and-drop, by due date, or without additional sorting. |
| `todo_filter` | `string` | `all` | To-do | `all`, `today`, `overdue`, `overdue_include_today`, `upcoming`, `dated`, `undated` | Sets the default filter for To-do items. This filter only applies in To-do mode. |
| `show_todo_filter_menu` | `boolean` | `false` | To-do | — | Shows a filter button in the button row while in To-do mode. Users can temporarily change the filter there or remember it per list in the browser. |
| `todo_default_action` | `string` | `done` | To-do | `remove`, `next`, `now`, `edit`, `delete`, `done` | Selects the action preselected in the action menu and used by a configured direct click or long press. If the action cannot be used for an item, direct execution opens the action menu instead. |
| `todo_action_behavior` | `string` | `menu` | To-do | `menu`, `click_menu_long_default`, `click_default_long_menu` | Controls whether the action checkbox opens the menu or executes the default action on a click or long press. A long press takes about 0.6 seconds. |
| `quantity` | `string` | `end` | Shopping, Inventory | `beginning`, `end` | Determines whether quantity is shown at the start ('10× Butter') or at the end ('Butter (10)'). Affects new entries only. |
| `acknowledged` | `string` | `show` | All | `show`, `hide`, `end` | Controls how completed (checked) items are displayed: shown, hidden, or moved to the end. |
| `acknowledge_deletion` | `boolean` | `true` | All | — | Enables a confirmation dialog when deleting items to prevent accidental deletions. |
| `show_plus_minus` | `boolean` | `true` | Shopping, Inventory | — | Shows the Plus / Minus Buttons to increase / decrease the quantity. (Not available in 'To-Do List' mode). |
| `show_quantity_one` | `boolean` | `false` | Shopping, Inventory | — | Also display quantity '1'. If disabled, quantity 1 is omitted for new items. |
| `shopping_offer_only_enabled` | `boolean` | `true` | Shopping | — | Shows the **Buy only when on sale** control in the item editor and its badge in the list. Disabling it preserves existing markings. |
| `allow_filter` | `boolean` | `false` | All | — | Allows filtering of the items in the list via the input field. EAN items can also be found by their stored original product name and brand. |
| `allow_suggestions` | `boolean` | `false` | All | — | Shows suggestions below the input field when the entered text matches an item assigned to a category. Clicking a suggestion adds it to the list. Alternatively, you can navigate through the suggestions using the arrow keys and confirm with Enter. |
| `show_done_hidden_items_in_search` | `boolean` | `true` | All | — | When filtering items in the list, this option ensures that completed (and hidden) items are also included in the search results. |
| `capitalize_first_letter` | `boolean` | `false` | All | — | If enabled, the first letter in the input field will be automatically capitalized. |
| `show_descriptions` | `boolean` | `false` | All | — | Shows the item description below the item name, if the selected To-do list supports descriptions. |
| `inventory_group_variants` | `boolean` | `true` | Inventory | — | Inventory mode only: Visually combines separately stored EAN and manual stock variants with the same name and category. The card switch can temporarily change the view. |
| `inventory_show_product_details` | `boolean` | `true` | Inventory | — | Show EAN product details as a second row in inventory lists. |
| `inventory_show_category_minimum_status` | `boolean` | `true` | Inventory | — | Show the count of displayed items/groups below their effective minimum in each category. |

## To-do warning thresholds

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `todo_yellow_m` | `number` (1–300000) | `1440` | To-do | — | Warning threshold for intervals in months, defined in minutes (Default: 1440 = 24 hours) |
| `todo_yellow_d` | `number` (1–300000) | `120` | To-do | — | Warning threshold for intervals in days, defined in minutes (Default: 120 = 2 hours) |
| `todo_yellow_h` | `number` (1–300000) | `10` | To-do | — | Warning threshold for intervals in hours, defined in minutes (Default: 10) |
| `todo_yellow_s` | `number` (1–300000) | `120` | To-do | — | Warning threshold for due dates without time, defined in minutes (Default: 120 = 2 hours) |

## EAN scanner

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `ean_file` | `string` | empty | Shopping, Inventory | — | Example: /local/ean.txt, if the file is located in the www folder. Each line must contain an entry in the format 'EAN Name', e.g. '1234567890123 Test Item'. Supports EAN formats EAN-8, UPC (12), EAN-13, and GS1-14. |
| `show_ean_brand` | `boolean` | `false` | Shopping, Inventory | — | Append the EAN brand unless it already occurs in the product name. |
| `show_ean_quantity` | `boolean` | `false` | Shopping, Inventory | — | Append the package quantity from EAN product data. |
| `ean_create_chip` | `boolean` | `false` | Shopping, Inventory | — | Creates a local chip after adding a product recognized by EAN, provided that local chip creation is enabled globally. This applies to Bluetooth scanners, the camera, and manually entered EANs. |
| `ean_remove_mode` | `boolean` | `false` | Shopping, Inventory | — | Hold the Add button for one second to activate removal mode. EAN scans then reduce the quantity of a matching item or remove it from the list. A normal click on the button or reloading the page ends the mode. The Add button must be visible. |
| `ean_database_suggestions` | `boolean` | `false` | Shopping, Inventory | — | Adds unique product names from the EAN database to the normal search suggestions. Products can also be found by original product name, brand, or EAN. Multiple EANs with the same product name are suggested only once. |
| `show_ean_database_badge` | `boolean` | `false` | Shopping, Inventory | — | Show a barcode badge for names that match saved EAN products. |
| `ean_script_enabled` | `boolean` | `false` | Shopping, Inventory | — | Calls the selected Home Assistant script with the status and product data when an EAN event occurs. |
| `ean_script_entity` | `entity ID` | empty | Shopping, Inventory | — | Home Assistant script called for EAN workflow events. |
| `ean_scanner_mac` | `string` | empty | Shopping, Inventory | — | MAC address of the Bluetooth scanner whose events this card processes. Example: AA:FC:87:59:04:38. |
| `ean_database_entity` | `entity ID` | empty | Shopping, Inventory | — | Optional to-do list reserved exclusively for this feature. It stores learned EAN products and categories permanently across devices. Do not use this list for other entries. The standard Shopping List is unsuitable because it does not support descriptions. To disable the feature, remove the selected list from the configuration. |

## Sync / Transfer

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `list_script_enabled` | `boolean` | `false` | All | — | Enable structured list-change script calls. |
| `list_script_entity` | `entity ID` | empty | All | — | Home Assistant script called for successful list changes. |
| `ean_transfer_mode` | `string` | `disabled` | Shopping, Inventory | `disabled`, `send`, `receive`, `send_receive` | Controls whether this card sends resolved EAN scans through a shared ISL transfer list, receives scans for its own shopping list, or does both. Default: Disabled. |
| `ean_transfer_entity` | `entity ID` | empty | Shopping, Inventory | — | Separate to-do list reserved exclusively as the persistent ISL transfer queue. It must not also be a shopping list or EAN database and must support descriptions. |
| `ean_transfer_target_entity` | `entity ID` | empty | Shopping, Inventory | — | Used only by Send scans and Send and receive scans. This setting is ignored in the other modes. |
| `ean_transfer_actions` | `string` | `both` | Shopping, Inventory | `add`, `remove`, `both` | Controls whether add scans, removal scans, or both are transferred to the target shopping list. Database fill mode always remains local. Default: Add and remove. |
| `ean_transfer_remove_behavior` | `string` | `one_to_one` | Shopping, Inventory | `one_to_one`, `minimum`, `off` | 1:1 transfers every quantity actually removed. Minimum stock transfers only when the remaining stock reaches or falls below the threshold. Product values in the EAN database override this default. Default: 1:1. |
| `ean_transfer_default_minimum_stock` | `number` (0–…) | empty | Shopping, Inventory | — | Optional card default for Minimum stock mode. Without a value, products without their own minimum do not transfer automatically. |
| `ean_transfer_non_ean` | `string` | `off` | Shopping, Inventory | `one_to_one`, `minimum`, `ask`, `off` | Controls removals for inventory variants without an EAN. Use minimum stock takes the manual variant value or falls back to the card default. This applies only while removal transfers are enabled. Default: Do not transfer. |
| `ean_transfer_grouped_as_name` | `boolean` | `false` | Shopping, Inventory | — | When enabled, removals from grouped inventory items are transferred using only the shared item name and category. The selected variant's EAN, brand, package quantity and image are not sent to the target list. Default: Off. |

## Chips

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `local_chips` | `boolean` | `true` | All | — | Local chips are stored only in the browser and are not synced to other devices. They will be lost when the browser cache is cleared. |
| `chips_position` | `string` | `auto` | All | `auto`, `auto_panel`, `bottom`, `right`, `full`, `none` | Controls where chips are displayed (auto: bottom on phones, right on desktop/tablet, or use fixed positions). |
| `chips_width` | `number` (100–800) | `300` | All | — | Width of the chip container in pixels. Only applies when '(Auto) Panel Mode' is selected. |
| `chip_click` | `string` | `single` | All | `single`, `dblclick` | Determines whether chips add items on single-click or double-click. Repeated clicks increase quantity by 1. |
| `chip_merge` | `string` | `combined` | All | `combined`, `standard_first`, `browser_first`, `global_only`, `global_combined` | Determines how global, standard and browser chips are combined and displayed. |
| `show_category_chips` | `boolean` | `false` | All | — | Automatically generates chips based on items assigned to a category. Each category is displayed as a collapsible chip, provided the category contains at least one item. |
| `show_category_add_all` | `boolean` | `false` | All | — | Shows an 'All' chip inside expanded category chips. It opens a selection dialog so all or selected category items can be added at once. |
| `category_chips_collapse_timeout` | `number` | `0` | All | Whole seconds, 0–3600 | Automatically collapses all expanded category chips after this delay. Expanding a category restarts the countdown; 0 disables it. Category chips must be enabled. |
| `chips` | `string` | empty | All | — | Defines default chips, e.g. 'Milk,Eggs,Bread'. |
| `highlight_words` | `string` | empty | All | — | List of words that should be highlighted in chips (by background). Enter as comma- or semicolon-separated list, e.g. 'Butter,Bananas,Flour'. |
| `chips_with_cat_color` | `boolean` | `true` | All | — | If a chip is assigned as an 'item' to a category and that category has a color defined, the chip will be displayed in the category's color. The order of color priority is: Highlight > Category > Global > Standard > Browser. |
| `allow_filter_chips` | `boolean` | `false` | All | — | Allows filtering of chips via the input field. |
| `chip_file` | `string` | empty | All | — | Example: /local/chips.txt if the file is located in the www folder. One chip per line is required. |

## Categories

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `categories` | `list` | empty | All | `name`, `items`, optional `icon`, `bgcolor`, `color` | Categories allow you to automatically group items. Each category starts with - name: <CategoryName> and contains a list of keywords under items. Example: - name: Fruits items: - Strawberries - Plums - Pears - Bananas. Optionally, each category can have an icon (e.g., mdi:apple) and a background color bgcolor (e.g., #247645). Any item that matches one of the keywords will be automatically assigned to this category. When creating a new card, a default template is added for reference. |
| `show_cat_popup` | `boolean` | `true` | All | — | If this option is enabled, a pop-up will appear when adding a new item, allowing you to select a category for the item. |
| `show_cat_count` | `boolean` | `true` | All | — | If enabled, the number of items in each category is displayed next to the category name. In Inventory mode, each displayed variant or group counts once. In To-do mode, the count is inverted; the number before '/' contains only entries that are not yet due. (Example: 3/5 means that 3 of 5 entries are not yet due.) |
| `hide_cat_count_all_done` | `boolean` | `false` | All | — | If this option is enabled, the item count will be hidden for categories where all items are marked as completed. |
| `show_cat_next_due` | `boolean` | `true` | To-do | — | If this option is enabled, the next due date will be displayed under the category name in To-Do mode. This way, you can see at a glance when the next item in this category is due. |
| `cat_double_sized_icon` | `boolean` | `true` | To-do | — | If the next due date is displayed, this option allows enlarging the icon so that it fits better visually. |
| `show_cat_exclamation_mark` | `boolean` | `true` | To-do | — | Shows an exclamation mark in the category while in To-Do mode if there are due items in that category. |
| `allow_dynamic_categories` | `boolean` | `false` | All | — | Dynamic categories make it possible to assign items to categories that are not predefined, even from outside the card (e.g. through automations in the format: ‘@Category@ Item’). Additionally, new categories can be created when adding items through the card. These categories remain available until the last item in the category has been removed. |
| `category_display` | `string` | `grouped` | All | `grouped`, `hidden_category_order`, `hidden_global_order` | Show category headings, hide them while retaining category order, or globally sort the list. |
| `category_merge_mode` | `string` | `local_only` | All | [source/order values](#category-merge-values) | Select and order local, global and dynamic category sources. |
| `category_file` | `string` | empty | All | — | Example: /local/categories.txt if the file is located in the www folder. For file format, refer to the documentation. |

## Dishes

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `dishes_confirm_add` | `boolean` | `true` | Shopping | — | When enabled, clicking a dish opens a selection dialog. When disabled, all dish items are added immediately. |
| `dishes` | `list` | empty | Shopping | `name`, `items`, optional `bgcolor` | With dishes you can add multiple items at once. Each dish starts with - name: <Dish> and contains a list of items under 'items'. Example: - name: McDonalds items: - Cheeseburger - BigMac (2) - Fries - Hamburger (4). Each dish can optionally have a background color (bgcolor, e.g. #247645). For more information about the structure, please check the documentation. |

## Font sizes

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `title_font_size` | `number` (8–30) | `16` | All | — | Sets the font size for the title. Default: 16px. |
| `cat_font_size` | `number` (8–30) | `16` | All | — | Sets the font size for categories in the list. Default: 16px. |
| `list_font_size` | `number` (8–30) | `14` | All | — | Sets the font size for items in the list. Default: 14px. |
| `chip_font_size` | `number` (8–30) | `12` | All | — | Sets the font size for the quick-selection chips. Default: 12px. |

## Inventory highlighting

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `inventory_mark_above_minimum` | `string` | `none` | Inventory | `none`, `green` | Inventory row color when stock is above an effective minimum. |
| `inventory_mark_at_minimum` | `string` | `none` | Inventory | `none`, `orange`, `red`, `green` | Inventory row color when stock equals an effective minimum. |
| `inventory_mark_below_minimum` | `string` | `orange` | Inventory | `orange`, `red`, `none` | Inventory row color when stock is below an effective minimum. |
| `inventory_mark_zero` | `string` | `red` | Inventory | `red`, `none` | Inventory row color at stock zero; this takes priority. |

## Colors and CSS

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `chip_color_rgb` | `RGB color` | empty | All | Home Assistant color picker | Color of local browser chips. |
| `chip_color_default_rgb` | `RGB color` | empty | All | Home Assistant color picker | Color of standard chips configured on the card. |
| `chip_color_global_rgb` | `RGB color` | empty | All | Home Assistant color picker | Color of global chips loaded from a text file. |
| `chip_color_dish_rgb` | `RGB color` | empty | All | Home Assistant color picker | Color of dish chips. |
| `highlight_color_rgb` | `RGB color` | empty | All | Home Assistant color picker | Color of highlighted chips. |
| `chip_color` | `string` | empty; fallback `rgba(100,100,100,0.3)` | All | CSS color | Expert override for local browser chips, for example `red`, `#2196f3`, `rgba(100,100,100,0.3)`, or `var(--primary-color)`. |
| `chip_color_default` | `string` | empty; fallback `rgba(100,100,255,0.3)` | All | CSS color | Expert override for standard chips. |
| `chip_color_global` | `string` | empty; fallback `rgba(100,100,100,0.3)` | All | CSS color | Expert override for global chips. |
| `highlight_color` | `string` | empty; fallback `#D9534F` | All | CSS color | Expert override for highlighted chips. |
| `chip_color_dish` | `string` | empty; fallback `#745E3D` | All | CSS color | Expert override for dish chips. |
| `own_css` | `string` | empty | All | valid CSS | Here you can enter your own CSS code to customize the card. Example: '.card { background: transparent; }'. For multi-line CSS, use the pipe symbol '\|' on the first line without any additional code. If you prefer to write the CSS in a single line, use double "quotes" before and after the code. Warning: Invalid CSS may cause the card to display incorrectly. |

The `*_rgb` values are written by the visual color pickers. A non-empty expert value such as `chip_color` takes priority over its matching picker value. Leave the expert field empty to use the picker; when both are empty, the card uses its built-in color.

## Export

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `show_export_button_pdf` | `boolean` | `false` | Shopping | — | Shows the PDF Export button on the bottom. With the PDF-Export function, you can download the current todo list as an PDF file for offline use. |
| `show_export_button` | `boolean` | `false` | Shopping | — | Shows the HTML Export button on the bottom. With the HTML-Export function, you can download the current todo list as an HTML file for offline use. |
| `longlived_token` | `string` | empty | Shopping | — | A long-lived access token for persistent authentication with Home Assistant. It can be created in the user profile under 'Security → Long-Lived Access Tokens'. Warning: Treat this token confidentially as it grants full access to your system. Also note that if HTTP is used instead of HTTPS, the token is transmitted unencrypted and is therefore insecure. |
| `external_url` | `string` | empty | Shopping | — | The (external) URL of your Home Assistant installation (e.g. 'https://my-ha.duckdns.org:8123'). This is required if you use the export function to synchronize items later with Home Assistant. If you do not provide a URL here, the URL from which the dashboard was accessed during export will be used. |

## Notifications

| YAML key | Type | Default | Mode(s) | Accepted values | Description |
| --- | --- | --- | --- | --- | --- |
| `notify_entity` | `entity ID` | empty | Shopping, Inventory | `notify.*` | Home Assistant notify entity used by the Standard Notify channel. |
| `notify_change_mode` | `string` | `off` | Shopping, Inventory | `off`, `change`, `full`, `change_and_full` | Automatic Standard Notify output: disabled, collected changes, complete list, or both. |
| `notify_on_done` | `boolean` | `false` | Shopping, Inventory | — | Include changes that mark an item as completed. |
| `notify_include_manual` | `boolean` | `true` | Shopping, Inventory | — | Include this channel when the card's message button sends the complete list. |
| `notify_format` | `string` | `plain` | Shopping, Inventory | `plain`, `html` | Output format for Standard Notify. Existing configurations without this setting retain the earlier HTML behavior. |
| `notify_delay` | `number` (0–300) | `0` | Shopping, Inventory | — | Seconds to wait after a change. Further changes restart this channel's countdown and are collected into the same notification. |
| `ntfy_entity` | `entity ID` | empty | Shopping, Inventory | ntfy `notify.*` entity | Topic entity created by the Home Assistant ntfy integration. The visual editor filters the selector to ntfy entities. |
| `ntfy_change_mode` | `string` | `off` | Shopping, Inventory | `off`, `change`, `full`, `change_and_full` | Automatic ntfy output. |
| `ntfy_on_done` | `boolean` | `false` | Shopping, Inventory | — | Include changes that mark an item as completed. |
| `ntfy_include_manual` | `boolean` | `true` | Shopping, Inventory | — | Include ntfy when the message button sends the complete list. |
| `ntfy_format` | `string` | `markdown` | Shopping, Inventory | `plain`, `markdown` | Send ntfy content as plain text or converted Markdown without raw HTML category tags. |
| `ntfy_delay` | `number` (0–300) | `0` | Shopping, Inventory | — | Independent ntfy delay and batching period in seconds. |
| `notify_entity_smtp` | `string` | empty | Shopping, Inventory | service name without `notify.` | Name assigned to the SMTP notify platform in `configuration.yaml`, for example `email_notification`. |
| `email_change_mode` | `string` | `off` | Shopping, Inventory | `off`, `change`, `full`, `change_and_full` | Automatic SMTP email output. |
| `email_on_done` | `boolean` | `false` | Shopping, Inventory | — | Include changes that mark an item as completed. |
| `email_include_manual` | `boolean` | `true` | Shopping, Inventory | — | Include email when the message button sends the complete list. |
| `email_delay` | `number` (0–300) | `0` | Shopping, Inventory | — | Independent email delay and batching period in seconds. Email output is always HTML. |

## Category merge values

`category_merge_mode` uses `local`, `global`, and `dynamic` as source names. The order in the value is the priority order. Every source selection is available unsorted, with `_sorted` (sort within each source), and with `_sorted_total` (sort the complete merged result).

One source: `local_only`, `global_only`, `dynamic_only`, plus their `_sorted` forms.

Two sources: `local_global`, `local_dynamic`, `global_dynamic`, `global_local`, `dynamic_local`, `dynamic_global`, each also with `_sorted` and `_sorted_total`.

Three sources: every order of `local`, `global`, and `dynamic`, each also with `_sorted` and `_sorted_total`. The visual editor lists every valid value. See [Categories](Categories#category-sources-and-merge-order).

## YAML-only compatibility options

| YAML key | Type | Default | Description |
| --- | --- | --- | --- |
| `list_reload_time` | `number` (1–3600) | `10` | Seconds between To-do remaining-time refreshes. |
| `sort_items` | `boolean` | `true` | Legacy sorting switch. Used only when `sort_mode` is absent: `true` means `alpha`, `false` means `none`. |
| `inventory_highlight_zero` | `boolean` | `true` | Legacy zero-stock switch. Use `inventory_mark_zero` in new configurations. |
| `notify_on_change` | `boolean` | `false` | Legacy shared automatic-notification switch. Used as a fallback for Standard Notify and Email when their channel-specific modes are absent. |
| `notify_on_change_all` | `boolean` | `false` | With `notify_on_change`, selects `change_and_full` instead of `change`. |
| `notify_on_change_time` | `number` (0–300) | `0` | Legacy shared delay used as a fallback for Standard Notify and Email. |

## Structured fields

- `categories`: see [Categories](Categories#local-categories).
- `dishes`: see [Dishes](Dishes).
- `own_css`: CSS inserted into the card shadow root. Invalid CSS can make the card unusable; add only selectors you understand.

## Related guides

- [Card configuration](Card-Configuration)
- [Visual editor reference](Visual-Editor-Reference)
- [Shopping-list mode](Shopping-List-Mode)
- [To-do mode](To-do-Mode)
- [Inventory mode](Inventory-Mode)
- [EAN scanner](EAN-Scanner)
- [ISL transfer](EAN-Transfer)
