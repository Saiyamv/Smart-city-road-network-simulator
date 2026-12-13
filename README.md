# Smart City Road Network Simulator

A small web app that models city locations as a weighted road graph and finds routes with Dijkstra's algorithm or A*.

## Run the app

Requirements: Node.js and a C++17 compiler (`g++`). No npm packages are needed.

From the project folder, run:

```bash
npm start
```

Open <http://localhost:3000>. The server builds the C++ simulator automatically if it has not been built yet. To build it manually first, run `npm run build`.

On Windows PowerShell, if `npm` is blocked by the script execution policy, run `npm.cmd start` instead.

## Check the route algorithms

```bash
npm run build
npm test
```

The test checks that Dijkstra and A* return the same distance for all 190 pairs of distinct locations.

## Project files

- `cpp/graph.h` and `cpp/graph.cpp`: graph and shortest-path algorithms.
- `cpp/main.cpp`: builds the sample city and runs the C++ engine.
- `backend/server.js`: serves the web page and connects its route API to the C++ engine.
- `frontend/`: page, styles, interactive map, and offline route fallback.
- `tests/test_all_pairs.js`: route consistency check.
- `index.html`: redirects to the simulator page when opened directly.

The city graph is defined in `cpp/main.cpp` and mirrored in `frontend/app.js` for the offline fallback. Keep both copies in sync when changing locations or roads.
