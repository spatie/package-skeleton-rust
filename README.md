# {{description}}

[![Latest version on crates.io](https://img.shields.io/crates/v/{{crate_name}}.svg?style=flat-square)](https://crates.io/crates/{{crate_name}})
[![Tests](https://img.shields.io/github/actions/workflow/status/{{owner}}/{{repository}}/ci.yml?branch=main&style=flat-square)](https://github.com/{{owner}}/{{repository}}/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://github.com/{{owner}}/{{repository}}/blob/main/LICENSE.md)
[![Total downloads](https://img.shields.io/crates/d/{{crate_name}}.svg?style=flat-square)](https://crates.io/crates/{{crate_name}})

<!--delete-->
---
Use this template to create a Rust package:

1. Press the "Use this template" button to create a new repository with this skeleton's contents.
2. Install [GitHub CLI](https://cli.github.com/), run `gh auth login` with repository Administration write access, and clone your new repository with its GitHub `origin` remote.
3. Run `python3 configure.py` (Windows: `py -3 configure.py`) to replace the placeholders, configure GitHub settings and remove the template-only files. Use `--no-github` for offline/CI configuration.
4. Have fun creating your package.

Requires Python 3.11+ for configuration and [Rust](https://rustup.rs/) 1.89+ for the library. See [SKELETON.md](SKELETON.md) for template maintenance and non-interactive use.

---
<!--/delete-->
{{description}}

## Support us

[<img src="https://spatie.be/github-ad-image/{{repository}}.jpg" alt="Support Spatie's open source work" width="419px" />](https://spatie.be/github-ad-click/{{repository}})

We invest a lot of resources into creating [best in class open source packages](https://spatie.be/open-source). You can support us by [buying one of our paid products](https://spatie.be/open-source/support-us).

We highly appreciate you sending us a postcard from your hometown, mentioning which of our package(s) you are using. You'll find our address on [our contact page](https://spatie.be/about-us). We publish all received postcards on [our virtual postcard wall](https://spatie.be/open-source/postcards).

## Installation

Requires Rust 1.89 or newer. Once the crate is published:

```sh
cargo add {{crate_name}}
```

Before publication, use a path dependency from a neighboring application:

```toml
[dependencies]
{{crate_name}} = { path = "../{{repository}}" }
```

## Usage

```rust
use {{crate_import}}::greet;

assert_eq!(greet("Freek"), "Hello, Freek!");
```

See the [usage guide](https://github.com/{{owner}}/{{repository}}/blob/main/docs/usage.md).

## Testing

```sh
cargo test --locked --all-targets --all-features
cargo test --locked --doc --all-features
```

See [all quality checks](https://github.com/{{owner}}/{{repository}}/blob/main/docs/testing.md). The README and Markdown guides are tested by rustdoc, including setup on hidden `# ` lines.

## Changelog

See [CHANGELOG.md](https://github.com/{{owner}}/{{repository}}/blob/main/CHANGELOG.md).

## Contributing

See [CONTRIBUTING.md](https://github.com/{{owner}}/{{repository}}/blob/main/CONTRIBUTING.md) and the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/).

Using an AI coding agent? Load Apollo's [rust-best-practices skill](https://github.com/apollographql/skills/tree/main/skills/rust-best-practices) when writing or reviewing code in this package.

### Release setup

Configuration automatically enables Discussions, disables Projects and Wiki, and creates the `release` environment without required reviewers, with administrator bypass disabled and exactly one custom deployment tag rule, `v*`. An active tag ruleset restricts creation, updates and deletion of `v*` tags to maintainers and admins. Existing protections are verified, never overwritten. Setup requires an authenticated GitHub CLI with Administration write access and organization approval where applicable. No token is stored in this repository.

If setup was skipped or refused, authenticate and run `python3 scripts/setup-github.py`. Review conflicts at [environment settings](https://github.com/{{owner}}/{{repository}}/settings/environments); repository features are at [settings](https://github.com/{{owner}}/{{repository}}/settings). The command exits nonzero if setup remains incomplete, leaves the configured files in place, and prints the remaining steps:

1. Review Cargo.toml and `cargo package --list`, and require [green CI](https://github.com/{{owner}}/{{repository}}/actions/workflows/ci.yml).
2. Obtain explicit authorization for the first stable manual crates.io publication. If the manifest has `publish = false`, remove it only when authorized. Use a local crates.io token for this initial publication, not a GitHub Actions secret. Trusted publishing cannot create a new crate.
3. After the crate exists, open [{{crate_name}} settings](https://crates.io/crates/{{crate_name}}/settings) and add a GitHub trusted publisher: owner `{{owner}}`, repository `{{repository}}`, workflow `release.yml`, environment `release`.

The configurator never tags, pushes or publishes. Later authorized releases use the generated workflow and must be the next stable patch on `main`; major and minor releases are rejected. See [releasing](docs/releasing.md).

## Security Vulnerabilities

Report vulnerabilities privately using the instructions in [SECURITY.md](https://github.com/{{owner}}/{{repository}}/blob/main/SECURITY.md).

## Credits

- [{{author_name}}](https://github.com/{{author_username}})
- [All contributors](https://github.com/{{owner}}/{{repository}}/graphs/contributors)

## License

The MIT License (MIT). See [LICENSE.md](https://github.com/{{owner}}/{{repository}}/blob/main/LICENSE.md).
