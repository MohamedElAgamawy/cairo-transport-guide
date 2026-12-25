# Cairo transport guide

Plan a trip across Cairo by metro and bus, compare the options, and ride along on a 3D map.

**[Try it](https://mohamedelagamawy.github.io/demos/transport/)**

[![Cairo transport guide](https://mohamedelagamawy.github.io/img/transport.webp)](https://mohamedelagamawy.github.io/demos/transport/)

## What it does

- **Finds several trips** and sorts them by time, price, walking or number of changes
- **3D map** with buildings, where you can follow the trip from start to end
- **Click the map** to start or finish anywhere, not only at a station
- **Leave out** the metro or the bus

Built with React, TypeScript, Vite, MapLibre GL.

## Run it on your computer

You need Node.js 24 or newer.

```
npm install
npm run dev
```

`npm test` checks the rules, and `npm run build` makes the files for a web server.

## How it works

`src/routes.ts` searches the network with Dijkstra’s algorithm. `node test.ts` checks 1,906 trips: every one must start and end in the right place, connect without gaps and have the right fare. `src/CityMap.tsx` draws the map with MapLibre.

## Where it comes from

It comes from my graduation project, an Android app built by a team at Ain Shams University. In that app I wrote the first version of the route search, the trip details screens and the filters. This is a new version for the web, and none of the team’s code is in it.

I made this version in 2026 with AI assistance. It uses sample data and isn’t client work.

## Credits

Metro lines and stations come from Wikipedia and Wikidata, checked in December 2026. **Bus lines, times and prices are samples, so don’t plan a real trip with them.** Map: OpenFreeMap, OpenMapTiles and OpenStreetMap contributors.
