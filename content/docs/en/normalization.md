---
title: Markdown Normalization
description: Python scripts for verifying math formulas, links, and embed spacing.
priority: 40
---

Small Python scripts that verify and format Markdown notes before Quartz builds your site.

Quartz requires specific syntax rules for certain Markdown features (such as display math delimiters). These scripts enforce those rules without npm dependencies.

## Standard Workflows

Run all checks from the root of the repository:

```bash
# Verify notes without modifying files
python scripts/main.py --check

# Format notes in place
python scripts/main.py
```

Pass `--root PATH` if your notes live outside the default `content` directory:

```bash
python scripts/main.py --check --root my-notes
```

## Running a Subset of Scripts

You can run specific scripts through `main.py` by naming them on the command line. They will run in the canonical order (`ensure_blank_after_embed` -> `convert_links` -> `check_math`):

```bash
# Check only math formatting and link relative-ness
python scripts/main.py --check check_math convert_links

# Fix only embeds spacing
python scripts/main.py ensure_blank_after_embed
```

Or invoke individual scripts directly:

```bash
python scripts/ensure_blank_after_embed.py [--check] [--root PATH]
python scripts/convert_links.py [--check] [--apply-all] [--root PATH]
python scripts/check_math.py [--check] [--root PATH]
```

## What Each Script Does

### ensure_blank_after_embed.py

Inserts a blank line after stand-alone image or note embeds (`![alt](path)` or `![[note]]`) so surrounding prose renders cleanly across Markdown parsers. Preserves quote prefixes inside blockquotes.

### convert_links.py

Rewrites Obsidian wikilinks (`[[note]]`, `![[image.png]]`) into relative Markdown links with explicit `.md` extensions for notes (`[note](note.md)`, `![image.png](image.png)`). Existing extensionless relative links are updated when their Markdown target exists; missing or ambiguous targets are reported and files are left untouched.

### check_math.py

`remark-math` opens display formulas only when `$$` is alone on its own line. This script moves `$$` delimiters to separate lines, strips leading/trailing spaces in inline math (`$a + b$`), and reports unclosed display blocks or math inside headings.

> [!tip] Adding Your Own Script
> You can easily add a custom script to the pipeline:
> 1. Create a Python file in `scripts/` (e.g., `check_custom.py`).
> 2. Use `import utils` to access shared utilities like `markdown_files(root)` or `display_path(path)`.
> 3. Add your script name and its command to the `SCRIPTS` dictionary in `scripts/main.py`.
>
> Note: please keep code comments in English.

## Local checks and GitHub Actions

Run the project checks locally from the repository root:

```bash
python scripts/main.py --check
python -m unittest discover -s scripts/tests -t .
```

In GitHub Actions, `.github/workflows/quality.yml` runs normalization and script tests, and verifies the Quartz build on pull requests. `.github/workflows/deploy.yml` only builds and publishes the site from `main`; it does not modify files or create commits.

### Advanced users

The prepared `quality.yml` also contains commented jobs for [`editorconfig-checker`](https://github.com/editorconfig-checker/editorconfig-checker) and [Lychee](https://github.com/lycheeverse/lychee). Uncomment a job after installing or configuring the corresponding tool. [`rumdl`](https://github.com/rvben/rumdl) is intentionally not configured in the template: choose a `.rumdl.toml` that matches your own Vault if you want Markdown linting.

Lychee is optional. Download it from the [official repository releases](https://github.com/lycheeverse/lychee/releases), then uncomment the `links` job in `.github/workflows/quality.yml` to enable URL, local path, redirect, and anchor checking. Its settings are in `lychee.toml`.

### Normalization check

CI fails when notes do not follow the canonical format. Apply the changes locally and commit them yourself:

```bash
python scripts/main.py
python scripts/main.py --check
```
