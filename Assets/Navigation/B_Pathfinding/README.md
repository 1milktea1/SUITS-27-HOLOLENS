# B. A* Pathfinding & Dynamic Routing
**Language:** C++ (TBD)

## Plans

Build the algorithm on the laptop, not on the headset or in Unity. Unity only receives the finished route.

## Inputs / outputs

- **In:** terrain + hazards + current position (A), destination (pin from F or a POI).
- **Out:** route sent to Unity through A's shared nav state. Used by C, D and E.

## Layout

- `Server~/` laptop-side pathfinding code (ignored by Unity)
