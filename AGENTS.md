# Agent instructions

This repository contains a Blood package in `hello/`. Run package commands from that directory.

Set up Blood from https://github.com/anomalyco/blood and read its skill.

## Blood workflow

- Read `blood guide` topics before guessing at syntax or stdlib APIs:
  - `blood guide language` for language rules
  - `blood guide std` for typed standard-library signatures
  - `blood guide packages` for manifests, dependencies, workspaces, and capabilities
  - `blood guide ui` for native/terminal UI usage
- `blood guide list` lists available topics.
- During edits, run `blood test -k <substring>`, optionally with a target file or symbol.
- Final verification: `blood check`, `blood lint`, and `blood test`.
- Run `blood build` when changing or validating an executable entry.
- Both `blood check` and `blood test` auto-sync disk-backed package state; do not use a separate sync command.

```bash
cd hello
blood check
blood test
blood lint
blood test -k greets
blood run
blood build
```

## Package structure

- `hello/package.blood` declares the package and `entry: "hello.main"`.
- `hello/main.blood` declares `namespace hello`, exported functions, the executable `main`, and inline tests.
- `blood run` starts the manifest entry. `blood run hello.main` is also valid for this package.
- Keep tests alongside implementation in inline `test "name" { ... }` blocks unless separate `*_tests.blood` files provide clearer coverage.

## Blood conventions

- Use `pub` on exported package items and `priv` on hidden items.
- Prefer:
  - `let i: u64 = 0`; increment with `i += 1`
  - `provide { std.mem.Arena } { ... }`
  - `get_view` / `get_cloned` for collection access
  - `.Some(...)`, `.None`, `.Ok(...)`, `.Err(...)`
  - `f()?`, `needs { ... }`, and `fails { ... }` for effects and errors
- Pass ownership explicitly with `mut` or `move` where required.
- Use `std.sys.Stdio.write_out(...)` for stdout instead of FFI stdout helpers.
- No trailing semicolon; use `//` or `///` comments only.
- Match the effects declared by functions rather than adding broad or undeclared capabilities.

## Dependencies

Before writing any reusable helper, inspect existing stdlib and package support:

```bash
blood pkg search <keyword>
blood map --sig 'std.*<keyword>*'
blood pkg add <name> --dry-run
```

Then run `blood pkg add <name>` only if a dependency is actually needed. Add required package grants/capabilities first when the CLI requests them.

For UI work, check Blood's UI packages before implementing custom rendering or terminal handling:

```bash
blood pkg search ui
blood pkg search tui
blood pkg search terminal
blood guide ui
blood map --sig 'ui.*'
```
