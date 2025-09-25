# Urban Drone Routing for Medical Sample Pickup with Pads and No‑Fly Zones (Intermediate)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-072
- **Difficulty Level**: Intermediate
- **Learning Objective**: Route drones to collect medical samples under battery, pad capacity, and time windows
- **Related Topics**: Circuit/Path, Time Windows, Energy/Range, NoOverlap, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [drone, medical, routing, no-fly]

---

## 1. Problem Framing

Hospitals and clinics in a dense city use drones to collect lab samples and deliver them to a central lab. Each clinic has a sample readiness window; drones have limited range and require pad time for takeoff/landing. No‑fly polygons (schools, stadiums) restrict direct paths; drones must follow precomputed corridors. The goal is to plan drone tours that visit ready clinics within windows and return to base while respecting energy budgets and pad capacities.

### Scenario: Afternoon collection wave

There are 24 clinics and 6 drones. Each clinic has a 10–20 minute service time and a sample window of readiness (e.g., 14:30–16:00). Drones operate at 60 km/h with battery range 30 km per full charge; swap pads at two hubs allow quick battery swaps (5 minutes) but pads handle at most 1 drone at a time. Corridors form a feasible directed graph between nodes.

### Given Information:

**Data/Parameters Section**
- Nodes V={base, hubs, clinics}; corridors E with travel time tt[i,j] and energy e[i,j]
- Clinics C with service time s[c] and time windows [a[c], b[c]]
- Drones K with range B (energy units) per leg and overall sortie limit
- Pads P (at base/hubs) with capacity cap[p] and pad time pad_t

### Constraints:

**Constraint Categories**
1. Circuit/Path: each drone starts/ends at base; corridors only along E; clinics visited at most once
2. Time Windows: arrive at clinic c within [a[c], b[c]]; include service time
3. Energy/Range: cumulative energy along leg ≤ B between swaps; swap resets battery and consumes pad_t
4. Pad NoOverlap: at any time, pad usage across drones at location p ≤ cap[p]

### Task/Objective:

Minimize total lateness and tour time; secondary minimize number of pad swaps and balance tours among drones.

## 2. Problem design

### Domain
VRPTW on a directed corridor graph with energy budgeting and shared pad resources.

### Variable space
- x[k,i,j]∈{0,1}: drone k traverses corridor i→j; t[k,i] arrival
- soc[k,i] remaining energy; swap[k,p,visit] binary for pad swaps
- y[c]∈{0,1} clinic served; lateness L[c]≥0

### Constraints
- Flow conservation per drone; Σ_k y[c] ≤ 1; if y[c]=1 then exactly one arrival and service scheduled
- Time windows: t[k,c] ≤ b[c] + L[c], and t[k,c] ≥ a[c]
- Energy: soc update along corridors; when swap at p, soc reset to B and time increases by pad_t
- Pad capacity: NoOverlap on pad intervals at each p; at most cap[p] simultaneous swaps/landings

### Objective(s)
Lexicographic: (1) minimize Σ_c L[c]; (2) minimize Σ_k tour_time[k]; (3) minimize Σ swaps.

### Relaxation opptions
Allow skipping up to ε clinics with penalty; allow limited corridor violations (detours) with high penalty; allow battery buffer shortfall with heavy penalty.

## 3. Extra

### Learning Connections
- VRPTW with energy/resource constraints
- NoOverlap shared resource (pads)
- Corridor‑based routing for no‑fly compliance

### Industry Relevance
- Faster, low‑contact sample logistics
- Airspace safety via corridor compliance
- Scalable multi‑hub operations

### Extensions and Variations
- Stochastic winds affecting energy
- Priority samples with tighter windows
- Multi‑payload drones with weight‑dependent energy

**Advanced Challenges:**
1. Dynamic pad scheduling with queueing
2. Urban canyon GPS uncertainty buffers
3. Robust planning against corridor closures

**Related Problems:**
- Green VRP with recharging
- Pickup‑and‑delivery with time windows

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 10 clinics, 2 drones, single hub pad
- Intermediate: 24 clinics, 6 drones, two hubs
- Advanced: 50 clinics, 10 drones, dynamic corridors

**Implementation Hints:**
- Precompute shortest corridor paths and energy between all pairs; restrict arcs to feasible energy.
- Model pad usage as interval variables per swap/turn; enforce NoOverlap at each pad with pad_t durations.
- Start from a greedy insertion by earliest window, then add pad swaps; refine with CP for pad conflicts.
