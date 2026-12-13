# Smart City Road Network Simulator

An interactive shortest-route simulator built around a sample city map. It models intersections as graph vertices and roads as weighted, two-way edges. You can calculate a route with Dijkstra's algorithm, A* search, or compare both algorithms.

## Contents

- [Project overview](#project-overview)
- [Architecture](#architecture)
- [How route calculation works](#how-route-calculation-works)
- [Algorithms](#algorithms)
- [Run the application](#run-the-application)
- [Example API request](#example-api-request)
- [Project structure](#project-structure)
- [Verify the algorithms](#verify-the-algorithms)
- [Changing the city network](#changing-the-city-network)

## Project overview

The sample network contains 20 locations and 43 roads. Each location has a name and map coordinates. Each road connects two locations and has a distance in kilometers. The graph is undirected, so a road can be travelled in either direction.

The browser presents the map and controls. A Node.js server delivers the web files and passes route requests to a C++17 program. If the server or C++ engine is unavailable, the browser has a JavaScript route solver using the same sample network.

## Architecture

This diagram shows the main components and how they communicate:

```mermaid
flowchart LR
    User[User]
    Browser[Browser UI\nfrontend/index.html + app.js + style.css]
    API[Node.js HTTP server\nbackend/server.js]
    Engine[C++17 route engine\ncpp/main.cpp + graph.cpp]
    Graph[(City graph\n20 locations · 43 roads)]
    Fallback[JavaScript route solver\nin frontend/app.js]

    User -->|Select locations and algorithm| Browser
    Browser -->|GET /api/route| API
    API -->|source, destination, algorithm| Engine
    Engine --> Graph
    Engine -->|JSON route result| API
    API -->|JSON response| Browser
    Browser -->|Draw route and show metrics| User
    Browser -. if API is unavailable .-> Fallback
    Fallback -->|Route result| Browser
```

The C++ graph is declared in `cpp/graph.h`, implemented in `cpp/graph.cpp`, and populated with the sample network in `cpp/main.cpp`. The matching network in `frontend/app.js` lets the browser calculate routes without the API.

## How route calculation works

```mermaid
flowchart TD
    A[Choose start and destination] --> B[Choose Dijkstra, A*, or Compare]
    B --> C{Is the Node server available?}
    C -->|Yes| D[Browser requests /api/route]
    D --> E{Which algorithm?}
    E -->|Dijkstra or A*| F[Node runs C++ engine once]
    E -->|Compare| G[Node runs both algorithms]
    F --> H[Engine builds city graph and finds shortest path]
    G --> H
    H --> I[Engine returns route as JSON]
    I --> J[Browser displays distance, path, and search metrics]
    C -->|No| K[Browser runs its JavaScript solver]
    K --> J
```

For the compare option, the server runs Dijkstra and A* independently and returns both results. The browser displays their distances, paths, execution times, and explored-node counts.

## Algorithms

### Dijkstra's algorithm

Dijkstra expands the currently known closest location first, using a min-priority queue. It finds an optimal route when road distances are non-negative, as they are in this sample network.

### A* search

A* prioritizes locations by `f(n) = g(n) + h(n)`, where `g(n)` is the distance travelled so far and `h(n)` estimates the remaining distance. The C++ and browser implementations scale the Euclidean map-distance heuristic using the roads in the graph. This keeps the estimate admissible and consistent, so A* preserves shortest-route results while often exploring fewer locations.

Both algorithms report the total road distance and the ordered list of locations on the route. The reported execution time measures the search in the engine, not the time required to render the page or communicate over HTTP.

## Run the application

### Requirements

- Node.js
- A C++17 compiler available as `g++`
- No npm packages or `npm install` are required

Open a terminal in the project folder and start the server:

```bash
npm start
```

On Windows PowerShell, if the execution policy prevents `npm` from running, use:

```powershell
npm.cmd start
```

Open <http://localhost:3000> in your browser. The server automatically builds the C++ engine when its executable is missing. To build it before starting the server, run:

```bash
npm run build
npm start
```

Stop the server with `Ctrl+C` in its terminal. To use a different port, set the `PORT` environment variable before starting the server.

### Browser-only mode

You can open `frontend/index.html` directly in a browser. The JavaScript fallback can calculate routes without Node.js or the C++ executable. When the page is opened directly, browser security rules may prevent API access; the fallback handles this and computes the route in the browser.

## Example API request

With the server running, this request asks for both algorithms to find a route from City Center to Airport:

```text
http://localhost:3000/api/route?source=City%20Center&destination=Airport&algorithm=compare
```

For a single algorithm, use `algorithm=dijkstra` or `algorithm=astar`. The C++ executable can also be run directly after building:

```bash
cpp/simulator.exe "City Center" "Airport" dijkstra
cpp/simulator.exe "City Center" "Airport" astar
```

Example route result (the execution time can vary):

```json
{
  "source": "City Center",
  "destination": "Airport",
  "algorithm": "dijkstra",
  "distance": 11.5,
  "nodesExplored": 20,
  "steps": ["City Center", "East Junction", "Airport"],
  "durationMs": 0.016
}
```

The API's compare response wraps two such results in a JSON object with `dijkstra` and `astar` fields.

## Project structure

```text
.
├── backend/
│   └── server.js             # HTTP server, static files, and route API
├── cpp/
│   ├── graph.h               # Graph types and public interface
│   ├── graph.cpp             # Graph storage, Dijkstra, and A*
│   └── main.cpp              # Sample city data and command-line interface
├── frontend/
│   ├── index.html            # User interface
│   ├── app.js                # Map, controls, API client, and fallback solvers
│   └── style.css             # Layout and visual styles
├── tests/
│   └── test_all_pairs.js     # Dijkstra/A* consistency check
├── index.html                # Redirects to the frontend page
├── package.json              # Build, start, and test commands
└── README.md
```

## Verify the algorithms

Build the C++ program and run the route consistency check:

```bash
npm run build
npm test
```

The test compares Dijkstra and A* distances for every pair of distinct locations: 190 pairs in total. It exits successfully when all distances match within the configured tolerance.

## Changing the city network

The sample city is currently defined twice:

- Add or edit locations and roads in `buildSampleCity` in `cpp/main.cpp`.
- Make the corresponding edits to `locations` and `roads` in `frontend/app.js` so offline results and the map stay in sync.

Road weights must be non-negative for Dijkstra and A* to provide shortest paths. Location names must match between the C++ and JavaScript definitions.
