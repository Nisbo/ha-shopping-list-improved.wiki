# Configuration Reference

> This overview reflects **3.2.0-BETA-8.3**. The full configuration reference will be expanded over time.

| Feature | Options | Details |
| --- | --- | --- |
| Category display | `category_display` | [Categories](Categories) |
| Inventory grouping | `inventory_group_variants` | [Inventory mode](Inventory-Mode) |
| Inventory startup and stock marking | `inventory_default_action`, `inventory_mark_above_minimum`, `inventory_mark_at_minimum`, `inventory_mark_below_minimum`, `inventory_mark_zero` | [Inventory mode](Inventory-Mode) |
| EAN scanning and lookup | EAN scanner/database options | [EAN scanner](EAN-Scanner), [Product database](EAN-Product-Database) |
| EAN workflow script | `ean_script_enabled`, `ean_script_entity` | [EAN script output](EAN-Script-Output) |
| List changes script | `list_script_enabled`, `list_script_entity` | [List change script](List-Script-Output) |
| Transfers and minimum stock | `ean_transfer_*`, including `ean_transfer_non_ean: minimum` and `ean_transfer_grouped_as_name` | [ISL transfer list](EAN-Transfer) |
| Languages and locale fallback | Home Assistant language; no card option required | [Languages](Languages) |

Script output is optional and disabled by default. The EAN and list-change scripts can run in parallel. Inventory-specific settings affect Inventory mode only.
