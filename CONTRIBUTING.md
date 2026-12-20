# Contributing

Thanks for improving the template. The repository keeps site deployment separate from project checks.

## Contents

<!-- toc -->
- [Local setup](#local-setup)
- [Checks](#checks)
- [Advanced users: optional quality checks](#advanced-users-optional-quality-checks)
- [Site preview](#site-preview)
- [GitHub Actions](#github-actions)
<!-- tocstop -->

## Local setup

Install Node.js 22.22 or newer and Python 3. The template does not install local hooks by default.

## Checks

Run the project checks manually from the repository root:

```bash
python scripts/main.py --check
python -m unittest discover -s scripts/tests -t .
```

The quality workflow runs the project normalization and script tests. The deploy workflow only builds and publishes the site.

## Advanced users: optional quality checks

The template keeps three stricter tools available but disabled by default:

- [`editorconfig-checker`](https://github.com/editorconfig-checker/editorconfig-checker) checks every file against `.editorconfig`
- [Lychee](https://github.com/lycheeverse/lychee) checks URL reachability, HTTP responses, redirects, local paths, and anchors
- [`rumdl`](https://github.com/rvben/rumdl) checks Markdown style and can format Markdown files according to a user-defined config

To enable `editorconfig-checker` or Lychee in CI:

1. install the needed tool or review its prepared GitHub Action job
2. uncomment the corresponding job in [.github/workflows/quality.yml](.github/workflows/quality.yml)
3. add the job to `build-check.needs` if the check should be required before the PR build

For Lychee, download the binary from the [official repository releases](https://github.com/lycheeverse/lychee/releases), review [lychee.toml](lychee.toml), and run:

```bash
lychee --version
lychee --verbose --no-progress .
```

To use `rumdl`, install it separately and add a `.rumdl.toml` suited to your Vault. The template intentionally does not prescribe one universal Markdown style or add a rumdl job to CI.

The project-specific script converts Obsidian wiki-links to relative Markdown links, resolves attachments, formats mathematical expressions, and validates project-specific link rules. Use it to apply the project normalization:

```bash
python scripts/main.py
```

## Site preview

```bash
npm ci
npx quartz plugin install --from-config
npx quartz build --serve
```

The local site is usually available at [http://localhost:8080](http://localhost:8080).

## GitHub Actions

- `quality.yml` runs normalization and script checks. Pull requests also get a Quartz build check without publication; Lychee and EditorConfig jobs are prepared but commented out
- `deploy.yml` only builds and publishes the site from `main`; it does not format files or commit changes

Do not expect CI to modify your branch. Run the normalizer locally, review the diff, and commit the result yourself.
