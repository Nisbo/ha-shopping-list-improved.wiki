# Card Configuration

## Visual editor

Add **Improved Shopping List Card** to a dashboard and open its visual editor. The entity selector is followed by these sections:

- **General settings** — mode, title, hint, layout and common visible controls
- **Shopping list** — quantity-one display, offer-only marking, EAN removal mode and dishes
- **To-do** — title due information, filters, action behavior and warning thresholds
- **Inventory** — start mode, timeout, grouped variants, product details and stock marking
- **Items** — shared sorting, quantities, completed items, search and descriptions
- **EAN Scanner** — lookup sources, scanner, EAN database and EAN script
- **Sync / Transfer** — list script and persistent transfer queue
- **Chips** — quick-add buttons and placement
- **Categories** — category sources, headers and assignment
- **Font sizes**
- **Color settings** — visual chip color pickers, expert CSS colors and custom CSS
- **Export options**
- **Notifications**

Home Assistant switches an object field such as `categories`, `dishes`, or `own_css` to YAML editing. This is expected.

The [Visual Editor Reference](Visual-Editor-Reference) expands every section above and lists all visible controls, descriptions, defaults, choices, affected modes and corresponding YAML keys.

## YAML editor

Open the card menu and choose **Show code editor** to edit the complete YAML configuration. A practical Shopping-list example is:

```yaml
type: custom:ha-shopping-list-improved
entity: todo.einkaufsliste
mode: shopping
title: Einkaufsliste
title_icon: mdi:cart
show_quantity_box: true
show_plus_minus: true
allow_filter: true
allow_suggestions: true
show_category_chips: true
categories:
  - name: Getränke
    icon: mdi:bottle-soda
    bgcolor: "#315f7d"
    items:
      - Wasser
      - Cola
      - Saft
  - name: Haushalt
    icon: mdi:broom
    items:
      - Spülmittel
      - Schwamm
```

The configuration belongs to this card instance. Two cards can display the same To-do entity with different layouts, but card-specific browser data such as local chips and scan queues remain local to each browser/card identity.

The gear button opens [Admin Options](Admin-Options) for browser chips, category helpers, scanner activation, the EAN database, and the local scan queue. These runtime tools are separate from the visual card editor. The button can optionally be limited to Home Assistant administrators without stopping configured scanner or queue processing for other users.

## Information stored in list items

The card keeps Home Assistant To-do entities as the actual lists. To support additional functions, it may store metadata in the item:

- Categories appear in names as `@Category@ Item`.
- Quantities appear as `3× Item` or `Item (3)`.
- To-do recurrence uses card-specific markers in the name.
- Inventory EAN identity and manual minimum stock use the description of compatible To-do entities.

The card hides this formatting in its own display. Other cards, integrations or external list services may show the raw value. Read the individual feature page before sharing the same entity with another application.

## Complete reference

- The [Visual Editor Reference](Visual-Editor-Reference) follows the editor's visible sections and labels.
- The [Configuration Reference](Configuration-Reference) contains every supported YAML key, its type, default, accepted values, affected modes and a short description.
