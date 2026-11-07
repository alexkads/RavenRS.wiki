# DataGrid

`DataGrid` draws a frame over 100,000 rows in 2 ms. Only the visible rows are built, and the query (filter, search, sort, group, summarize) is a pure pipeline cached per data version.

```rust
use ravenrs::widgets::grid::Value;

let data = GridData::new(vec![
    vec![Value::from("Northwind"), Value::from("Brazil"), Value::from(240)],
    vec![Value::from("Aurora"), Value::from("Chile"), Value::from(86)],
]);

DataGrid::new(data, [
    GridColumn::text("Customer").editable(),
    GridColumn::text("Country"),
    GridColumn::number("Seats").summary(Summary::Sum),
])
.selection_mode(SelectionMode::Multiple)
.height(480.0)
```

## Measured over 100,000 rows

On an Apple M-series laptop, every operation people wait for fits in one 60 Hz frame:

| Operation | Time |
|---|---|
| Filter by a range | 0.9 ms |
| Search across columns | 3.2 ms |
| Sort by a number | 7.9 ms |
| Filter by an expression over three conditions | 8.6 ms |
| Group with summaries | 11.3 ms |

## Features

- **Find:** multi-column sort, a filter row with operators (`>100`, `10..20`, `yes`) and expressions such as `[Seats] > 10 And [Country] = 'Brazil'`, checklists of values, a visual filter builder, search across columns.
- **Organize:** nested grouping by dragging headers, group and footer summaries with formulas, columns that reorder, resize and pin, master-detail rows, saved layouts and named scenarios.
- **Edit:** typed cell editing with edits that can be refused, adding and deleting rows, buttons on rows, any view as a cell template.
- **Scale and ship:** rows from a server with bounded memory, paging or infinite scroll, and export to Excel, PDF and CSV with real numbers and dates through [`ravenrs-grid-export`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-grid-export).

Filter expressions use [`ravenrs-criteria`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-criteria), the same language that totals a report and guards a rule in the [[Application Framework]].

[`examples/grid-poc`](https://github.com/alexkads/RavenRS/blob/master/examples/grid-poc) shows grouping by dragging, scenarios, pages and rows on a server. What is still missing is on the [[Roadmap]].
