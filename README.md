# RelayOps

Disruption-aware dispatch planning.

[Launch public demo](https://pulla-lithin-kumar-ai.sparklingcucumber.chatgpt.site/projects/relayops/) · [Portfolio](https://pulla-lithin-kumar-ai.sparklingcucumber.chatgpt.site/)

## Working pipeline

A 24 by 24 synthetic road graph supports blocked cells, a depot and up to 20 deliveries with demand and priority. A* uses Manhattan distance and four-neighbor moves to find shortest paths around obstacles. A greedy dispatch heuristic selects reachable jobs by priority per travel distance, respects vehicle capacity, returns each trip to the depot and explicitly reports unserved jobs.

The canvas displays actual computed paths. Change closures, depot, capacity or a CSV manifest and replan. The dashboard compares route cost with an unblocked-network baseline; the heuristic can choose a different order, so this is not a proof of optimization quality. Export and database snapshots contain the complete synthetic scenario.

## What to explain in an interview

Explain admissibility of Manhattan distance for a four-neighbor unit-cost grid, why the shortest path between stops does not solve global vehicle routing, and why greedy priority/distance is a heuristic. Explain complexity, capacity feasibility, unreachable nodes and why each route must return home.

This is original application algorithm code, not a municipal deployment or emergency dispatch system. No real travel-time, traffic API or optimality guarantee is included. Test cases cover obstacles, unreachable nodes, capacity and depot return. Empty CSV fields and duplicate/blocked delivery positions are rejected.

## Evaluation plan

Generate reproducible seeded scenarios and compare delivery rate, route length and priority-weighted lateness with nearest-neighbor and OR-Tools baselines. Future work: time windows, multi-depot fleets, real road-network import and measured optimality gaps. Keep live emergency or customer data outside this demo.


## Architecture and persistence

- dist/index.html selects this app; dist/products.js contains a shared studio runtime with lazy model loading.
- dist/product-core.js contains pure geometry/detection/routing algorithms.
- worker/router.mjs serves the API and fixed model resource; server.cjs adapts it to Node HTTP and SQLite.
- drizzle/0000_experiments.sql creates the schema; tests/ covers algorithm edge cases and browser workspace isolation.

Run Node.js 24+ with `npm start` (http://127.0.0.1:4173), then `npm test`. No paid keys or npm install are required; first-use inference needs internet access to the pinned runtime/model sources. Only RoadWatch requests the ONNX model proxy.

SQLite is created in ignored data/ and survives local server restarts. Hosted demos use the portfolio's D1 database and the same API. A random browser key partitions saved records; it is a demo capability, not a signed-in user account. Do not save confidential data. GitHub hosts source code, not a running database. A deployment needs persistent storage, HTTPS and abuse controls before broader production use.

API: GET /api/health; GET/POST /api/projects/relayops/experiments; GET /api/projects/relayops/experiments/:id. Requests require X-Workspace-Key (browser UUID). SQL is parameterized; writes validate body size, JSON and origin. There is a 25-record-per-workspace/project retention cap.

## Honest project scope

Built for Pulla Lithin Kumar with AI-assisted development. Upstream model training and library work are explicitly credited in THIRD_PARTY_NOTICES.md. Learn the pipeline, modify it, gather evaluation evidence and explain the tradeoffs; do not claim pretrained models or upstream research as independently authored work. These repositories do not claim acceptance by any employer or guaranteed recruitment outcomes.


Source license: AGPL-3.0. Personal photographs/identity assets are excluded from reuse. Full upstream notices and licenses are included.
