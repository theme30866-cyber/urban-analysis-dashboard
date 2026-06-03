# Urban Analysis Dashboard

A live, browser-based site-analysis tool for landscape architecture and urban-design briefs, skinned in the **desertINK** ink-on-paper design system.

Load a project KMZ/KML boundary and the dashboard generates:

- **Macro context** — drive-time routes (OSRM) to Dubai landmarks, distance rings, connectivity stats, layer toggles
- **Site Analysis brief** — plan maps, amenity matrix, sun-path & wind-rose, viewpoint cones with satellite previews and Street View links, opportunities/constraints, landscape implication
- **Site Scorecard** — synthesized executive grade with five weighted metrics (connectivity, amenity access, view quality, site capacity, climate resilience) and an auto-written verdict
- **Viewpoint Inspector** — click any cone (on the plan map or a card) to study the view, set a score, and watch the scorecard recompute live
- **Diagrams** — Chart.js charts (climate, mobility, program mix, accessibility)

## Run locally

It's a single `index.html` with local fonts. Open in a browser via any static server (the maps and routing require an internet connection):

```bash
python -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly from the filesystem also works for most features; OSM/Overpass amenity queries may need a real `http://` origin.

## Stack

- Leaflet 1.9.4 (maps)
- Chart.js 4.4.1 (diagrams)
- JSZip 3.10.1 (KMZ parsing)
- OSRM public router (drive-time routes)
- Overpass API (amenities)
- ESRI World Imagery (satellite tiles for viewpoint previews)

All loaded from CDN at runtime.

## Design system

desertINK — Century Gothic, ink near-black `#1A1714`, brand yellow `#FDBF14`, zero corner radius, hairline rules, single hot accent.
