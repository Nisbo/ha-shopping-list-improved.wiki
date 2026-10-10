# Languages

The card follows the language selected in Home Assistant. Complete built-in translations are available for:

- German (`de`)
- English (`en`)
- Spanish (`es`)

French (`fr`) is also available. Text that has not yet been translated into French falls back to English.

All dictionaries apply to both the card interface and visual editor. If an individual translation key is unavailable, that text falls back to English.

## Regional language codes

The card first checks the exact Home Assistant language code and then its base language:

| Home Assistant language | Dictionary used |
| --- | --- |
| `de-DE`, `de-AT`, `de-CH` | `de` |
| `es-ES`, `es-419` | `es` |
| `fr-FR`, `fr-CA` | `fr` |
| Unsupported language | `en` |

No card setting is required. Change the language in the Home Assistant user profile.
