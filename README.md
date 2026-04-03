# David's Copier Python Template

My [Copier](https://copier.readthedocs.io/) template for bootstrapping Python projects.

## What You Get

| Function | Tool |
|---|---|
| Package Manager | [uv](https://docs.astral.sh/uv/) |
| Task Runner | [just](https://github.com/casey/just)|
| Type Checking | [ty](https://docs.astral.sh/ty/)|
| Linter, Formatter | [ruff](https://docs.astral.sh/ruff/) |
| Testing | [pytest](https://pytest.org/) |
| Docs | [Zensical](https://zensical.org/) + [mkdocstrings](https://mkdocstrings.github.io/) |
| Git hooks | [prek](https://prek.j178.dev/) |
| CLI framework | [Typer](https://typer.tiangolo.com/)
| Changelog | [git-cliff](https://git-cliff.org/) |
| Security | [gitleaks](https://github.com/gitleaks/gitleaks), [pysentry-rs](https://pysentry.com/), [semgrep](https://semgrep.dev/) |
| Dependency updates |  [Dependabot](https://renovateapp.com/) |


## Quick Start

### Prerequisites

- Python 3.14+
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (recommended), [pipx](https://pipx.pypa.io/), or pip
- [Copier](https://copier.readthedocs.io/) and [copier-template-extensions](https://github.com/copier-org/copier-template-extensions)

**Install uv:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Install copier with uv:**

```bash
uv tool install copier --with copier-template-extensions
```

### Generate a Project

```bash
copier copy --trust gh:davidciani/copier-python-template my-project
```

Or from a local clone:

```bash
copier copy --trust /path/to/copier-python-template my-project
```

> **Note:** The `--trust` flag is required because this template uses custom Jinja2 extensions for features like auto-detecting git user info and generating slugified package names. These extensions are safe to use but Copier warns about them by default.


## Documentation

For the full user guide, template options, and contributing instructions, see the [documentation site](https://davidciani.github.io/copier-python-template/).

## License

This template is released under the MIT License. Derived from [copier-astral](https://github.com/ritwiktiwari/copier-astral), Copyright (c) 2026 Ritwik Tiwari, and [cookiecutter-pypackage](https://github.com/audreyfeldroy/cookiecutter-pypackage), Copyright (c) 2025 Audrey M. Roy Greenfeld.