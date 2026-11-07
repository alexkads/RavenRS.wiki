# AI Assistants

RavenRS ships a skill and an MCP server so coding assistants write against the real API instead of guessing it.

- The **skill** teaches how to compose screens, use tokens instead of literal values, meet the quality bar and build for the web. It is a plain file: [`plugins/ravenrs/skills/ravenrs/SKILL.md`](https://github.com/alexkads/RavenRS/blob/master/plugins/ravenrs/skills/ravenrs/SKILL.md).
- The **MCP server** ([`ravenrs-mcp`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-mcp)) is read-only and works offline. It lists components, shows their API and real examples, looks up design tokens, reports status and validates expressions.

## Install

```bash
cargo install --git https://github.com/alexkads/RavenRS --locked ravenrs-mcp
```

For Claude Code, the plugin brings both:

```bash
claude plugin marketplace add alexkads/RavenRS
```

```bash
claude plugin install ravenrs@ravenrs
```

For other MCP clients, configure the command `ravenrs-mcp` over stdio.
