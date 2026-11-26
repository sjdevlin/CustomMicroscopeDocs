# Documentation Maintenance

This site is a MkDocs documentation repository hosted from GitHub and published with GitHub Pages.

## Where the docs live

- Repository: [sjdevlin/CustomMicroscopeDocs](https://github.com/sjdevlin/CustomMicroscopeDocs)
- Published site: [https://sjdevlin.github.io/CustomMicroscopeDocs/](https://sjdevlin.github.io/CustomMicroscopeDocs/)
- Main content directory: `docs/`
- Site navigation: `mkdocs.yml`
- Deployment workflow: `.github/workflows/pages.yml`

## How to edit

1. Edit Markdown files in `docs/`.
2. Add screenshots or photos under `docs/assets/images/`.
3. Update navigation in `mkdocs.yml` if a page is added, renamed, or reordered.
4. Preview locally with `mkdocs serve`.
5. Commit and push to `main` to trigger GitHub Pages deployment.

## Local preview

No real need to view the pages on a local server - you can always preview what your changes will look like in VS code by pressing Ctrl+Shift+V (Cmd+Shift+V on Mac) - this will toggle the code editor and the preview screen so you can see the impact of any markup or content changes in real time.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

