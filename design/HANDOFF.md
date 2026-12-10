# Route planner restyle — handoff

**Chosen design:** H · Floating layout, Terracotta & sage palette (dark).

## What's in this folder
| File | What it is |
|---|---|
| `theme.css` | The design: every color, font, size, corner radius and component style as CSS variables/classes. Source of truth. |
| `reference.html` | A working, static HTML/CSS mockup of the full layout using `theme.css`. Open it in a browser (resize below 720px to see the phone version). The map is a drawing; Leaflet replaces it. |
| `screenshot-desktop.png`, `screenshot-phone.png` | What it should look like. |

## Steps
1. Make a git commit (or a copy of `running-route-planner.html`) first so you can undo anything.
2. Put `theme.css`, `reference.html` and the screenshots in your project folder (e.g. a `design/` subfolder).
3. Open Claude Code in that folder and paste the prompt below.
4. Check each step in the browser against the screenshots before moving on.

## Prompt to paste into Claude Code
```
I'm restyling my running route planner (running-route-planner.html) to a new design.
The design files are in design/: theme.css (source of truth for colors, fonts, sizes),
reference.html (static mockup of the target layout) and two screenshots.

Rules:
- Keep ALL existing functionality and JavaScript logic: routing, Leaflet map, map-click modes,
  stops, avoid zones, distance/units, terrain, paths & parks, Find routes, More routes,
  Export GPX, and the elevation profile. This is a visual/layout change only.
- Use theme.css's variables and classes instead of hard-coded colors.
- Layout: the map fills the whole window. The settings panel floats top-left (360px wide)
  and becomes a bottom sheet under 720px wide. Settings are grouped in an accordion:
  "Route" (route type, start search + Find + my-location button, distance with mi/km
  and slider) is open by default; Stops, Areas to avoid, Terrain, and Paths and parks are
  collapsed rows showing their current value. The "Clicking the map sets"
  (Start / Stop / Avoid zone) control moves out of the sidebar into a toolbar floating
  over the top of the map. The elevation profile becomes a floating card bottom-right
  with Route 1/2/3 pills, More routes and Export GPX.
- Leaflet: style the zoom control, markers, route line (accent color) and avoid-zone
  circles (dashed accent outline, faint accent fill) to match. Switch to a dark basemap
  and tell me which tile provider you chose and its usage terms/attribution.
- Work in small steps and stop after each one so I can check it:
  1) add the fonts + theme.css and apply base colors, 2) floating panel + accordion,
  3) map toolbar + Leaflet styling, 4) elevation card, 5) phone layout.
```

## Notes
- All text colors pass WCAG AA contrast (4.5:1) against their backgrounds.
- Keep the accent (terracotta) to roughly 10% of the screen: the route line, Find routes, the active route pill and the slider.
- On phones, the elevation card is hidden in the mockup; show it after routes are found (for example as a second state of the bottom sheet).
