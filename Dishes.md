# Dishes

A dish is a reusable group of shopping items. Selecting one dish can add all ingredients to the list.

```yaml
dishes:
  - name: Pizza night
    bgcolor: "#745E3D"
    items:
      - Pizza dough
      - Tomatoes (2)
      - Mozzarella (2)
      - Basil
  - name: Breakfast
    items:
      - Bread
      - Butter
      - Eggs (6)
```

The optional quantity in parentheses is handled by the normal shopping quantity parser. Existing items are increased instead of being intentionally duplicated.

Dish chips appear with the other chips. `chip_color_dish` supplies the default color; a dish-specific `bgcolor` overrides it.

With `dishes_confirm_add: true` (default), selecting a dish opens a dialog. Every ingredient starts selected and can be removed from this one addition. With `false`, all ingredients are added immediately.

Dishes are intended for Shopping-list mode. Categories are still assigned through the configured category items or the normal category dialog.
