## Tree Explorer

Community-driven web app to discover, map, and learn about urban trees. Includes an interactive map, simple tree submissions, a basic admin panel, community leaderboard, and bilingual UI (English/Bahasa Indonesia).

### Demo
- Open `dist/index.html` after a build, or run the dev server (see below).

## Features
- **Interactive map**: Explore trees with Leaflet layers (Light/Dark/Satellite) and rich popups.
- **Filterable list**: Filter by tree type and girth; click list items to focus the map marker.
- **Add Tree modal**: Click on the map to set location, then submit details. In-memory only.
- **Admin panel (prototype)**: Manage trees and users client-side.
  - Login with password: `admin123`
  - Add/edit/delete trees and users (no backend persistence)
- **Community**: Simple leaderboard and upcoming events section.
- **Learn**: Static educational content.
- **Bilingual UI**: English and Bahasa Indonesia language switcher.

## Tech Stack
- **Svelte 5** (component framework)
- **Vite 7** (bundler/dev server)
- **Leaflet 1.9** (maps) + Carto/Google tiles
- **Tailwind CSS (CDN)** for styling
- **vite-plugin-singlefile** to produce a single-file build artifact

## Getting Started

### Prerequisites
- Node.js 18+ and npm 9+ recommended

### Install
```bash
npm install
```

### Development
```bash
npm run dev
```
Then open the URL shown in the terminal (by default `http://localhost:5173`).

### Build
```bash
npm run build
```
The production build is emitted to `dist/`. This project uses `vite-plugin-singlefile`, so the output is a single self-contained `index.html` by default.

### Preview Production Build
```bash
npm run preview
```

## Usage Notes
- **Data persistence**: All data is in-memory within the browser session. Refreshing the page resets trees/users to the seeded demo data.
- **Admin**: Click “Admin Login” in the header; use password `admin123`. This is for demo purposes only.
- **Adding a tree**: Click “Add Tree”, then click on the map to set coordinates. Submit the form to add it to the session.
- **Localization**: Use the language dropdown (EN/ID) in the header. Some content is translated; static copy may remain in English.

## Project Structure
```
Tree Explorer/
  src/
    App.svelte      # Main app UI, map logic, modals, admin views
    main.js         # Svelte mount + global CSS import
    app.css         # Global styles (paired with Tailwind via CDN in index.html)
  index.html        # Vite entry; includes Tailwind CDN + theme styles
  dist/             # Build output (single-file index.html)
  vite.config.js    # Vite + Svelte + singlefile plugin
  package.json      # Scripts and deps
```

## Scripts
- **dev**: Start Vite dev server
- **build**: Production build (single-file output)
- **preview**: Preview the production build locally

```bash
npm run dev
npm run build
npm run preview
```

## Deployment
Because the build is a single `index.html`, deployment is simple:
- **Static hosting**: Upload `dist/index.html` to any static host (GitHub Pages, Netlify, Vercel, S3, etc.).
- **Self-host**: Serve `dist/` with any static server. No server-side runtime required.

## Configuration
- Map tiles are configured in `src/App.svelte` via Leaflet layers (Carto Light/Dark and Google Satellite).
- Tailwind design tokens are defined inline in `index.html` (Tailwind CDN config block).

## Limitations (Prototype)
- No backend; all CRUD actions are client-side and ephemeral.
- Admin auth is a hard-coded demo password.
- Images use placeholder URLs.

## Troubleshooting
- **Port already in use (5173)**: Either stop the other process or run `npm run dev -- --port 5174`.
- **Stale dependencies**: Remove `node_modules` and `package-lock.json`, then reinstall.
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```
- **Blank map tiles**: Check network connectivity or tile-provider availability; try switching layers.

## Contributing
Issues and PRs are welcome. For larger changes, please open an issue first to discuss scope/design.

## License
ISC

## Acknowledgements
- Leaflet (`leafletjs`) for mapping
- Carto and Google for tile layers
- Tailwind CSS for utility-first styling


