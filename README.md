# iMessage Exporter — landing site

Public landing page and download host for **iMessage Exporter**, a small Mac app that exports iMessage conversations as Markdown.

- **Live site:** <https://rcclayton.github.io/imessage-exporter-site/>
- **Latest release:** <https://github.com/rcclayton/imessage-exporter-site/releases/latest>
- **Source code:** private (`rcclayton/Messages-to-Markdown-App`)

## What's in this repo

| File | Purpose |
|---|---|
| `index.html` | The one-page landing site. |
| `styles.css` | All styling. Hand-written, no framework. Supports light + dark mode automatically via `prefers-color-scheme`. |
| `README.md` | This file. |

## Updating the download button

The hero CTA and the step-1 link point at:

```
https://github.com/rcclayton/imessage-exporter-site/releases/download/v0.1.0/iMessageExporter-0.1.0.dmg
```

When a new version ships:

1. Cut a new release on this repo with `gh release create vX.Y.Z dist/iMessageExporter-X.Y.Z.dmg --notes ...`
2. Update the version (`v0.1.0`) in `index.html` — search for `v0.1.0` and replace.
3. Update the size / `v0.1.0` label in the hero button's second line.
4. Commit + push.

GitHub Pages will redeploy automatically on push to `main`.

## Local preview

```bash
cd path/to/imessage-exporter-site
python3 -m http.server 8080
# then open http://localhost:8080
```

No build step. Edit, refresh.
