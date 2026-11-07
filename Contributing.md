# Contributing

Bug reports, component requests, documentation fixes and code are all welcome. The full guide is [CONTRIBUTING.md](https://github.com/alexkads/RavenRS/blob/master/CONTRIBUTING.md), and the [code of conduct](https://github.com/alexkads/RavenRS/blob/master/CODE_OF_CONDUCT.md) applies everywhere.

## Ways to help

- **Report a bug** with the bug template: what you did, what you expected, what happened, platform and browser.
- **Request a component** with the component template.
- **Improve docs and examples.** If something confused you, it will confuse others.
- **Send a pull request.** For anything larger than a fix, open an issue first so the API can be agreed.

## Build and check

```bash
cargo run -p component-gallery --release
```

The project has no hosted CI, so run every check locally before opening a pull request:

```bash
./scripts/check.sh
```

It runs rustfmt, clippy with warnings as errors for desktop and wasm32, all tests and both web builds. Renderer tests draw on your GPU and skip themselves when no adapter is available.

## Code style

- `cargo fmt` and no clippy warnings.
- No `unsafe` (the one exception is a single call in `ravenrs-wayland-gestures`) and no `unwrap()` or `expect()` outside tests.
- Comments explain why, not what. Small functions, plain names.
- Public API: builder methods that take `self` and return `Self`, and `Binding<T>` for values a control edits.

## Adding a component

See [[Components]] for when a component is done, and [docs/QUALITY.md](https://github.com/alexkads/RavenRS/blob/master/docs/QUALITY.md) for the quality bar and performance budgets.

## Security

Report vulnerabilities as described in [SECURITY.md](https://github.com/alexkads/RavenRS/blob/master/SECURITY.md), not in a public issue.

By contributing you agree that your contribution is dual-licensed under MIT and Apache-2.0, without additional terms.
