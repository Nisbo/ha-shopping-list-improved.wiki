# Languages

> This page reflects **3.2.0-BETA-8.3**.

The card follows the language selected in Home Assistant. Built-in translation dictionaries are available for:

- German (`de`)
- English (`en`)
- Spanish (`es`)
- French (`fr`)

Spanish includes the complete current card editor and runtime interface in BETA-8.3.

## Regional language codes

The translator first checks the exact Home Assistant language code. If there is no exact dictionary, it also checks the base language before falling back to English.

Examples:

| Home Assistant language | Card dictionary |
| --- | --- |
| `es-ES` | `es` |
| `es-419` | `es` |
| `fr-FR` | `fr` |
| Unsupported language | `en` |

Missing individual keys also fall back to English. No additional card configuration is required.

After updating the JavaScript resource, reload the dashboard with a fresh resource URL or clear the browser/frontend cache if Home Assistant still shows older translations.
