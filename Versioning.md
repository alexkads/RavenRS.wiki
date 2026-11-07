# Versioning

RavenRS versions are `YY.R.P`, and every one is also valid Cargo SemVer.

| Part | Meaning | Example |
|---|---|---|
| `YY` | Year of the major release, the only place for breaking changes. | `27` |
| `R` | Feature release: 1 in the first half of the year, 2 in the second. Additions only. | `27.1` |
| `P` | Maintenance: fixes, performance and documentation. | `27.1.3` |

`YY` and `R` follow the calendar only. Until 27.2.0, in the second half of 2027, every release is the next `27.1.P`.

## Until 28.1.0

**Any release may hold breaking changes**, listed under *Breaking* in the [CHANGELOG](https://github.com/alexkads/RavenRS/blob/master/CHANGELOG.md). The library is still taking shape. Pin an exact version if that matters to you:

```toml
ravenrs = "=27.1.14"
```

From 28.1.0 on, breaking changes come only in each year's `.1` release, with a migration guide, and `ravenrs = "28"` follows every feature and fix release of that year safely.

## Support

- The current year's line gets fixes; the previous one gets security and critical fixes for 12 months after the next major.
- A feature release may raise the minimum Rust version to one at least six months old; a maintenance release never does.
- Deprecations come with `#[deprecated]` and a replacement, and are removed no earlier than the next major.

The full policy and the release checklist are in [docs/VERSIONING.md](https://github.com/alexkads/RavenRS/blob/master/docs/VERSIONING.md).
