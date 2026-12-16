# GitHub Actions Auto-Sync & Pages Deploy (`.github/workflows`)

## Purpose
- `sync-catalog.yml` runs automatically on every `push` to `main` (and can also be triggered manually under **Actions -> Sync EPIC_Series & Deploy Pages -> Run workflow**).
- Scans `EPIC_Series/*` dynamically: every top-level folder under `EPIC_Series/` becomes a main tab, any nested subfolders become sub-tabs, and all `.mp4` video files become playable episodes in `src/config/catalog.json`.
- Commits the refreshed `src/config/catalog.json` back to the repository and publishes the site to GitHub Pages.
