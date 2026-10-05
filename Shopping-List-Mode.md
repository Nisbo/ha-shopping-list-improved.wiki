# Shopping List Mode

Shopping-list mode adds quantities, categories and quick controls to a Home Assistant To-do list. It is the default card mode.

```yaml
type: custom:ha-shopping-list-improved
entity: todo.einkaufsliste
mode: shopping
```

## Adding items

Enter a name, optionally select a quantity, and press **Add** or Enter. When an active item with the same normalized name already exists, the card increases its quantity instead of intentionally creating another visible row.

The quantity can be stored at the beginning or end:

```yaml
quantity: beginning  # 3× Milk
```

```yaml
quantity: end        # Milk (3)
```

Use `show_quantity_one: true` to display quantity one explicitly. The plus and minus controls change one unit at a time. Decreasing the last unit removes the active item after confirmation when deletion confirmation is enabled.

## Editing and completing

Open an item to change its name, category and, where supported, its description. The editor also provides direct quantity controls. Marking an item as completed keeps it in the Home Assistant list; `acknowledged` controls whether completed entries remain visible, move to the end, or are hidden.

The **Clear completed** button removes every completed entry from the selected list. Hide the button with `show_clear_button: false` when another client depends on completed entries.

## Buy only when on sale

The item editor provides **Buy only when on sale** for Shopping-list entries. Marked items receive an **On sale** badge in the list. The marker belongs to the shopping entry as a whole, including entries whose name matches one or more EAN products; it is not separate EAN product data and is not used in Inventory or To-do mode.

The feature is visible by default. It can be hidden per card:

```yaml
shopping_offer_only_enabled: false
```

Disabling the option hides both the editor control and the badge. Existing markings remain stored and appear again when the option is re-enabled. ISL transfer does not copy the marking to another list. The [list-change script](List-Script-Output) receives `offer_only` and reports a separate `offer_only_changed` event when the value changes.

## Search and suggestions

- `allow_filter: true` filters the visible list while typing. Matching EAN items can also be found by their stored original product name or brand.
- `allow_suggestions: true` displays matching configured category items.
- `ean_database_suggestions: true` also searches saved names, original product names, brands, and complete EAN values from the EAN database.
- `show_done_hidden_items_in_search: true` includes completed entries in list filtering.

Selecting a suggestion adds it through the normal card workflow. Suggestions can be selected with the mouse or with the arrow keys and Enter.

## Categories and quick actions

Items can be assigned automatically or manually to [categories](Categories). [Chips](Chips) add frequent products quickly, and [dishes](Dishes) add several configured products together.

Category headers can be shown, hidden while retaining category order, or hidden while globally sorting the complete list.

## EAN products

EAN values can be typed into the item field, scanned with the camera button, or received from a supported Bluetooth scanner. Product lookup and the optional database are described under [EAN Scanner](EAN-Scanner).

Shopping mode can display a barcode badge beside an item when its saved name matches one or more EAN database records. The badge opens product details; it does not mean the shopping-list quantity is separately tracked for every EAN. Separate variant stock exists only in [Inventory mode](Inventory-Mode).

## Export and notifications

Shopping mode supports HTML/PDF export and Home Assistant notifications. See [Exports and Notifications](Exports-and-Notifications).

## Difference from To-do mode

Shopping mode has quantities, plus/minus controls, exports and the Clear completed action. [To-do mode](To-do-Mode) instead provides due dates and recurring tasks; it omits the quantity and export controls but can also clear completed tasks.
