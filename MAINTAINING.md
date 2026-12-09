# Maintaining JOreSatTrak Academy

This guide explains how to build and preview the site locally with **Zensical**, publish it via **GitHub Pages**, add new tutorials or tracks, and keep JOreSatTrak's **Help ▸ Tutorials** menu aligned with the site.

---

## 1. Local preview and build with Zensical

This repository uses [Zensical](https://zensical.org/) (the modern successor to Material for MkDocs).

### First-time setup (macOS / Linux)

```bash
cd /Users/ffelix/Workspaces/JOreSatTrak_Academy/joresattrak-academy
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip zensical
```

### Live local preview

Start the local development server with automatic reload:

```bash
source .venv/bin/activate
zensical serve
```

Open the URL printed in the terminal (usually `http://127.0.0.1:8000`) in your browser. Every edit to a Markdown file under `docs/` or to `zensical.toml` rebuilds in milliseconds.

### Production build check

Before pushing, verify that a clean build succeeds with zero issues:

```bash
zensical build --clean
```

The static HTML output is written to `site/` (which is listed in `.gitignore` and must never be committed).

---

## 2. Enabling GitHub Pages (one-time setup)

The workflow `.github/workflows/publish.yml` builds and publishes the site automatically on every push to `main`. To activate it on GitHub:

1. Ensure your GitHub repository is named **`joresattrak-academy`** (`Settings → General → Repository name`).
2. Push your local `main` branch to GitHub:
   ```bash
   git push -u origin main
   ```
3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **GitHub Actions**.
5. Open the **Actions** tab and check the **Publish JOreSatTrak Academy** workflow run. When both `build` and `deploy` jobs finish, your site is live at:
   `https://ffelixr.github.io/joresattrak-academy/`

You can also trigger a rebuild manually at any time from **Actions → Publish JOreSatTrak Academy → Run workflow**.

---

## 3. URL contract (do not break shipped links)

Released versions of JOreSatTrak link directly from **Help ▸ Tutorials** to pages on this site:

- Academy home: `/`
- Getting started: `/getting-started/`
- Track overview: `/<track-slug>/`
- Tutorial: `/<track-slug>/<NN-slug>/`

**Rule:** Once a slug is published (even as a "Coming soon" page), **never rename or delete its folder**. If a page must move, keep a redirect at the old path.

---

## 4. Turning a "Coming soon" page into a tutorial

1. Copy the structure from `templates/tutorial-template.md` into the target `docs/<track>/<NN-slug>/index.md`.
2. Store screenshots and SVG diagrams in `docs/<track>/<NN-slug>/images/`.
3. Preview locally with `zensical serve` on a half-screen window or tablet to verify equations (MathJax), admonitions and screenshots.
4. Update the tutorial's status from `Coming soon` to `Published` in `docs/<track>/index.md` and `README.md`.
5. Run `zensical build --clean`, commit and push to `main`.

---

## 5. Adding a new track (e.g. Orbital mechanics, Constellation design)

1. Create a new sibling folder under `docs/`, for example `docs/orbital-mechanics/`.
2. Add `docs/orbital-mechanics/index.md` (track overview) and numbered tutorial folders (`01-.../index.md`, etc.).
3. Add the new track to `nav` in `zensical.toml` and convert its card on `docs/index.md` from `Planned` to `Active`.
4. To expose the new track in JOreSatTrak's **Help ▸ Tutorials** menu, update `src/main/resources/jsattrak/help/academy-tutorials.json` in the `JOreSatTrak` repository before the next even-numbered public release (no Java code changes are needed).

---

## 6. Writing style checklist (EU institutional English)

Follow the European Commission *English Style Guide*:

- Use British spelling as adopted by the EU institutions (*organisation*, *analyse*, *centre*, *licence* as a noun, *programme* except *computer program*).
- Avoid American or British slang, colloquialisms and ornate prose.
- Write short, clear sentences in the active voice and address the reader as "you".
- Format dates as `9 December 2026` and SI units with a space (`20 200 km`, `1575.42 MHz`).
- Define every acronym on first use on each page.
- Follow international standard terminology (IS-GPS-200, Galileo OS SIS ICD, RTCA DO-229, ICAO Annex 10, EGNOS SDDs) and match the terms used in JOreSatTrak's in-app Learn panels.

---

## 7. Archiving releases on Zenodo (DOI) and citation

1. Sign in to [Zenodo](https://zenodo.org/) with your GitHub account.
2. Go to **GitHub** in your Zenodo settings and flip the switch **ON** for `ffelixr/joresattrak-academy`.
3. Create a GitHub Release (for example tag `v1.0` when the GNSS & SBAS track is complete). Zenodo automatically archives the release and issues a DOI.
4. Add the DOI (and your ORCID iD) to `CITATION.cff` and `docs/about.md`.

---

## 8. Optional personal-branding upgrades

- **About page & social links:** Fill in your biography, ORCID iD and LinkedIn URL in `docs/about.md` and `zensical.toml` (`[[project.extra.social]]`).
- **Custom domain:** Point a CNAME DNS record (e.g. `academy.yourdomain.eu`) to `ffelixr.github.io` and enter the domain under **Settings → Pages → Custom domain**. GitHub Pages automatically redirects `ffelixr.github.io/joresattrak-academy/` so existing JOreSatTrak releases keep working.
- **Comments (Giscus):** Enable GitHub Discussions on the repository and configure [giscus.app](https://giscus.app/) if you want reader Q&A at the bottom of tutorials.
- **Privacy-friendly analytics (GoatCounter):** Register a free account at [goatcounter.com](https://www.goatcounter.com/) and include its script in `extra_javascript` if you want aggregate readership counts without cookies.
