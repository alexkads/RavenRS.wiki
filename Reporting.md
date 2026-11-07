# Reporting

A complete reporting suite in Rust, on the desktop, in the browser and on servers. [Open the designer in your browser](https://alexkads.github.io/RavenRS/designer/) and build a report without installing anything.

![The RavenRS report designer](https://raw.githubusercontent.com/alexkads/RavenRS/master/site/assets/report-design.jpg)

## The pieces

| Piece | What it does |
|---|---|
| Engine ([`ravenrs-report`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report)) | Banded reports with nested groups, master-detail, summaries, expressions, parameters, conditional formatting, charts, barcodes and watermarks. A grouped report of 10,000 rows and 305 pages lays out in 80 ms. |
| Designer ([`ravenrs-report-designer`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report-designer)) | A wizard, a ribbon, drag and drop, a field list, a live preview and undo, ready to embed in your app for your users. |
| Viewer ([`ravenrs-report-viewer`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report-viewer)) | Page navigation, zoom, thumbnails, text search and a parameter panel. |
| Export | Vector PDF with embedded font subsets and selectable text, XLSX with real numbers and dates, CSV and SVG, all in pure Rust. |
| Server ([`ravenrs-report-server`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report-server)) | Stores layouts with versions, renders over HTTP, and delivers scheduled reports by email or to a folder. |

A report is a JSON document, so it can live in git or a database and be written by code. The engine needs no GPU and no window.

## The report server

```bash
export RAVENRS_SERVER_TOKEN="$(openssl rand -hex 32)"
ravenrs-report-server --config server.json
```

Jobs run on cron schedules with time zones, retries with back-off and a history of every run, and deliver PDF, XLSX or CSV by email or to a folder. Secrets stay in the environment: the configuration holds only the names of the variables. See [docs/REPORT-SERVER.md](https://github.com/alexkads/RavenRS/blob/master/docs/REPORT-SERVER.md) for the settings and the HTTP API.

## Expressions

Expressions come from [`ravenrs-criteria`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-criteria): one language that filters a grid, totals a report, guards a rule or becomes a parameterized SQL `WHERE`.

## Learn more

- [docs/REPORTING.md](https://github.com/alexkads/RavenRS/blob/master/docs/REPORTING.md): design, report model, data and decisions
- [docs/REPORTING-PARITY.md](https://github.com/alexkads/RavenRS/blob/master/docs/REPORTING-PARITY.md): what is done and what is planned
- [`examples/report-designer`](https://github.com/alexkads/RavenRS/blob/master/examples/report-designer): the designer on the desktop and in the browser
