# ArcGIS Basic Map Viewer

This is a minimal static web page that displays a map using the ArcGIS Maps SDK for JavaScript via the ESM CDN. It uses the OpenStreetMap basemap, so no API key is required.

## Quick Start

- Double-click `index.html` to open it in your browser; or
- Serve the folder locally (recommended) and open `index.html`:
  - PowerShell (Windows):
    - `python -m http.server 8080`
    - or `npx serve -l 8080`
  - Then browse to `http://localhost:8080/index.html`

## Notes

- SDK version used: 4.30 (ESM CDN).
- To use ArcGIS basemaps (e.g., `arcgis-topographic`), configure an API key and set `esriConfig.apiKey` before creating the map.
