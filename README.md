# Internet Archaeologist

A 3D map of the forgotten, strange and creative corners of the web. Each website is a node floating in space, and related sites are joined by thin lines. Orbit, search and follow the connections to find something unexpected.

**[Live demo](https://shriniketan369.github.io/internet-archaeologist/)**

![Internet Archaeologist screenshot](screenshot.png)

## Features

- **3D explorer:** orbit, pan and zoom a spatial network of 32 curated websites, with a distinct marker shape for each category.
- **Search:** type to filter and highlight matching nodes. A scanning ring pulses outward on each search.
- **Category filters:** Forgotten Web, Experimental, Creative, Strange & Unusual, Open Source, Digital Art, Internet History.
- **Random discovery:** jumps the camera to an unexpected site.
- **Briefing panel:** click a node to see its description, year established, why it is interesting, and related sites.
- **Connections:** selecting a node lights up its neighbours, with small pulses travelling along the links.
- **Focus mode:** isolate a node and its immediate connections.
- **Collection:** save sites to a personal list, stored in your browser's localStorage.
- **Optional sound:** subtle interface sounds, off by default.
- **Fallback:** if WebGL is unavailable, the app shows a simple list view instead of the 3D scene.

## Controls

| Action | Input |
| --- | --- |
| Orbit | Drag |
| Pan | Shift + drag, or right-drag |
| Zoom | Scroll, pinch, or the + / − buttons |
| Focus on a site | Click a node |
| Close panel | Esc |

## Tech

Plain JavaScript, [Three.js](https://threejs.org/) (r128) and CSS, in a single `index.html` file. There is no build step. Just open the file in a browser.

## The data

The app does not crawl the web. It uses a curated seed list of 32 sites defined in the `D` array in `index.html`. Each entry has a name, URL, category, year (0 if unknown), description, an interesting fact, related site IDs and tags. Node positions are generated from a seeded layout that clusters sites by category.

## Plugging in real discovery

All search goes through one object, `Discovery`, with two methods: `search(query, category)` and `random(excludeId)`. To connect a real search API or an AI discovery service, replace those methods. The rest of the interface only reads the IDs they return.

## Run locally

```bash
git clone https://github.com/Shriniketan369/internet-archaeologist.git
cd internet-archaeologist
# open index.html in your browser
```

It loads Three.js and fonts from CDNs, so an internet connection is needed.

## Design

Black and graphite, with muted gold and orange reserved for active nodes, selections and searches. There is no blue anywhere. The aim is a restrained, instrument-like interface that keeps the 3D scene as the focus.

## Roadmap

- Live search API or AI-powered discovery
- Larger dataset and user-submitted sites
- React Three Fiber port

## License

MIT
