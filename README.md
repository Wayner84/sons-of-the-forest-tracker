# Island Ledger — free Sons of the Forest progress map

A browser-only, independently designed interactive tracker. No account, subscription, analytics, or server-side progress. Covers **1,023 community-mapped locations** from [lmachens/sons-of-the-forest-map](https://github.com/lmachens/sons-of-the-forest-map), not MapGenie's proprietary dataset. Categories include caves, bunkers, weapons, tools, documents, camps, vehicles, supplies and terrain. This is the complete imported upstream location list at the version pinned in this repository, **not a guarantee of every game item or every MapGenie marker**. Caves may list a place rather than each item inside it.

## Use

Click markers or a result, mark Done, add notes, filter/search, or add your own pins. Progress is stored in your browser's `localStorage` for the current device and URL. **Export save** regularly for backup or another device; **Import save** replaces local progress after confirmation. GitHub Pages hosts the public app and map data, **not your personal progress**. Clearing browser data or switching devices will lose progress unless you exported it. No paid feature.

## Source and rights

The location data, map tiles, icons, and screenshots were obtained from the open-source community map [lmachens/sons-of-the-forest-map](https://github.com/lmachens/sons-of-the-forest-map), copyright © 2023 Leon Machens and contributors (including Borys21 for locations), licensed MIT; its license is in `LICENSE-UPSTREAM`. Leaflet 1.9.4 is BSD-2-Clause ([license](https://github.com/Leaflet/Leaflet/blob/v1.9.4/LICENSE)). The original tracker interface and logic in this repository are MIT licensed (see `LICENSE`). Game imagery and trademarks may have separate underlying rights; this is an unofficial fan project, not affiliated with Endnight Games, MapGenie, or the community map authors. **No MapGenie data or map assets have been copied.**

## Run locally

Serve this directory over HTTP, e.g. `python -m http.server 8000` and open `http://localhost:8000/`. It also works under a GitHub Pages project subpath because all asset references are relative. The app has no build step. Map tiles and Leaflet are vendored, though the optional Google Fonts stylesheet needs a connection (system fonts are fallback).

## Maintenance

To add a vetted location, edit `data/locations.json` and adjust the dataset count assertion in `app.js`. Keep IDs unique and stable: browser saves refer to them. The reference snapshot is not guaranteed to match current game patches or the MapGenie catalogue.
