# To-do Mode

To-do mode is intended for tasks rather than products. It supports due dates, due times, recurring intervals and date-based filters.

```yaml
type: custom:ha-shopping-list-improved
entity: todo.aufgaben
mode: todo
```

Use a To-do entity that supports due dates. The original Home Assistant Shopping List does not support them.

## Adding and editing tasks

Add a task from the input field. Open it to edit:

- Task name
- Description, when the entity supports descriptions
- Category
- Due date and optional due time
- Recurring interval

To-do mode deliberately has no quantity selector, plus/minus controls, or exports. The optional **Clear completed** button removes completed tasks when `show_clear_button` is enabled. Product and inventory features do not turn ordinary tasks into product records.

## Due dates and recurrence

A recurring task can repeat in hours, days or months. The editor provides an interval value and unit; no manual marker syntax is required.

When a recurring task is completed, the card can calculate its next due date. The task menu also provides actions to:

- Set the next due date based on the previous date
- Set the next due date from the current time
- Remove the due date

The card stores recurrence metadata in the item name and hides it in its own display. Another To-do client may show the raw marker and may not understand the recurrence rule.

## Filters

`todo_filter` selects the default view:

| Value | Shows |
| --- | --- |
| `all` | Every visible task |
| `today` | Tasks due today |
| `overdue` | Tasks before today |
| `overdue_include_today` | Overdue tasks and today |
| `upcoming` | Future tasks |
| `dated` | Tasks with a due date |
| `undated` | Tasks without a due date |

Enable `show_todo_filter_menu` to change the filter directly on the card. The popup can apply a temporary filter or remember it for this To-do list in the current browser.

## Due information and warnings

When a title is configured:

- `show_title_info` displays the nearest future due date below it.
- `show_title_info_icon` displays a calendar icon.
- `show_title_exclamation_mark` warns when a task is due.

For category headings, use `show_cat_next_due`, `show_cat_exclamation_mark`, and `cat_double_sized_icon`.

The warning thresholds are minutes before a task becomes due:

| Option | Default | Applies to |
| --- | ---: | --- |
| `todo_yellow_m` | `1440` | Monthly recurrence |
| `todo_yellow_d` | `120` | Daily recurrence |
| `todo_yellow_h` | `10` | Hourly recurrence |
| `todo_yellow_s` | `120` | Date without a time |

```yaml
todo_yellow_m: 2880
todo_yellow_d: 240
todo_yellow_h: 15
todo_yellow_s: 60
```

`list_reload_time` controls how often the displayed remaining time is recalculated. Its default is 10 seconds.

## Sorting and completed tasks

Use `sort_mode: due` to sort by due date, `alpha` for alphabetical order, `manual` for drag-and-drop within a category, or `none` to keep entity order. `acknowledged` controls whether completed tasks are shown, hidden or moved to the end.
