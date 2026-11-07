# Getting Started

You need Rust stable **1.88+**. The full guide, with every step explained, is [docs/GETTING_STARTED.md](https://github.com/alexkads/RavenRS/blob/master/docs/GETTING_STARTED.md).

## 1. A window

```bash
cargo new hello-raven && cd hello-raven
cargo add ravenrs
```

```rust
use ravenrs::prelude::*;

fn app() -> impl View {
    let count = State::new(0);
    let increment = count.clone();

    VStack::new((
        Text::new("Welcome to RavenRS").style(TextStyle::Display),
        Text::bound(&count, |n| format!("Clicked {n} times")).foreground(Semantic::InkMuted),
        Button::new("Get Started").icon(IconName::Sparkles).on_click(move || increment.update(|n| *n += 1)),
    ))
    .spacing(24.0)
    .padding(32.0)
}

fn main() -> Result<(), ravenrs::native::PlatformError> {
    ravenrs::native::run(app(), ravenrs::native::WindowOptions::new("Hello"))
}
```

```bash
cargo run
```

## 2. The same app in the browser

Put the UI in `src/lib.rs` so both targets share it and start it with `ravenrs::web::start` on a `<canvas>`. You need the `wasm32-unknown-unknown` target and `wasm-bindgen-cli` **0.2.130**, which must match the crate version:

```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.130 --locked
```

[`examples/hello-world`](https://github.com/alexkads/RavenRS/blob/master/examples/hello-world) has a complete page, and [`scripts/build-web.sh`](https://github.com/alexkads/RavenRS/blob/master/scripts/build-web.sh) shows the build. Open it in a browser with WebGPU: Chrome, Edge, Safari 18+, or Firefox with WebGPU enabled.

## 3. State

`State<T>` holds a value. Views that read it rebuild when it changes, and nothing else does. Controls take a `Binding<T>`, a read and write view of a state:

```rust
let name = State::new(String::new());
let enabled = State::new(true);

VStack::new((
    TextField::new(name.binding()),
    Toggle::new(enabled.binding()),
))
```

`Binding::map` focuses on one field of a struct, and `Derived<T>` caches a value computed from other states.

## 4. Your own components

A `Component` keeps its state in fields and composes views in `body`:

```rust
struct Counter { count: State<i32> }

impl Component for Counter {
    fn body(&self) -> impl View {
        let c = self.count.clone();
        Button::new("Add").on_click(move || c.update(|n| *n += 1))
    }
}
```

For full control, implement `View` and use `BuildCx`: layout boxes, custom drawing, per-instance state, overlays, scrolling, timers and input. Every built-in component is written this way. See [[Architecture]].

## 5. Themes

Raven Dark, Raven Light and Raven Glass come built in, made of semantic design tokens:

```rust
ravenrs::native::run(app(), ravenrs::native::WindowOptions::new("App").theme(Theme::raven_light()))
```

`ThemeSwitcher`, `ThemePicker` and `ThemeEditor` change the theme at run time, and `ThemeEditor` copies the result as JSON. The tokens are documented in [docs/design-system](https://github.com/alexkads/RavenRS/blob/master/docs/design-system).

## Next

- [[Components]] and the [live gallery](https://alexkads.github.io/RavenRS/demo/)
- [[DataGrid]] for tables of real data
- [[Application Framework]] to get whole screens from a struct
