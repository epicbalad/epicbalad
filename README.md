# EpicAnime OTT — Auto-Synced `EPIC_Series` Architecture (No Cloudflare Needed)

Configured for **`https://github.com/epicbalad/epicbalad`** with **GitHub Pages** and automatic folder-to-tab syncing from **`EPIC_Series/`**.

---

## 1. Directory Structure

```text
epicbalad/
├── index.html                          # Main OTTplay-style web player & auto-tab interface
├── README.md                           # This guide
├── .github/
│   └── workflows/
│       ├── README.md                   # Workflow documentation
│       └── sync-catalog.yml            # Auto-scans EPIC_Series/* on push & deploys GitHub Pages
├── EPIC_Series/
│   ├── README.md                       # Folder rules for EPIC_Series
│   ├── ALEXANDER/                      # -> Becomes Main Tab: "ALEXANDER"
│   ├── ILLIAD/                         # -> Becomes Main Tab: "ILLIAD"
│   ├── ODESSEY/                        # -> Becomes Main Tab: "ODESSEY"
│   └── PERICLIS/                       # -> Becomes Main Tab: "PERICLIS"
└── src/
    ├── config/
    │   ├── README.md                   # Config schema reference
    │   ├── site_settings.json          # Brand name, free preview count (10), member pass code
    │   └── catalog.json                # Auto-generated from EPIC_Series/* by GitHub Actions
    └── styles/
        ├── README.md                   # CSS variable & class guide
        └── main.css                    # Dark-mode OTT styling
```

---

## 2. How Updating Folders & Episodes Works Automatically

You can manage everything directly in GitHub's web UI without editing code:

1. **Add a New Story Series Tab:** Create a new folder under `EPIC_Series/` (for example, `EPIC_Series/AENEID/`) and upload at least one `.mp4` file inside it. When committed to `main`, **AENEID** automatically appears as a main tab in the top navigation bar.
2. **Rename a Story Series Tab:** Rename any folder inside `EPIC_Series/` directly on GitHub (for example, changing `ILLIAD` to `ILIAD` or `ODESSEY` to `ODYSSEY`). On push to `main`, the tab name on your website updates automatically to match the new folder name.
3. **Add New Episodes:** Upload new `.mp4` files inside `EPIC_Series/ALEXANDER/` (or any series folder) and commit to `main`. GitHub Actions automatically adds them in sorted order to that series tab and the **Home** discovery rails.
4. **Optional Sub-Tabs (Batches / Volumes):** If you put nested folders inside a series folder (e.g., `EPIC_Series/ALEXANDER/Batch_01/` and `EPIC_Series/ALEXANDER/Batch_02/`), the site automatically renders sub-tabs under that series tab. If you put `.mp4` files directly inside `EPIC_Series/ALEXANDER/`, all episodes display immediately without needing sub-tabs.

---

## 3. First-Time Setup on GitHub (`https://github.com/epicbalad/epicbalad`)

1. Unzip `epicbalad_epic_series_ott.zip` on your computer.
2. Upload `index.html`, `README.md`, `.github/`, `EPIC_Series/`, and `src/` to the **root** of `https://github.com/epicbalad/epicbalad` and commit to `main`.
3. In your GitHub repository, open **Settings -> Pages**.
4. Under **Build and deployment -> Source**, select **GitHub Actions**.
5. Once the **Sync EPIC_Series & Deploy Pages** workflow completes (under the **Actions** tab), your live OTT site is ready at **`https://epicbalad.github.io/epicbalad/`**.
