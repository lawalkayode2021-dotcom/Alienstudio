# Alien Studio — Mobile-first UI design workspace

A first working foundation for Alien Studio, designed for touch-first Android use and local-first project storage.

## Run it

The app is a static PWA. For service-worker installation/offline caching, host the folder on an HTTPS static host (for example GitHub Pages or Netlify). You can also open `index.html` locally to inspect the interface, but browser restrictions mean service-worker installation requires HTTPS or localhost.

## Included in this build

- Project dashboard and local project persistence
- Native SVG-based design canvas (no external canvas library required in this build)
- Add rectangle, ellipse, text, frame and image objects
- Touch/pointer selection and object dragging
- Pinch zoom, zoom controls and fit-to-screen
- Layers list and page management
- Object properties: name, position, dimensions, fill, opacity, radius, text, font size and weight
- Duplicate and delete
- Quick assets: button, card, navbar, input, avatar and badge
- Undo/redo history
- JSON-based `.alien` export and import
- Basic prototype preview
- Nine introductory UX/UI lessons and exercises
- PWA manifest and service-worker cache shell

## Known limitations / not yet implemented

This is an early functional foundation, not a Figma replacement. The canvas currently supports moving objects but not drag-resize handles, true multi-select, groups, vector path editing, auto-layout, component instances/variants, design tokens UI, prototype link editing, or PNG/SVG export. This build uses native SVG rather than Konva.js; a canvas-engine migration is not necessary unless later performance or feature requirements justify it. The preview is a visual approximation and does not yet execute prototype interactions. Local storage is used for the project index in this first build; large image-heavy projects should move to IndexedDB before production. The service worker must be installed over HTTPS.

## Project data

Projects are stored in browser localStorage in this prototype. Export `.alien` backups regularly. Clearing browser/site data may erase local projects.
