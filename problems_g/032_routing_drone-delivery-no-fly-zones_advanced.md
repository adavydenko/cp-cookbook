# Drone Delivery with Battery Swaps and No-Fly Zones (Advanced)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-032
- **Difficulty Level**: Advanced
- **Learning Objective**: Plan UAV routes with energy, swaps, and polygonal forbidden regions
- **Related Topics**: Circuit/Path, Time Windows, Element/Table, Reified, Soft Constraints
- **Estimated Time**: 90 minutes
- **Taga**: [drone, UAV, routing, no-fly, energy]

---

## 1. Problem Framing

A retailer serves 50 customers using 8 drones. Drones have limited range and payload, can swap batteries at hubs, and must avoid no-fly polygons and altitude restrictions.

### Scenario: Energy-constrained routing with geometric constraints

### Given Information:

**[Data/Parameters Section]**
- Customers V={1..50} with time windows [a[i],b[i]], service s[i], payload q[i]
- Drones K={1..8} with capacity Q and battery B; energy e[i,j] depends on wind
- Swap hubs H with swap time ts and limited pads cap[h]
- No-fly polygons P; allowed corridors approximated by visibility graph nodes

### Constraints:

**[Constraint Categories]**
1. **Circuit/Path**: Each drone route starts/ends at depot; customers visited exactly once
2. **Energy/Payload**: SOC never < 0; cumulative weight ≤ Q
3. **Geometric Feasibility**: Arcs must belong to visibility graph avoiding polygons; altitude constraints via table
4. **Cumulative**: Hub pads capacity for simultaneous swaps

### Task/Objective:

Minimize total time and missed deliveries; secondary minimize risk-weighted path cost.

## 2. Problem design

### Domain
Graph with additional swap nodes; time-indexed capacity.

### Variable space
- x[k,i,j] ∈ {0,1}; t[i] arrival times; soc[i]
- y[i,h] ∈ {0,1}: battery swap usage at hub h

### Constraints
- Flow conservation and single-visit
- Time windows and service times
- Energy updates with swap recharge
- Corridor-only arcs enabled by table feasibility

### Objective(s)
Minimize α·makespan + β·lateness + γ·risk.

### Relaxation opptions
Allow limited polygon boundary infringements with heavy penalty; allow missed deliveries with penalty.

## 3. Extra

### Learning Connections
- **Circuit/Path** with energy state
- **Element/Table** geometric feasibility
- **Cumulative** hub capacity

### Industry Relevance
- **Speed**: Rapid last mile
- **Safety**: Airspace compliance
- **Scalability**: Multi-hub operations

### Extensions and Variations
- Stochastic wind scenarios
- Multi-payload pickups/returns
- Charging vs swapping trade-offs

**Advanced Challenges:**
1. 3D altitude layers
2. NFZ expansion during events
3. Fleet heterogeneity

**Related Problems:**
- VRPTW with energy
- Orienteering with recharges

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools routing with side constraints
- **Alternative**: MiniZinc with path/circuit
- **Extensions**: Visibility graph preprocessing

**Difficulty Scaling:**
- **Beginner**: 20 customers, 3 drones
- **Intermediate**: 50 customers, 8 drones
- **Advanced**: 100 customers, 16 drones
