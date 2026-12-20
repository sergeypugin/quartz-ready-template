# Obsidian & Quartz Template

[English](README.md) | [Русский](README.ru.md)

[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-22C55E?logo=github-actions&logoColor=white)](https://pages.github.com/)
[![Quartz 5](https://img.shields.io/badge/Engine-Quartz%205-7C3AED?logo=obsidian&logoColor=white)](https://quartz.jzhao.xyz)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE.md)

[![Use this template](https://img.shields.io/badge/Use_this_template-2ea44f?style=for-the-badge&logo=github)](https://github.com/sergeypugin/quartz-ready-template/generate)

A ready-to-use, configured, and optimized template for instantly publishing notes and knowledge bases from [Obsidian](https://obsidian.md/) as a static website powered by [Quartz 5](https://quartz.jzhao.xyz/).

## Contents

<!-- toc -->
- [GitHub vs Quartz](#github-vs-quartz)
- [Quick start: create your website in 1 minute](#quick-start-create-your-website-in-1-minute)
  - [Tips for use](#tips-for-use)
- [Local setup and testing](#local-setup-and-testing)
  - [Service files and Git](#service-files-and-git)
- [Quality checks](#quality-checks)
  - [Advanced users](#advanced-users)
- [Documentation](#documentation)
<!-- tocstop -->

For contribution guidelines, see [CONTRIBUTING](CONTRIBUTING.md).

[Example site built with this template](https://sergeypugin.github.io/itmo-notebook) | [Example site from the Quartz 5 documentation](https://quartz.jzhao.xyz)

---

## GitHub vs Quartz

GitHub Markdown does not support most of Obsidian's convenient Markdown features. This template renders the following correctly on the site:
- **Wiki-links:** `[[Note name]]` and `[[Note name|Custom text]]` with automatic path resolution.
- **Callouts:** `> [!quote]`, `> [!success]`, `> [!bug]`, and more. Folding and custom titles are supported (`> [!note]- Clarification`, `> [!important]+ Important!`).
- Support for Obsidian Bases (`.base`) and Canvas (`.canvas`) files, and much more

## Quick start: create your website in 1 minute

1. Click the green **Use this template** button at the top of this page and select **Create a new repository**
2. In your new repository, go to **Settings** > **Pages** and select **GitHub Actions** as the deployment source
3. Clone the repository to your computer
4. Edit `content/index.md` or add notes, then commit and push your changes to `main`. Future pushes to `main` deploy the site automatically
5. Find the site URL in **Settings** > **Pages**. Project sites usually use `https://{user}.github.io/{repo}`

For custom-domain setup, see the [Quick Start guide](content/docs/en/quick-start.md).

>[!important]
>Make sure that the `content/` folder always contains an `index.md` note. This is the page that opens when visiting `https://{user}.github.io/{repo}`. Without it, the site will not be published

>[!note]
>When you click on a folder on the site, its `index.md` opens if it exists; otherwise, a simple list of all files in the folder is shown

>[!tip]
>To set your own text in the top-left corner instead of `Quartz 5`, go to `quartz.config.yaml` and enter your text in this block instead of `Quartz 5`:
> ```yaml
> configuration:
>   pageTitle: Quartz 5
> ```
>
### Tips for use

>[!important]
>For convenience when working with notes, it is recommended to open the `content/` folder as your Vault rather than opening the repository itself. The folder name may be inconvenient if you have multiple Vaults. To change the name of the notes folder:
>1. Rename the `content/` folder to whatever you prefer. The best option is your repository name
>2. Go to `.github/workflows/deploy.yml` and make the following change:
> ```yml
> # Before:
>       - name: Build Quartz
>         run: npx quartz build
>
> # After (for example, if the folder is named notes):
>       - name: Build Quartz
>         run: npx quartz build -d notes
> ```
>Now, after every `push` to the repository, the notes folder used for the site will change to the one you specified.

>[!tip]
>You can name notes not in English, but when copying a site link it often turns into something like this: `https://{user}.github.io/{repo}/path/to/note/#%D0%B4%D0%BE%D0%B1%D1%80%D0%BE-%D0%BF...`.
>
>To avoid this, it is recommended to name notes in English without spaces and use the `title` property for their display names, which is automatically extracted from the note on the site. You can see an example of this approach in the pre-created `content/index.md` file.

>[!note]
>If you want to change the interface language to Russian, go to `quartz.config.yaml` in the repository root and replace `locale: en-US` with `locale: ru-RU`. I personally prefer not to do this because the site's font is not designed for Russian, so the text may appear smaller.

## Local setup and testing

To preview the site locally, you need [Node.js](https://nodejs.org/) (version 22.22 or newer). Go to the root of the cloned repository and run:

```bash
# 1. Install dependencies
npm ci

# 2. Install Quartz plugins
npx quartz plugin install --from-config

# 3. Start the local server (if the folder is the default 'content')
npx quartz build --serve

# If you renamed the folder (for example, to notes):
npx quartz build --serve -d notes
```

After running these commands, the terminal will print the address where the site is available. It is usually [http://localhost:8080](http://localhost:8080). Changes to files in the `content/` folder automatically refresh the page.

### Service files and Git
The following directories are created while installing dependencies and building locally:
- `node_modules/` -- project libraries and dependencies
- `public/` -- the compiled static site (HTML, JS, CSS, generated graphs)
- `.quartz-cache/` -- the Markdown parser cache for faster subsequent builds

All these folders are listed in `.gitignore`, so they will not be added to your GitHub repository.

## Quality checks

The quality workflow checks the project-specific normalization and script tests. It does not install local hooks or require optional quality tools by default.

The project-specific `scripts/main.py` remains necessary. It converts Obsidian wiki-links, resolves attachments, formats mathematical expressions, and checks the project's normalization rules. Use `python scripts/main.py` to apply those changes.

### Advanced users

The template leaves stricter checks opt-in. [`editorconfig-checker`](https://github.com/editorconfig-checker/editorconfig-checker) can enforce `.editorconfig`; [Lychee](https://github.com/lycheeverse/lychee) can check URL reachability, HTTP responses, redirects, local paths, and anchors; [`rumdl`](https://github.com/rvben/rumdl) can lint and format Markdown. For the first two tools, install or review the tool and uncomment the prepared job in [.github/workflows/quality.yml](.github/workflows/quality.yml). For `rumdl`, create a `.rumdl.toml` that matches your own Vault instead of inheriting a universal style.

Lychee's ready-to-use settings are in [lychee.toml](lychee.toml).

See [CONTRIBUTING](CONTRIBUTING.md) for the full workflow.

## Documentation

- [Official Quartz documentation](https://quartz.jzhao.xyz/)
- [Quartz source repository on GitHub](https://github.com/jackyzha0/quartz)
