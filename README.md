
# Interflow Partners Map

Interactive Leaflet/Folium map of exclusive partners. Pins are **orange** and show **only partner names**. German locations are **clustered** for easier viewing.

## View the map on GitHub Pages
1. Create a **public** GitHub repository (e.g., `interflow-partners-map`).
2. Upload the contents of this ZIP (ensure `index.html` is at the repo root).
3. In the repo: **Settings → Pages** → Source: `main` branch, folder: `/ (root)` → **Save**.
4. Open: `https://<your-username>.github.io/<your-repo>/`.

> If you prefer not to use `index.html`, you can keep another filename, but then link to it explicitly (e.g., `/map.html`). For the root URL to work, an `index.html` file is required.

## Update markers
To change markers later, edit the Python that generated this map (or use Folium directly) and rebuild `index.html`, or manually edit the coordinates in your code and regenerate.

## Notes
- The map uses Leaflet assets via CDN, so it requires an internet connection to load tiles.
- The `.nojekyll` file prevents Jekyll from interfering with asset paths.
