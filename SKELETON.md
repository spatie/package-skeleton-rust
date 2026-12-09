# Rust package skeleton

This template creates a standalone Rust library with Cargo tooling and Spatie's documentation layout. Python 3.11+ is needed only to configure the template; the resulting crate has no Python or third-party Rust dependencies.

## Configure a new package

Copy the template or use GitHub's "Use this template" button once a repository exists. Install [Rust](https://rustup.rs/) and Python 3.11+, then run:

```sh
python3 configure.py
```

On Windows use `py -3 configure.py`. Author name and email default to Git configuration when available. Crate names and repository names are separate: `spatie-example` can live in `spatie/example-rust` and is imported as `spatie_example`.

The package description also becomes the README H1, not the crate name. For a port, copy the PHP package's descriptive README title, adapting language-specific wording so it stays accurate. Use its GitHub description when the README title would make a false runtime claim.

For automation:

```sh
python3 configure.py --defaults --crate-name spatie-example \
  --repository example-rust --owner spatie \
  --author-name 'Freek Van der Herten' --author-email freek@spatie.be \
  --author-username freekmurze --description 'Describe the package here'
```

`--defaults` accepts the supplied values and remaining defaults without confirmation. The interactive path shows a summary and requires confirmation. `--no-check` configures without invoking Cargo. Configuration writes no Git history and performs no publication, pushes, repository creation or dependency installation. It removes this file, its own script and its Python tests. It then generates Cargo.lock and runs format, Clippy and tests unless `--no-check` was given. Cargo check failures return a nonzero exit status; the configured files remain available to fix. When skipping checks, generate Cargo.lock before using `--locked` commands.

Configuration also runs `scripts/setup-github.py` automatically. Install GitHub CLI, authenticate with repository Administration write access, and clone the generated GitHub repository before running configuration. The setup verifies `origin`, enables Discussions, disables Projects and Wiki, and creates the protected `release` environment with no required reviewers, no administrator bypass, and only `v*` tags. It creates an active tag ruleset restricting creation, updates and deletion of `v*` tags to maintainers and admins. Existing protections are verified without being overwritten. Failed or refused setup returns nonzero without removing the generated package. Use `--no-github` for offline/CI configuration and run `python3 scripts/setup-github.py` later. The helper prints exact settings links and the manual first-publication and crates.io publisher steps; these are also retained in the README. No secrets are saved.

## Start the real library

Replace `greet` and its examples/tests. Edit Cargo keywords and categories. Set the package version as appropriate.

For a Laravel package, use [package-template-laravel-rust](https://github.com/spatie/package-template-laravel-rust), which includes the provider lifecycle and framework compatibility checks. This standalone skeleton intentionally has no Laravel dependency. Framework-only integrations can retain `laravel = { package = "laravel-rust", version = ">=0.1.0, <1.0", default-features = false }`. New Laravel 0.3 database packages require `laravel-rust >=0.3.0, <1.0` and `spatie-laravel-package-tools >=0.1.8, <1.0` with its `database` feature. Migration signatures use `laravel::db::Transaction<'_>`, not the removed `AnyTransaction`; the old generic transaction API cannot share that signature. Read the installed framework's `docs/upgrade.md` and [Laravel's upgrade instructions](https://laravel.com/rust/docs/upgrading), and test both the minimum and newest supported release. The range permits future 0.x minor releases, which can contain breaking changes; it does not guarantee their compatibility.

The README ad image and click URL use the configured repository name, such as `period-rust`. Arrange a matching ad image on spatie.be before publishing; unregistered names return 404.

Follow the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/checklist.html): snake_case functions, conventional conversions, documented public items, private fields, `Debug` on public types, and typed errors implementing `std::error::Error` when an API can fail. Add `# Errors`, `# Panics` and `# Safety` sections only where relevant. Do not add error types, builders or traits to an API that does not need them.

## Documentation

`docs/_index.md` declares `title: v1`, `githubUrl`, and `branch: main`. Other pages use `title` and `weight` frontmatter. This matches Spatie's Rust ports. Website registration and hosting are separate from creating the package.

The crate includes README.md as its root rustdoc. build.rs discovers Markdown guides recursively and includes them in doctest-only modules. Use executable `rust` fences, assertions and rustdoc hidden `# ` lines for setup. Do not use `ignore` or `no_run` for examples that are supposed to execute. Hidden setup is hidden in rustdoc; the website renderer must also support rustdoc hidden lines before the guides are published there.

The docs and build script must stay in the Cargo package because downstream builds and doctests use them. `cargo package` in CI verifies that the distributed crate builds, not only the checkout.

The package also includes the complete `tests/` directory, including nested integration tests, shared helpers and fixtures. Keep fixtures safe to distribute and review `cargo package --list` before publishing.

## Automation

- CI runs stable Rust on Linux, macOS and Windows, with rustfmt, Clippy denying warnings, tests, executable documentation and warning-free rustdoc.
- A Linux job tests Rust 1.89.0. Keep Cargo.lock committed so CI audits and tests the same dependency resolution. Review MSRV compatibility when adding dependencies.
- A separate job runs cargo audit. Dependabot updates Cargo dependencies and GitHub Actions weekly.
- The template itself runs its Python configurator regression tests in the OS matrix before creating a sample crate. These steps are no-ops after configuration.
- Formatting is checked, not committed by CI. Dependency updates are reviewed, not auto-merged. Changelog changes are written by maintainers, not a release-triggered write workflow.
- Configuration turns `.github/workflows/release.yml.stub` into a tag-triggered trusted-publishing workflow with the generated crate name. The skeleton itself has no active release workflow. Follow [release setup](docs/releasing.md) for each generated crate's crates.io publisher and protected GitHub environment. Only the next stable registry patch can publish; release authorization is still required.

## Maintaining the template

```sh
python3 -m unittest discover -s tests -p 'test_configure.py' -v
```

Template placeholders use `{{name}}`; configuration fails before writing if it finds an unknown placeholder. JSON-quoted substitutions provide valid TOML and YAML strings for author details and descriptions containing quotes or backslashes. Git, build artifacts and binary assets are not rewritten.
