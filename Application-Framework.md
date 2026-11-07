# Application Framework

`ravenrs-app` turns a Rust struct into a working application. The screens most business software spends its budget on come from the model, and you write only what makes your application different.

```rust
use ravenrs_app::BusinessObject;
use ravenrs_app_ui::App;

#[derive(BusinessObject)]
#[object(caption = "Accounts", navigation = "Records", icon = "wallet")]
#[rule(criteria = "[opening] >= 0", message = "An account cannot open negative")]
struct Account {
    #[field(key)]
    id: i64,
    #[field(caption = "Name", default_property, required)]
    name: String,
    #[field(caption = "Opening balance", money)]
    opening: i64,
}

fn main() -> Result<(), ravenrs::native::PlatformError> {
    let window = App::new("Accounts").entity::<Account>().into_view();
    ravenrs::native::run(window, ravenrs::native::WindowOptions::new("Accounts"))
}
```

That is the whole application: navigation, a list with search, filters and export to Excel, PDF and CSV, a form, and every command from New to Save and close. A wrong attribute is a compile error that points at it. [See one running in your browser](https://alexkads.github.io/RavenRS/quick/).

```bash
cargo add ravenrs ravenrs-app ravenrs-app-ui
```

## What grows from there

- **Rules and logic:** validation of every kind, warnings that let people go on, conditional appearance, state machines, reminders, actions and controllers.
- **Security:** sign-in with lockout, roles and permissions on entities, records, fields, navigation and actions, enforced in the data layer even with no screen, and a full audit trail.
- **Data:** SQLite on a schema it manages or on tables you already have, migrations, relations, attachments, and concurrent changes that merge.
- **Views:** dashboards, charts, trees, calendars and timelines over a list, and reports your users design and keep as records.
- **Customization at run time:** a model in layers, so a module, an administrator or a user can change the application as a JSON difference, and even add fields.

## Rules and appearance

```rust
#[rule(criteria = "[amount] <= [limit]", message = "Above the limit")]
#[rule(unique = "bank,number")]
#[rule(criteria = "[paid] = False", context = "Delete", message = "A paid bill stays")]
#[appearance(names = "amount", criteria = "[amount] > 1000", font = "danger", bold)]
#[appearance(names = "Pay", action, criteria = "[paid] = True", enabled = false)]
```

## Try everything

```bash
cargo run -p feature-center
```

[`examples/feature-center`](https://github.com/alexkads/RavenRS/blob/master/examples/feature-center) has one small demonstration of each feature, [`examples/quick-app`](https://github.com/alexkads/RavenRS/blob/master/examples/quick-app) is a whole application in under 100 lines, and [`examples/quick-plan`](https://github.com/alexkads/RavenRS/blob/master/examples/quick-plan) shows one list as a grid, a chart, a month, a timeline and a tree.

**Status:** usable today, with the API still moving. The full guide, the known gaps and what comes next are in [docs/APP-FRAMEWORK.md](https://github.com/alexkads/RavenRS/blob/master/docs/APP-FRAMEWORK.md).
