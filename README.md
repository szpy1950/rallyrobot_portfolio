# Rally Robopilot — portfolio site

A small MkDocs site that explains my Rally Robopilot project (a genetic algorithm
that learns to drive a rally car). The actual code is in a separate repository:
https://github.com/GDbateaux/RallyRobotPilot_2025

## Local development

```bash
uv sync
uv run mkdocs serve
```

Then open http://127.0.0.1:8000.

## Deploy

Pushing to `main` builds the site and publishes it to GitHub Pages
(via `.github/workflows/deploy.yml`). Enable it once in
**Settings → Pages → Source: GitHub Actions**.
