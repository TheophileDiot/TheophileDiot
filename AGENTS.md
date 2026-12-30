# AGENTS.md

This file provides guidance to AI coding agents working in this repository.

## What this repo is

GitHub profile README repository for the user `TheophileDiot`. The `README.md` at the root is rendered on https://github.com/TheophileDiot. There is no application, no build system, and no test suite — content and a single scheduled workflow are the entire repo.

## Repo layout

- `README.md` — profile content shown on the GitHub profile page.
- `assets/` — self-contained animated SVGs referenced from `README.md`: header and project cards (day, night, and one narrow version that switches theme by itself), section title (day, night), closing shore (one dusk version, wide and narrow). Art and lettering are embedded; each file carries its own `prefers-reduced-motion` fallback.
- `DESIGN.md` — artistic direction for the profile's visuals and copy.
- `.github/workflows/activity.yml` — cron (`*/30 * * * *`) that runs `jamesgeorge007/github-activity-readme` to rewrite the activity section.
- `.github/dependabot.yml` — daily Action version bumps.

## The auto-updated activity section

Inside `README.md`, the block between `<!--START_SECTION:activity-->` and `<!--END_SECTION:activity-->` is **rewritten by the workflow every 30 minutes** (max 10 entries). Do not edit content inside those markers — the next run overwrites it. If the format needs to change, change it via the workflow inputs in `.github/workflows/activity.yml` (e.g. `MAX_LINES`) or by swapping the action, not by editing the generated lines. The `undefined` placeholder occasionally seen in PR links is an upstream action quirk, not a local bug.

## Conventions

- Commits authored by humans use a gitmoji prefix (e.g. `:zap: …`). Most history is automated commits from `github-actions[bot]` and `dependabot[bot]`; ignore those when scanning history for intent.
- There are no linters, formatters, or tests configured. Don't add tooling unless asked.
- The README is public-facing — treat copy and visual changes with the care due a personal bio.
- Visual and copy changes follow `DESIGN.md`. Header and card images are three files each (day, night, narrow): update all three together. The narrow file holds both looks and picks one with an internal `prefers-color-scheme` query. Never combine a width and a theme condition in one `<source>`, because GitHub's theme script overwrites the whole `media` attribute.
