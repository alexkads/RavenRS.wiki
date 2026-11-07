# Examples

Every example is in [`examples/`](https://github.com/alexkads/RavenRS/blob/master/examples) and runs with `cargo run -p <name>`.

| Example | What it shows |
|---|---|
| [`component-gallery`](https://github.com/alexkads/RavenRS/blob/master/examples/component-gallery) | Every component, natively and [in the browser](https://alexkads.github.io/RavenRS/demo/). |
| [`family-finance`](https://github.com/alexkads/RavenRS/blob/master/examples/family-finance) | Raven Finanças, a complete desktop app for family expenses and bills, stored in SQLite. |
| [`report-designer`](https://github.com/alexkads/RavenRS/blob/master/examples/report-designer) | The end-user report designer, on the desktop and [in the browser](https://alexkads.github.io/RavenRS/designer/). |
| [`feature-center`](https://github.com/alexkads/RavenRS/blob/master/examples/feature-center) | Every feature of the application framework, one small demonstration each. |
| [`quick-app`](https://github.com/alexkads/RavenRS/blob/master/examples/quick-app) | A whole application from its records in under 100 lines, [in the browser](https://alexkads.github.io/RavenRS/quick/) too. |
| [`quick-plan`](https://github.com/alexkads/RavenRS/blob/master/examples/quick-plan) | One list as a grid, a chart, a month, a timeline and a tree, changed only by the model. |
| [`grid-poc`](https://github.com/alexkads/RavenRS/blob/master/examples/grid-poc) | The data grid: group by dragging, scenarios, pages and rows on a server. |
| [`movie-editor`](https://github.com/alexkads/RavenRS/blob/master/examples/movie-editor) | Opens a training film or a bug report and edits it on a timeline. |
| [`calculator`](https://github.com/alexkads/RavenRS/blob/master/examples/calculator) | A small, steady screen, also used to compare performance. |
| [`hello-world`](https://github.com/alexkads/RavenRS/blob/master/examples/hello-world) | The same UI in a native window and in the browser. |

## Run the gallery

```bash
cargo run -p component-gallery --release
```

In the browser:

```bash
./scripts/build-web.sh component-gallery && python3 -m http.server -d examples/component-gallery/web 8080
```

Then open http://localhost:8080 in a browser with WebGPU.

## Install Raven Finanças

A complete family finance app, built with RavenRS, with its interface in Brazilian Portuguese. It opens on a sample family, keeps your data in one SQLite file on your computer, ships six training films and an optional local AI assistant.

![The Raven Finanças dashboard](https://raw.githubusercontent.com/alexkads/RavenRS/master/docs/media/family-finance.jpg)

On macOS and Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/alexkads/RavenRS/master/examples/family-finance/install.cmd -o /tmp/install.cmd && sh /tmp/install.cmd
```

On Windows 11, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/alexkads/RavenRS/master/examples/family-finance/install.cmd -OutFile "$env:TEMP\install.cmd"; & "$env:TEMP\install.cmd"
```

The installer compiles the app on your machine and gets Rust and a C compiler first, so the first run can take a while. The app then keeps itself up to date.
