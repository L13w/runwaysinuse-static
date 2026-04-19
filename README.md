# runwaysinuse-static

Static landing page for the retired [runwaysinuse.com](https://runwaysinuse.com)
service, deployed via GitHub Pages.

Live at: https://runwaysinuse.com

## What this is

A single-page HTML archive explaining what the project was, with a snapshot of
the dashboard taken at the moment the service was retired (April 2026). No
build step, no JavaScript, no dependencies beyond Google Fonts.

## How this repo relates to the main project

There are two repos:

| Repo | Contents | Purpose |
|------|----------|---------|
| **[L13w/runways-in-use](https://github.com/L13w/runways-in-use)** | FastAPI service, D-ATIS collector, hybrid regex + T5 parser, Azure deployment manifests, database schema | The actual project &mdash; clone this if you want to run the service yourself. |
| **L13w/runwaysinuse-static** (this repo) | A single `index.html` + `CNAME` | Just the retirement landing page at `runwaysinuse.com`. Not the project code. |

They're deliberately separate: this repo has no secrets, no dependencies, and
no history. Its only job is to serve a page at a domain. The project repo is
where the interesting code lives.

## Deployment

Changes to `main` auto-deploy via GitHub Pages. The `CNAME` file points Pages
at `runwaysinuse.com`.
