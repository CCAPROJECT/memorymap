# Memory Map

Memory Map is an interactive world map for opening location based memories based on real visit and data by Bisi Silva. Select a marker to open the collection linked to that place. The South Pole marker is currently informational and has no linked collection.

## Run locally

You need [Node.js](https://nodejs.org/) installed.

```sh
npm install
npm start
```

Open [http://localhost:3001](http://localhost:3001) in a browser. The server listens on all network interfaces, so devices on the same network may also be able to reach it at the host computer's local IP address on port `3001`.

## How it works

- `server.js` serves the static files in `public/` with Express.
- `public/index.html` provides the map page.
- `public/map.js` creates the map with MapLibre GL JS, adds location markers, and opens each marker's linked memory collection.
- `public/style.css` contains the page and marker styles.

The map style and MapLibre GL JS are loaded from public CDN URLs, so an internet connection is needed when viewing the map. Location names, coordinates, colors, and links are defined in the `countryAnchors` array in `public/map.js`.

## Scripts

- `npm start` starts the server on port `3001`.
- `npm run dev` also starts the server on port `3001`.
