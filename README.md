# bblite-docs

Source of the bblite documentation site:
**<https://denisbertini.github.io/bblite-docs/>**

Project repo: <https://github.com/denisbertini/bblite>

## Editing

- content in `docs/`, navigation in `mkdocs.yml` (mkdocs-material)
- keep claims honest: every number names the system it was measured on;
  every capability row matches a gate in the project repo
  (see `docs/validation.md`)

## Build locally

```bash
pip install 'mkdocs-material>=9.5'
mkdocs serve            # live preview
mkdocs build --strict   # what CI enforces
```

Deployments run on push to `main` via GitHub Pages (`.github/workflows/docs.yml`).
