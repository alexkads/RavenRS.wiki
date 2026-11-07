# Architecture

RavenRS is a declarative GUI framework. Views are small values composed with builders, state changes rebuild what depends on them, and RavenRS draws every pixel itself through `wgpu` and WGSL shaders. The complete design record is [ARCHITECTURE.md](https://github.com/alexkads/RavenRS/blob/master/ARCHITECTURE.md).

## Principles

| Principle | In practice |
|---|---|
| GPU-first | Rendering goes through `wgpu` on every platform. |
| WebAssembly-first | Every crate that is not platform glue compiles for `wasm32-unknown-unknown`: no threads, no blocking. |
| Canvas-first | On the web the UI is drawn into one `<canvas>`. The DOM only hosts it and delivers input. |
| Declarative | Views are composed with builders; a change rebuilds only what read the state. |
| Beautiful by default | Components read semantic design tokens, so nothing needs styling by hand. |
| Quiet when idle | Frames are produced only on demand. An idle app uses no CPU or GPU. |

## The frame pipeline

```
input event ──► Ui::handle_event ──► hit test ──► handler ──► State::set
                                                                  │
                         Observer marks the UI dirty, calls the waker
                                                                  ▼
platform schedules one frame (request_redraw / requestAnimationFrame)
                                                                  ▼
Ui::update:  build (views → elements, tracked) ──► layout (Taffy) ──► paint (Scene)
                                                                  ▼
Renderer::render:  batch quads and glyphs ──► upload instances ──► one pass ──► present
```

- **Build** walks the view tree inside a reactive observer, so every `State` read is recorded.
- **Layout** runs [Taffy](https://github.com/DioxusLabs/taffy); text is measured by [Parley](https://github.com/linebender/parley) through the measure callback, so wrapping takes part in flexbox sizing.
- **Paint** appends primitives (`Quad`, `GlyphRun`, `PathFill`) to a `Scene`, a plain display list.
- **Render** turns the scene into instanced draws, merging consecutive primitives of the same kind.

Widgets never touch the GPU and the renderer knows nothing about widgets: they meet only through `ravenrs_core::Scene`. That keeps widget tests headless and the renderer replaceable.

## Reactive state

`ravenrs-reactive` is single-threaded by design (`Rc`, `Cell`, `RefCell`, no locks), and UI state lives on the UI thread on every platform.

- `State<T>` owns a value and notifies only the observers that read it.
- `Binding<T>` is a read and write view of a value owned elsewhere; `Binding::map` projects onto a field.
- `Derived<T>` is a cached value computed from other state.
- Work on another thread sends its result through a channel and wakes the UI with a `UiWaker`.

Hover, press and focus survive rebuilds because they are stored per `WidgetId`, derived from the parent and the position or an explicit key.

## Three levels of components

1. **Functions** returning `impl View`, for stateless composition.
2. **`Component`**: a struct that holds state and implements `body()`.
3. **`View`** implemented directly, with all of `BuildCx`:
   - `cx.container`, `cx.child`, `cx.keyed_child` to build the tree;
   - `Paint::Quad`, `Paint::Custom` and `Paint::Rich` to draw anything;
   - `cx.use_state` for per-instance state, `cx.overlay` for floating layers, `cx.scrollable` for scrolling;
   - `cx.on_click`, `cx.on_key`, `cx.on_drag`, `cx.focusable`, `cx.shortcut` for input;
   - `cx.clipboard()`, `cx.sound()`, `cx.theme_state()` and `cx.wake_at` for runtime services.

The built-in components use exactly this public API, so yours get the same powers.

## Accessibility

Keyboard operation follows the WAI-ARIA patterns. Screen readers get a real tree: AccessKit on the desktop and an ARIA mirror on the web. The gallery's tests fail on any unnamed control.
