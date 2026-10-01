# Visual Editor Reference

This page mirrors the sections and controls in the Home Assistant visual card editor for **3.2.0-BETA-9.6**. Open a section to see every setting, its purpose, its control and default, the modes where it applies, and the corresponding YAML key.

The visual editor remains the easiest way to configure the card. This page is intended as a preview and explanation of what is available. For a compact technical list and the YAML-only compatibility keys, use the [Configuration Reference](Configuration-Reference).

<details>
<summary><strong>General settings</strong> — Entity, mode, title, layout, visible controls, Bubble Card support and diagnostics.</summary>

Entity, mode, title, layout, visible controls, Bubble Card support and diagnostics.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **To-Do-List (Entity)** | If no Entity is selected, Home Assistant's default shopping list will be used automatically. However, this list does not have a due date function and should therefore only be used in 'Shopping List' mode, not in 'To-Do List' mode. | Entity selector. Default: **automatically detected shopping-list entity**. | All | `entity` |
| **Mode** | Sets how the card is used. Shopping List provides quantities, categories and shopping features without due dates. To-do manages tasks with due dates and recurrence but hides quantity, plus/minus and export controls. Inventory tracks stock in a To-do list, keeps entries at stock 0, and adds booking modes. The original Home Assistant Shopping List does not support due dates. | Dropdown. Default: **Shopping list (`shopping`)**.<br>Choices:<br>Shopping list (`shopping`)<br>To-do list (`todo`)<br>Inventory (`inventory`) | All | `mode` |
| **Title** | The title for the card. Leave empty to hide it | Text field. Default: **empty**. | All | `title` |
| **Title Icon** | Displays the selected icon before the title. | Icon selector. Default: **empty**. | All | `title_icon` |
| **Show next due date in ToDo mode** | Displays the next due date of all items from all categories under the title when in ToDo mode, provided a title is set. Expired items are not shown here; they are indicated by an exclamation mark to the right of the name. | Switch. Default: **On**. | To-do | `show_title_info` |
| **Show icon for next due date** | Displays a calendar icon before the due date as a visual highlight. | Switch. Default: **On**. | To-do | `show_title_info_icon` |
| **Show an exclamation mark for due items** | Shows an exclamation mark in the title while in To-Do mode if there are due items in any category. | Switch. Default: **On**. | To-do | `show_title_exclamation_mark` |
| **Input row position** | Determines whether the input mask (quantity, item, button) is displayed above or below the entries. | Dropdown. Default: **Top (`top`)**.<br>Choices:<br>Top (`top`)<br>Bottom (`bottom`) | All | `input_row_position` |
| **Button row position** | Determines whether the buttons (message, clear, export) are displayed top or bottom. | Dropdown. Default: **Bottom (`bottom`)**.<br>Choices:<br>Top (`top`)<br>Bottom (`bottom`) | All | `option_row_position` |
| **Show quantity box** | Shows the small quantity input box (top left) or hides it. | Switch. Default: **On**. | Shopping, Inventory | `show_quantity_box` |
| **Show input mask** | Shows the full input mask (quantity + text + add button). Useful to restrict input to predefined chips. | Switch. Default: **On**. | All | `show_input_mask` |
| **Show add button** | Shows the Add button. If hidden, press Enter to add an item. | Switch. Default: **On**. | All | `show_submit_button` |
| **Show QR Scanner Button (only with https)** | Displays the QR scanner button. Allows scanning one or multiple items at once via QR code. For multiple items, each item must be on a separate line. Quantities can be specified in parentheses, e.g., 'Bananas (6)'. You must access Home Assistant via a https:// connection. | Switch. Default: **Off**. | All | `show_qrscan_button` |
| **Show admin options button** | Displays an admin options button, which opens a dialog to copy browser chips, dynamic categories, and manually assigned items. | Switch. Default: **On**. | All | `show_admin_button` |
| **Show message button** | Displays a message button that sends the complete list through every configured notification channel whose manual-send option is enabled. | Switch. Default: **Off**. | Shopping, Inventory | `show_message_button` |
| **Show 'clear completed' button** | Displays a button to clear all completed items from the list. | Switch. Default: **On**. | All | `show_clear_button` |
| **Hint text below the input field** | Text shown below the input field for tips or explanations. HTML is allowed. Use a single space to hide the field. | Text field. Default: **localized hint text**. | All | `sub_text` |
| **Bubble PopUp Card - Mode** | Enable this option if you want to use the card in the Bubble PopUp Card. In the Bubble Card, `background_update: true` and `close_by_clicking_outside: false` must be set for the card to function correctly. | Switch. Default: **Off**. | All | `bubble_card` |
| **Debug mode** | Writes additional diagnostic messages to the browser console. Should stay disabled during normal use. | Switch. Default: **Off**. | All | `debug_mode` |

</details>

<details>
<summary><strong>Items</strong> — Sorting, quantities, completed entries, filters, descriptions, Inventory display and To-do warnings.</summary>

Sorting, quantities, completed entries, filters, descriptions, Inventory display and To-do warnings.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Mode after loading** | Inventory booking mode selected whenever the card is loaded. | Dropdown. Default: **No booking active (default) (`none`)**.<br>Choices:<br>No booking active (default) (`none`)<br>Stock in (`add`)<br>Stock out (`remove`)<br>Register (`register`)<br>Correct (`correct`) | Inventory | `inventory_default_action` |
| **Reset booking mode after inactivity (seconds)** | Seconds before a temporary booking mode returns to the configured start mode; 0 disables it. | Number field (minimum 0, maximum 3600, step 5). Default: **`0`**. | Inventory | `inventory_mode_timeout` |
| **Sort mode** | Controls how items are sorted: alphabetically, manually via drag-and-drop, by due date, or without additional sorting. | Dropdown. Default: **Alphabetical (A → Z) (`alpha`)**.<br>Choices:<br>Alphabetical (A → Z) (`alpha`)<br>Manual drag-and-drop (`manual`)<br>Sort by due date (ToDo) (`due`)<br>No additional sorting (`none`) | All | `sort_mode` |
| **To-do filter** | Sets the default filter for To-do items. This filter only applies in To-do mode. | Dropdown. Default: **All (`all`)**.<br>Choices:<br>All (`all`)<br>Today (`today`)<br>Overdue (`overdue`)<br>Overdue incl. today (`overdue_include_today`)<br>Upcoming (`upcoming`)<br>Dated (`dated`)<br>Undated (`undated`) | To-do | `todo_filter` |
| **Show To-do filter menu** | Shows a filter button in the button row while in To-do mode. Users can temporarily change the filter there or remember it per list in the browser. | Switch. Default: **Off**. | To-do | `show_todo_filter_menu` |
| **Position of item quantity** | Determines whether quantity is shown at the start ('10× Butter') or at the end ('Butter (10)'). Affects new entries only. | Dropdown. Default: **Quantity at end, e.g. 'Butter (10)' (`end`)**.<br>Choices:<br>Quantity at beginning, e.g. '10x Butter' (`beginning`)<br>Quantity at end, e.g. 'Butter (10)' (`end`) | Shopping, Inventory | `quantity` |
| **Completed items** | Controls how completed (checked) items are displayed: shown, hidden, or moved to the end. | Dropdown. Default: **Show completed items (`show`)**.<br>Choices:<br>Show completed items (`show`)<br>Hide completed items (`hide`)<br>Show completed items at the end of the category (`end`) | All | `acknowledged` |
| **Ask for confirmation when deleting items** | Enables a confirmation dialog when deleting items to prevent accidental deletions. | Switch. Default: **On**. | All | `acknowledge_deletion` |
| **Show Plus / Minus Buttons (Only in 'Shopping List' mode)** | Shows the Plus / Minus Buttons to increase / decrease the quantity. (Not available in 'To-Do List' mode). | Switch. Default: **On**. | Shopping, Inventory | `show_plus_minus` |
| **Show quantity 1** | Also display quantity '1'. If disabled, quantity 1 is omitted for new items. | Switch. Default: **Off**. | Shopping, Inventory | `show_quantity_one` |
| **Allow filtering items** | Allows filtering of the items in the list via the input field. | Switch. Default: **Off**. | All | `allow_filter` |
| **Allow suggestions** | Shows suggestions below the input field when the entered text matches an item assigned to a category. Clicking a suggestion adds it to the list. Alternatively, you can navigate through the suggestions using the arrow keys and confirm with Enter. | Switch. Default: **Off**. | All | `allow_suggestions` |
| **Show done (hidden) items in search results** | When filtering items in the list, this option ensures that completed (and hidden) items are also included in the search results. | Switch. Default: **On**. | All | `show_done_hidden_items_in_search` |
| **Capitalize first letter of items** | If enabled, the first letter in the input field will be automatically capitalized. | Switch. Default: **Off**. | All | `capitalize_first_letter` |
| **Show descriptions** | Shows the item description below the item name, if the selected To-do list supports descriptions. | Switch. Default: **Off**. | All | `show_descriptions` |
| **Group EAN variants** | Inventory mode only: Visually combines separately stored EAN and manual stock variants with the same name and category. The card switch can temporarily change the view. | Switch. Default: **On**. | Inventory | `inventory_group_variants` |
| **Show product details in the inventory list** | Show EAN product details as a second row in inventory lists. | Switch. Default: **On**. | Inventory | `inventory_show_product_details` |
| **Show minimum-stock status in categories** | Show the count of displayed items/groups below their effective minimum in each category. | Switch. Default: **On**. | Inventory | `inventory_show_category_minimum_status` |
| **To-do warning thresholds** | Warning lead times in minutes for recurring and date-only tasks. | Expandable subsection inside Items. | To-do | — |
| **Warning threshold for intervals in months** | Warning threshold for intervals in months, defined in minutes (Default: 1440 = 24 hours) | Number field (minimum 1, maximum 300000, step 1). Default: **`1440`**. | To-do | `todo_yellow_m` |
| **Warning threshold for intervals in days** | Warning threshold for intervals in days, defined in minutes (Default: 120 = 2 hours) | Number field (minimum 1, maximum 300000, step 1). Default: **`120`**. | To-do | `todo_yellow_d` |
| **Warning threshold for intervals in hours** | Warning threshold for intervals in hours, defined in minutes (Default: 10) | Number field (minimum 1, maximum 300000, step 1). Default: **`10`**. | To-do | `todo_yellow_h` |
| **Warning threshold for due dates without time** | Warning threshold for due dates without time, defined in minutes (Default: 120 = 2 hours) | Number field (minimum 1, maximum 300000, step 1). Default: **`120`**. | To-do | `todo_yellow_s` |

</details>

<details>
<summary><strong>EAN Scanner</strong> — EAN lookup sources, product display, scanner routing, the product database and EAN script output.</summary>

EAN lookup sources, product display, scanner routing, the product database and EAN script output.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Path to the text file with the local EAN list** | Example: /local/ean.txt, if the file is located in the www folder. Each line must contain an entry in the format 'EAN Name', e.g. '1234567890123 Test Item'. Supports EAN formats EAN-8, UPC (12), EAN-13, and GS1-14. | Text field. Default: **empty**. | Shopping, Inventory | `ean_file` |
| **Show brand from EAN data** | Append the EAN brand unless it already occurs in the product name. | Switch. Default: **Off**. | Shopping, Inventory | `show_ean_brand` |
| **Show product quantity from EAN data** | Append the package quantity from EAN product data. | Switch. Default: **Off**. | Shopping, Inventory | `show_ean_quantity` |
| **Create chips for scanned products** | Creates a local chip after adding a product recognized by EAN, provided that local chip creation is enabled globally. This applies to Bluetooth scanners, the camera, and manually entered EANs. | Switch. Default: **Off**. | Shopping, Inventory | `ean_create_chip` |
| **Enable removal mode by long press** | Hold the Add button for one second to activate removal mode. EAN scans then reduce the quantity of a matching item or remove it from the list. A normal click on the button or reloading the page ends the mode. The Add button must be visible. | Switch. Default: **Off**. | Shopping, Inventory | `ean_remove_mode` |
| **Use EAN database in search suggestions** | Adds unique product names from the EAN database to the normal search suggestions. Products can also be found by their EAN. Multiple EANs with the same product name are suggested only once. | Switch. Default: **Off**. | Shopping, Inventory | `ean_database_suggestions` |
| **Show EAN icon for assigned items** | Show a barcode badge for names that match saved EAN products. | Switch. Default: **Off**. | Shopping, Inventory | `show_ean_database_badge` |
| **Run EAN script** | Calls the selected Home Assistant script with the status and product data when an EAN event occurs. | Switch. Default: **Off**. | Shopping, Inventory | `ean_script_enabled` |
| **EAN script** | Home Assistant script called for EAN workflow events. | Entity selector. Default: **empty**. | Shopping, Inventory | `ean_script_entity` |
| **Bluetooth MAC address of the EAN scanner** | MAC address of the Bluetooth scanner whose events this card processes. Example: AA:FC:87:59:04:38. | Text field. Default: **empty**. | Shopping, Inventory | `ean_scanner_mac` |
| **To-do list used as EAN database** | Optional to-do list reserved exclusively for this feature. It stores learned EAN products and categories permanently across devices. Do not use this list for other entries. The standard Shopping List is unsuitable because it does not support descriptions. To disable the feature, remove the selected list from the configuration. | Entity selector. Default: **empty**. | Shopping, Inventory | `ean_database_entity` |

</details>

<details>
<summary><strong>Sync / Transfer</strong> — List-change script output and the persistent ISL transfer queue between cards.</summary>

List-change script output and the persistent ISL transfer queue between cards.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Send list changes to a script** | Enable structured list-change script calls. | Switch. Default: **Off**. | All | `list_script_enabled` |
| **List changes script** | Home Assistant script called for successful list changes. | Entity selector. Default: **empty**. | All | `list_script_entity` |
| **ISL transfer mode** | Controls whether this card sends resolved EAN scans through a shared ISL transfer list, receives scans for its own shopping list, or does both. Default: Disabled. | Dropdown. Default: **Disabled (default) (`disabled`)**.<br>Choices:<br>Disabled (default) (`disabled`)<br>Send scans (`send`)<br>Receive scans (`receive`)<br>Send and receive scans (`send_receive`) | Shopping, Inventory | `ean_transfer_mode` |
| **ISL transfer list** | Separate to-do list reserved exclusively as the persistent ISL transfer queue. It must not also be a shopping list or EAN database and must support descriptions. | Entity selector. Default: **empty**. | Shopping, Inventory | `ean_transfer_entity` |
| **Target shopping list** | Used only by Send scans and Send and receive scans. This setting is ignored in the other modes. | Entity selector. Default: **empty**. | Shopping, Inventory | `ean_transfer_target_entity` |
| **Scan actions to transfer** | Controls whether add scans, removal scans, or both are transferred to the target shopping list. Database fill mode always remains local. Default: Add and remove. | Dropdown. Default: **Add and remove (default) (`both`)**.<br>Choices:<br>Add only (`add`)<br>Remove only (`remove`)<br>Add and remove (default) (`both`) | Shopping, Inventory | `ean_transfer_actions` |
| **Default removal behavior** | 1:1 transfers every quantity actually removed. Minimum stock transfers only when the remaining stock reaches or falls below the threshold. Product values in the EAN database override this default. Default: 1:1. | Dropdown. Default: **Transfer 1:1 (default) (`one_to_one`)**.<br>Choices:<br>Transfer 1:1 (default) (`one_to_one`)<br>Minimum stock (`minimum`)<br>No automatic transfer (`off`) | Shopping, Inventory | `ean_transfer_remove_behavior` |
| **Default minimum stock** | Optional card default for Minimum stock mode. Without a value, products without their own minimum do not transfer automatically. | Number field (minimum 0, step 1). Default: **empty**. | Shopping, Inventory | `ean_transfer_default_minimum_stock` |
| **Items without an EAN assignment** | Controls removals for inventory variants without an EAN. Use minimum stock takes the manual variant value or falls back to the card default. This applies only while removal transfers are enabled. Default: Do not transfer. | Dropdown. Default: **Do not transfer (default) (`off`)**.<br>Choices:<br>Transfer 1:1 (`one_to_one`)<br>Use minimum stock (`minimum`)<br>Always ask (`ask`)<br>Do not transfer (default) (`off`) | Shopping, Inventory | `ean_transfer_non_ean` |
| **Always transfer grouped items by name** | When enabled, removals from grouped inventory items are transferred using only the shared item name and category. The selected variant's EAN, brand, package quantity and image are not sent to the target list. Default: Off. | Switch. Default: **Off**. | Shopping, Inventory | `ean_transfer_grouped_as_name` |

</details>

<details>
<summary><strong>Chips</strong> — Quick-add sources, placement, behavior, colors and filtering.</summary>

Quick-add sources, placement, behavior, colors and filtering.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Allow local chips** | Local chips are stored only in the browser and are not synced to other devices. They will be lost when the browser cache is cleared. | Switch. Default: **On**. | All | `local_chips` |
| **Chip position** | Controls where chips are displayed (auto: bottom on phones, right on desktop/tablet, or use fixed positions). | Dropdown. Default: **Automatic Right / Bottom (depends on screen size) (`auto`)**.<br>Choices:<br>Automatic Right / Bottom (depends on screen size) (`auto`)<br>Automatic Panel / Bottom (depends on screen size) (`auto_panel`)<br>Always at bottom (`bottom`)<br>Always at right (`right`)<br>Right, multi-column (panel mode only) (`full`)<br>No chips (hide chips) (`none`) | All | `chips_position` |
| **Chip width - Only for '(Auto) Panel Mode'** | Width of the chip container in pixels. Only applies when '(Auto) Panel Mode' is selected. | Number field (minimum 100, maximum 800, step 10). Default: **`300`**. | All | `chips_width` |
| **Chip click behavior** | Determines whether chips add items on single-click or double-click. Repeated clicks increase quantity by 1. | Dropdown. Default: **Click (`single`)**.<br>Choices:<br>Click (`single`)<br>Double-click (`dblclick`) | All | `chip_click` |
| **Combine chips** | Determines how global, standard and browser chips are combined and displayed. | Dropdown. Default: **Combine standard and browser chips (default) (`combined`)**.<br>Choices:<br>Combine standard and browser chips (default) (`combined`)<br>Standard chips first, then browser chips (`standard_first`)<br>Browser chips first, then standard chips (`browser_first`)<br>Global chips only (from text file) (`global_only`)<br>All chips combined (global, standard, browser) (`global_combined`) | All | `chip_merge` |
| **Generate chips from categorie items** | Automatically generates chips based on items assigned to a category. Each category is displayed as a collapsible chip, provided the category contains at least one item. | Switch. Default: **Off**. | All | `show_category_chips` |
| **Show 'Add all' chip** | Shows an 'All' chip inside expanded category chips. It opens a selection dialog so all or selected category items can be added at once. | Switch. Default: **Off**. | All | `show_category_add_all` |
| **Default chips (comma or semicolon separated)** | Defines default chips, e.g. 'Milk,Eggs,Bread'. | Text field. Default: **empty**. | All | `chips` |
| **Highlight words** | List of words that should be highlighted in chips (by background). Enter as comma- or semicolon-separated list, e.g. 'Butter,Bananas,Flour'. | Text field. Default: **empty**. | All | `highlight_words` |
| **Use category colors** | If a chip is assigned as an 'item' to a category and that category has a color defined, the chip will be displayed in the category's color. The order of color priority is: Highlight > Category > Global > Standard > Browser. | Switch. Default: **On**. | All | `chips_with_cat_color` |
| **Allow filtering chips** | Allows filtering of chips via the input field. | Switch. Default: **Off**. | All | `allow_filter_chips` |
| **Path to the text file with the global chips** | Example: /local/chips.txt if the file is located in the www folder. One chip per line is required. | Text field. Default: **empty**. | All | `chip_file` |

</details>

<details>
<summary><strong>Categories</strong> — Local, global and dynamic category sources, assignment, headers and merge order.</summary>

Local, global and dynamic category sources, assignment, headers and merge order.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Categories** | Categories allow you to automatically group items. Each category starts with - name: <CategoryName> and contains a list of keywords under items. Example: - name: Fruits items: - Strawberries - Plums - Pears - Bananas. Optionally, each category can have an icon (e.g., mdi:apple) and a background color bgcolor (e.g., #247645). Any item that matches one of the keywords will be automatically assigned to this category. When creating a new card, a default template is added for reference. | YAML/object editor. Default: **empty**. | All | `categories` |
| **Show Category PopUp** | If this option is enabled, a pop-up will appear when adding a new item, allowing you to select a category for the item. | Switch. Default: **On**. | All | `show_cat_popup` |
| **Show item count in categories** | If enabled, the number of items in each category is displayed next to the category name. In Inventory mode, each displayed variant or group counts once. In To-do mode, the count is inverted; the number before '/' contains only entries that are not yet due. (Example: 3/5 means that 3 of 5 entries are not yet due.) | Switch. Default: **On**. | All | `show_cat_count` |
| **Hide item count when all items are done** | If this option is enabled, the item count will be hidden for categories where all items are marked as completed. | Switch. Default: **Off**. | All | `hide_cat_count_all_done` |
| **Show next due in category** | If this option is enabled, the next due date will be displayed under the category name in To-Do mode. This way, you can see at a glance when the next item in this category is due. | Switch. Default: **On**. | To-do | `show_cat_next_due` |
| **Show bigger Icon** | If the next due date is displayed, this option allows enlarging the icon so that it fits better visually. | Switch. Default: **On**. | To-do | `cat_double_sized_icon` |
| **Show an exclamation mark for due items** | Shows an exclamation mark in the category while in To-Do mode if there are due items in that category. | Switch. Default: **On**. | To-do | `show_cat_exclamation_mark` |
| **Allow dynamic Categories** | Dynamic categories make it possible to assign items to categories that are not predefined, even from outside the card (e.g. through automations in the format: ‘@Category@ Item’). Additionally, new categories can be created when adding items through the card. These categories remain available until the last item in the category has been removed. | Switch. Default: **Off**. | All | `allow_dynamic_categories` |
| **Category display** | Show category headings, hide them while retaining category order, or globally sort the list. | Dropdown. Default: **Grouped with headers (default) (`grouped`)**.<br>Choices:<br>Grouped with headers (default) (`grouped`)<br>Hide headers – preserve category order (`hidden_category_order`)<br>Hide headers – sort the complete list (`hidden_global_order`) | All | `category_display` |
| **Category merge mode** | Select and order local, global and dynamic category sources. | Dropdown. Default: **[1] Only Local Categories (`local_only`)**. See the complete choice list below. | All | `category_merge_mode` |
| **Path to the text file with the global categories** | Example: /local/categories.txt if the file is located in the www folder. For file format, refer to the documentation. | Text field. Default: **empty**. | All | `category_file` |

<details>
<summary>Category merge mode choices</summary>

| Visible choice | YAML value |
| --- | --- |
| [1] Only Local Categories (default) | `local_only` |
| [1] Only Local Categories (sorted) | `local_only_sorted` |
| [1] Only Global Categories (from file) | `global_only` |
| [1] Only Global Categories (sorted) | `global_only_sorted` |
| [1] Only Dynamic Categories | `dynamic_only` |
| [1] Only Dynamic Categories (sorted) | `dynamic_only_sorted` |
| [2] Local → Global | `local_global` |
| [2] Local → Global (sorted) | `local_global_sorted` |
| [2] Local + Global (fully sorted) | `local_global_sorted_total` |
| [2] Local → Dynamic | `local_dynamic` |
| [2] Local → Dynamic (sorted) | `local_dynamic_sorted` |
| [2] Local + Dynamic (fully sorted) | `local_dynamic_sorted_total` |
| [2] Global → Dynamic | `global_dynamic` |
| [2] Global → Dynamic (sorted) | `global_dynamic_sorted` |
| [2] Global + Dynamic (fully sorted) | `global_dynamic_sorted_total` |
| [2] Global → Local | `global_local` |
| [2] Global → Local (sorted) | `global_local_sorted` |
| [2] Global + Local (fully sorted) | `global_local_sorted_total` |
| [2] Dynamic → Local | `dynamic_local` |
| [2] Dynamic → Local (sorted) | `dynamic_local_sorted` |
| [2] Dynamic + Local (fully sorted) | `dynamic_local_sorted_total` |
| [2] Dynamic → Global | `dynamic_global` |
| [2] Dynamic → Global (sorted) | `dynamic_global_sorted` |
| [2] Dynamic + Global (fully sorted) | `dynamic_global_sorted_total` |
| [3] Local → Global → Dynamic | `local_global_dynamic` |
| [3] Local → Global → Dynamic (sorted) | `local_global_dynamic_sorted` |
| [3] Local + Global + Dynamic (fully sorted) | `local_global_dynamic_sorted_total` |
| [3] Local → Dynamic → Global | `local_dynamic_global` |
| [3] Local → Dynamic → Global (sorted) | `local_dynamic_global_sorted` |
| [3] Local + Dynamic + Global (fully sorted) | `local_dynamic_global_sorted_total` |
| [3] Global → Local → Dynamic | `global_local_dynamic` |
| [3] Global → Local → Dynamic (sorted) | `global_local_dynamic_sorted` |
| [3] Global + Local + Dynamic (fully sorted) | `global_local_dynamic_sorted_total` |
| [3] Global → Dynamic → Local | `global_dynamic_local` |
| [3] Global → Dynamic → Local (sorted) | `global_dynamic_local_sorted` |
| [3] Global + Dynamic + Local (fully sorted) | `global_dynamic_local_sorted_total` |
| [3] Dynamic → Local → Global | `dynamic_local_global` |
| [3] Dynamic → Local → Global (sorted) | `dynamic_local_global_sorted` |
| [3] Dynamic + Local + Global (fully sorted) | `dynamic_local_global_sorted_total` |
| [3] Dynamic → Global → Local | `dynamic_global_local` |
| [3] Dynamic → Global → Local (sorted) | `dynamic_global_local_sorted` |
| [3] Dynamic + Global + Local (fully sorted) | `dynamic_global_local_sorted_total` |

</details>

</details>

<details>
<summary><strong>Dishes</strong> — Reusable groups of shopping items.</summary>

Reusable groups of shopping items.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Confirm dishes before adding** | When enabled, clicking a dish opens a selection dialog. When disabled, all dish items are added immediately. | Switch. Default: **On**. | Shopping | `dishes_confirm_add` |
| **Dishes** | With dishes you can add multiple items at once. Each dish starts with - name: <Dish> and contains a list of items under 'items'. Example: - name: McDonalds items: - Cheeseburger - BigMac (2) - Fries - Hamburger (4). Each dish can optionally have a background color (bgcolor, e.g. #247645). For more information about the structure, please check the documentation. | YAML/object editor. Default: **empty**. | Shopping | `dishes` |

</details>

<details>
<summary><strong>Font sizes</strong> — Text sizes for the title, category headings, list rows and chips.</summary>

Text sizes for the title, category headings, list rows and chips.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Title font size (px)** | Sets the font size for the title. Default: 16px. | Number field (minimum 8, maximum 30, step 1). Default: **`16`**. | All | `title_font_size` |
| **Category font size (px)** | Sets the font size for categories in the list. Default: 16px. | Number field (minimum 8, maximum 30, step 1). Default: **`16`**. | All | `cat_font_size` |
| **List item font size (px)** | Sets the font size for items in the list. Default: 14px. | Number field (minimum 8, maximum 30, step 1). Default: **`14`**. | All | `list_font_size` |
| **Chip font size (px)** | Sets the font size for the quick-selection chips. Default: 12px. | Number field (minimum 8, maximum 30, step 1). Default: **`12`**. | All | `chip_font_size` |

</details>

<details>
<summary><strong>Color settings</strong> — Inventory stock highlighting, chip colors, word highlighting and custom CSS.</summary>

Inventory stock highlighting, chip colors, word highlighting and custom CSS.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Inventory stock marking** | Select the row color for stock above, equal to, or below its effective minimum and for stock zero. | Expandable subsection inside Color settings. | Inventory | — |
| **Above minimum stock** | Inventory row color when stock is above an effective minimum. | Dropdown. Default: **No highlighting (`none`)**.<br>Choices:<br>No highlighting (`none`)<br>Green (`green`) | Inventory | `inventory_mark_above_minimum` |
| **Equal to minimum stock** | Inventory row color when stock equals an effective minimum. | Dropdown. Default: **No highlighting (`none`)**.<br>Choices:<br>No highlighting (`none`)<br>Orange (`orange`)<br>Red (`red`)<br>Green (`green`) | Inventory | `inventory_mark_at_minimum` |
| **Below minimum stock** | Inventory row color when stock is below an effective minimum. | Dropdown. Default: **Orange (`orange`)**.<br>Choices:<br>Orange (`orange`)<br>Red (`red`)<br>No highlighting (`none`) | Inventory | `inventory_mark_below_minimum` |
| **Stock 0** | Inventory row color at stock zero; this takes priority. | Dropdown. Default: **Red (`red`)**.<br>Choices:<br>Red (`red`)<br>No highlighting (`none`) | Inventory | `inventory_mark_zero` |
| **Color of local (browser) chips** | Hex or rgba color code for local (browser) chips, e.g. '#2196f3' or 'rgba(100,100,100,0.3)'. | Text field. Default: **`rgba(100,100,100,0.3)`**. | All | `chip_color` |
| **Color of standard chips** | Hex or rgba color code for standard chips, e.g. '#2196f3' or 'rgba(100,100,255,0.3)'. | Text field. Default: **`rgba(100,100,255,0.3)`**. | All | `chip_color_default` |
| **Color of global (text file) chips** | Hex or rgba color code for global (text file) chips, e.g. '#2196f3' or 'rgba(100,100,100,0.3)'. | Text field. Default: **`rgba(100,100,100,0.3)`**. | All | `chip_color_global` |
| **Highlight color** | Hex or rgba color code for highlighted words. Examples: '#D9534F', 'rgba(255,0,0,0.5)', 'red'. | Text field. Default: **`#D9534F`**. | All | `highlight_color` |
| **Color of dishes chips** | Hex or rgba color code for dishes chips, e.g. '#745E3D' or 'rgba(100,100,255,0.3)'. | Text field. Default: **`#745E3D`**. | All | `chip_color_dish` |
| **Own CSS Code** | Here you can enter your own CSS code to customize the card. Example: '.card { background: transparent; }'. For multi-line CSS, use the pipe symbol '\\|' on the first line without any additional code. If you prefer to write the CSS in a single line, use double "quotes" before and after the code. Warning: Invalid CSS may cause the card to display incorrectly. | YAML/object editor. Default: **empty**. | All | `own_css` |

</details>

<details>
<summary><strong>Export options</strong> — HTML and PDF export plus the connection settings used by interactive HTML exports.</summary>

HTML and PDF export plus the connection settings used by interactive HTML exports.

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Show PDF Export button** | Shows the PDF Export button on the bottom. With the PDF-Export function, you can download the current todo list as an PDF file for offline use. | Switch. Default: **Off**. | Shopping | `show_export_button_pdf` |
| **Show HTML Export button** | Shows the HTML Export button on the bottom. With the HTML-Export function, you can download the current todo list as an HTML file for offline use. | Switch. Default: **Off**. | Shopping | `show_export_button` |
| **Long-Lived Access Token (for access via export file)** | A long-lived access token for persistent authentication with Home Assistant. It can be created in the user profile under 'Security → Long-Lived Access Tokens'. Warning: Treat this token confidentially as it grants full access to your system. Also note that if HTTP is used instead of HTTPS, the token is transmitted unencrypted and is therefore insecure. | Text field. Default: **empty**. | Shopping | `longlived_token` |
| **(External) URL of Home Assistant (for access via export file)** | The (external) URL of your Home Assistant installation (e.g. 'https://my-ha.duckdns.org:8123'). This is required if you use the export function to synchronize items later with Home Assistant. If you do not provide a URL here, the URL from which the dashboard was accessed during export will be used. | Text field. Default: **empty**. | Shopping | `external_url` |

</details>

<details>
<summary><strong>Notifications</strong> — Manual and automatic Home Assistant notifications.</summary>

The section contains three expandable and independently configured channels. The message button sends the complete list through every configured channel for which manual sending is enabled.

### Standard Notify

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **Notify entity** | Home Assistant notify entity, for example a Companion App or Telegram entity. | Entity selector. Default: **empty**. | Shopping, Inventory | `notify_entity` |
| **Automatic notifications** | Select what is sent after changes made through this card. | Fixed dropdown: **Off**, **Change only**, **Full list**, **Change and full list**. Default: **Off**. | Shopping, Inventory | `notify_change_mode` |
| **Also notify when completed** | Includes changes that mark an item as completed. | Switch. Default: **Off**. | Shopping, Inventory | `notify_on_done` |
| **Include when sending manually** | Includes this channel when the message button sends the complete list. | Switch. Default: **On**. | Shopping, Inventory | `notify_include_manual` |
| **Message format** | Removes formatting for plain-text providers or retains the card's HTML. | Fixed dropdown: **Plain text**, **HTML**. Default: **Plain text**. | Shopping, Inventory | `notify_format` |
| **Delay (seconds)** | Restarts this channel's countdown after each further change and combines the collected changes. | Number field, 0–300. Default: **0**. | Shopping, Inventory | `notify_delay` |

### ntfy

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **ntfy Notify entity** | Topic entity created by the Home Assistant ntfy integration. | Entity selector filtered to ntfy. Default: **empty**. | Shopping, Inventory | `ntfy_entity` |
| **Automatic notifications** | Select what is sent after changes made through this card. | Fixed dropdown: **Off**, **Change only**, **Full list**, **Change and full list**. Default: **Off**. | Shopping, Inventory | `ntfy_change_mode` |
| **Also notify when completed** | Includes changes that mark an item as completed. | Switch. Default: **Off**. | Shopping, Inventory | `ntfy_on_done` |
| **Include when sending manually** | Includes ntfy when the message button sends the complete list. | Switch. Default: **On**. | Shopping, Inventory | `ntfy_include_manual` |
| **Message format** | Sends clean plain text or ntfy-compatible Markdown without raw HTML tags. | Fixed dropdown: **Plain text**, **Markdown**. Default: **Markdown**. | Shopping, Inventory | `ntfy_format` |
| **Delay (seconds)** | Independent ntfy delay and batching period. | Number field, 0–300. Default: **0**. | Shopping, Inventory | `ntfy_delay` |

### Email

| Setting | Description | Control and choices | Mode(s) | YAML key |
| --- | --- | --- | --- | --- |
| **SMTP notify entry name** | Service name assigned to the SMTP notify platform in `configuration.yaml`, for example `email_notification`; omit `notify.`. | Text field. Default: **empty**. | Shopping, Inventory | `notify_entity_smtp` |
| **Automatic notifications** | Select what is sent after changes made through this card. | Fixed dropdown: **Off**, **Change only**, **Full list**, **Change and full list**. Default: **Off**. | Shopping, Inventory | `email_change_mode` |
| **Also notify when completed** | Includes changes that mark an item as completed. | Switch. Default: **Off**. | Shopping, Inventory | `email_on_done` |
| **Include when sending manually** | Includes email when the message button sends the complete list. | Switch. Default: **On**. | Shopping, Inventory | `email_include_manual` |
| **Delay (seconds)** | Independent email delay and batching period. Email output is always HTML. | Number field, 0–300. Default: **0**. | Shopping, Inventory | `email_delay` |

See [Exports and Notifications](Exports-and-Notifications) for setup examples, notification modes, ntfy topics and compatibility with earlier configurations.

</details>

## Notes

- Settings for another mode can remain in YAML but have no useful effect until that mode is selected.
- Home Assistant displays `categories`, `dishes`, and `own_css` as YAML/object editors inside the visual editor.
- `category_merge_mode` has many choices because it represents every source order and sorting strategy. The visible labels explain the selected order; [Categories](Categories#category-sources-and-merge-order) explains the pattern.
- Admin Options are runtime tools rather than card configuration. See [Admin Options](Admin-Options).
