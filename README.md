# Workflow Templates

Reusable GitHub Actions workflows. Each folder is one template, named `<stack>-<job>`.

## Templates

| Folder | What it does |
|---|---|
| `compose-validate` | Validates Docker Compose files and YAML syntax, and blocks committed databases |
| `image-library-audit` | Validates images and opens a PR that removes exact duplicates |
| `jekyll-content-check` | Checks Markdown names, front matter and links, then builds the site |
| `jekyll-pages-deploy` | Builds Jekyll on pull requests and deploys to GitHub Pages from `main` |
| `script-check` | Checks shell scripts, Python and JSON |

## Usage

Copy the **contents** of a template into the root of your repo:

```bash
cp -r Workflow_template/compose-validate/. /path/to/your-repo/
```

Several templates share file names (`ci.yml`, `dependabot.yml`). To combine templates, rename the workflow files and merge the `dependabot.yml` entries first, or they will overwrite each other.

## Requirements

### compose-validate

Compose files must end in `compose.yml` or `compose.yaml`.

### image-library-audit

- Images go in `Logo/`. The audit writes `LOGO-INVENTORY.md`.
- The default branch is `main`.
- Enable **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**.

Run the audit locally (needs Pillow):

```bash
python scripts/logo_audit.py
```

This rewrites `LOGO-INVENTORY.md`. Add `--remove-duplicates` to delete duplicate images.

### jekyll-content-check

- Expects `_layouts/`, `_posts/`, `_docs/` and `_projects/`, with posts served under `/blog/`.
- Posts are named `YYYY-MM-DD-title.md`.

```bash
pip install -r .github/requirements.txt
python3 .github/scripts/check_md.py
```

### jekyll-pages-deploy

- Needs a `Gemfile` that builds on Ruby 4.0.
- Set **Settings → Pages → Source** to **GitHub Actions**.
- The recipe validator is written for a French recipe site. It reads `category_list` from `_config.yml`. Remove `validate-recipes.yml` and `scripts/validate_recipes.py` for other sites.

```bash
pip install pyyaml
python scripts/validate_recipes.py
```

### script-check

No setup. Shell scripts are detected by their shebang.

## Maintenance

- Dependabot files inside a template take effect once copied to the root of a repo.
- Ruby versions are updated by hand.
