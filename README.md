# SkillsTutorials.in Visualizers

Static scenario data for the interactive Visualizer Lab embedded on SkillsTutorials.in. The Blogger page loads a small catalog first and fetches an individual lifecycle JSON only when a reader opens it.

## Repository layout

- `catalog.json`: card metadata and the existing category rail order.
- `scenarios/<scenario-id>.json`: complete lifecycle payload for one visualizer.
- `.github/workflows/validate-and-publish.yml`: validates JSON and publishes GitHub Pages after successful pushes to `main`.

## Enable GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, set the source to **GitHub Actions** (if it is not already selected).
3. Push the repository contents to `main`. The included workflow validates the JSON and deploys the repository to Pages automatically.
4. Wait for the Pages deployment to complete in the **Actions** tab. The catalog URL will be:

   `https://devskillstutorials.github.io/skillstutorials-visualizers/catalog.json`

The scenario URLs are under the same base URL, for example:

`https://devskillstutorials.github.io/skillstutorials-visualizers/scenarios/aspnet-core-app-lifecycle.json`

## Publish workflow

1. Update the relevant scenario JSON file.
2. Update its catalog metadata only if its title, category, summary, theme, badge, or stage count changes.
3. Commit and push to `main`.
4. GitHub Actions validates the catalog and JSON files. GitHub Pages publishes the updated files automatically once Pages is enabled.

For production releases that need deterministic cache behavior, create a Git tag (for example `v1.0.1`) and use the matching jsDelivr version URL. Avoid relying on `@main` as a pinned production version.

## Current migration snapshot

The extracted catalog contains 82 lifecycle scenarios across 8 category rails and 609 playback steps. Each lifecycle is stored in its own JSON file.

## Data integrity

The migration preserves the original scenario IDs and full scenario objects, including node IDs, step IDs, explanations, code, active lines, variables, and events. Do not rename IDs without updating saved progress/deep links.
