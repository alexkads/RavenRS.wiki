# Crates

Start with `ravenrs`; the others come in as you need them.

```bash
cargo add ravenrs
```

## Core

| Crate | What it does |
|---|---|
| [`ravenrs`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs) | The facade and `prelude`: components, windows, the web and films. Start here. |
| [`ravenrs-widgets`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-widgets) | Every component, the `View` / `Component` / `BuildCx` API and the `Ui` runtime. |
| [`ravenrs-reactive`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-reactive) | `State`, `Binding`, `Derived` and dependency-tracking observers. |
| [`ravenrs-animation`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-animation) | Springs, easing and transitions. |
| [`ravenrs-style`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-style) | Design tokens and the Raven Dark, Light and Glass themes. |
| [`ravenrs-layout`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-layout) | Flexbox and grid layout on Taffy. |
| [`ravenrs-text`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-text) | Text with Parley; Inter and the icon font embedded. |
| [`ravenrs-render`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-render) | The `wgpu` renderer: SDF shapes, shadows, gradients, images, glyph atlas, clipping. |
| [`ravenrs-core`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-core) | Geometry, colors, input events and the `Scene` display list. |
| [`ravenrs-platform-native`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-platform-native) | Desktop windows with winit. |
| [`ravenrs-platform-web`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-platform-web) | `<canvas>` and WebGPU in the browser. |
| [`ravenrs-wayland-gestures`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-wayland-gestures) | Touchpad pinches on Wayland. |

## Shared engines

| Crate | What it does |
|---|---|
| [`ravenrs-criteria`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-criteria) | The expression language, independent of any UI: filters, totals, rules and parameterized SQL. |
| [`ravenrs-graphics`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-graphics) | Vector shapes, chart layout and barcodes, shared by every engine. |
| [`ravenrs-lottie`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-lottie) | A Lottie player of our own that reads the file and works out each frame. |

## Reporting

| Crate | What it does |
|---|---|
| [`ravenrs-report`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report) | The report engine; no GPU and no window, so it runs on servers. |
| [`ravenrs-report-viewer`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report-viewer) | The document viewer. |
| [`ravenrs-report-designer`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report-designer) | The end-user designer. |
| [`ravenrs-report-export`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report-export), [`-pdf`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report-pdf), [`-xlsx`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report-xlsx) | Reports as files. |
| [`ravenrs-report-server`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-report-server) | Layouts, rendering over HTTP and scheduled delivery. |
| [`ravenrs-grid-export`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-grid-export) | What a `DataGrid` shows, as Excel, PDF or CSV. |

## Application framework

| Crate | What it does |
|---|---|
| [`ravenrs-app`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-app), [`-derive`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-app-derive) | The model, the attributes, rules, actions and security; no GUI. |
| [`ravenrs-app-ui`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-app-ui) | The screens, generated from the model. |
| [`ravenrs-app-sqlite`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-app-sqlite) | Records in SQLite. |
| [`ravenrs-app-report`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-app-report) | Reports and dashboards inside an application. |
| [`ravenrs-app-library`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-app-library) | Ready-made records. |

## Films, AI and tools

| Crate | What it does |
|---|---|
| [`ravenrs-movie`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-movie) | Vector training films and bug reports. |
| [`ravenrs-ai`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-ai) | Local models and voice, on the desktop. |
| [`ravenrs-mcp`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-mcp) | A read-only MCP server for coding assistants. A tool, not a dependency of your app. |
| [`ravenrs-perf`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-perf) | Performance measurements of the framework. |

There are no cycles in the graph. See [[Architecture]] for how the pieces meet.
