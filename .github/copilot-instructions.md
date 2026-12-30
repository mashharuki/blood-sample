# Blood sample repository

This is a small Blood package. The package is under `hello/`, not at the repository root.

## Working directory and commands

Install Blood and ensure `blood` is on `PATH`:

```bash
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

Run package commands from `hello/`:

```bash
cd hello
blood check     # type-check and validate package/capability usage
blood test      # run the package test suite
blood lint      # run the Blood linter
blood run       # run the package entry declared in package.blood
blood build     # compile the package
```

Run one test by name substring:

```bash
blood test -k greets
```

Use `blood guide` for language syntax and laws, `blood guide std` for typed standard-library signatures, and `blood guide list` for available guide topics. `blood test --help` and `blood build --help` document additional test and build flags.
Use `blood guide ui` for native and terminal UI conventions.

Both `blood check` and `blood test` auto-sync disk-backed package state, so edits do not require a separate sync step.

## Architecture

- `hello/package.blood` is the package manifest. It sets:
  - package name and version;
  - `entry: "hello.main"` as the default target for `blood run`.
- `hello/main.blood` is the implementation and test surface. It declares the `hello` namespace, exports `greet`, and defines `main`.
- `blood run` starts the manifest entry. A qualified function such as `hello.main` can also be passed explicitly to `blood run`.
- Tests are colocated in `main.blood` with `test "name" { ... }` blocks. Blood also supports sibling `*_tests.blood`, `*_spec.blood`, and `tests.blood` files.

The program uses Blood's explicit effect model: `main` declares `needs { std.sys.Stdio }` and `fails { std.sys.IoError }`, then propagates I/O with `?`. Keep host and I/O capabilities explicit rather than introducing unqualified execution paths.

## Code conventions

- Package names and namespace segments are dotted; `hello.main` in the manifest maps to the `main` function in the `hello` namespace.
- Public package APIs use `pub fn`; `greet` is the exported example function.
- Preserve test names as concise behavior descriptions, and place assertions in `test "..." { ... }` blocks.
- Use `blood guide` instead of guessing Blood syntax, stdlib APIs, effect syntax, or capability rules.
- Before adding a reusable package dependency, use `blood pkg search [QUERY...]` and `blood pkg add NAME --dry-run` to inspect availability and whether it fits the package.

## UI packages

Check existing Blood UI support before creating custom UI or terminal code:

```bash
blood pkg search ui
blood pkg search tui
blood pkg search terminal
blood guide ui
blood map --sig 'ui.*'
blood pkg add ui --dry-run
```

UI packages remain subject to the package manifest's dependencies and capability grants. Declare their required host effects explicitly and add grants through the package workflow rather than widening `Host` or using FFI without a need.
