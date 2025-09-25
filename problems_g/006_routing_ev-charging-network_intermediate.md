# EV Charging Network for Urban Delivery Routes (Intermediate)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-006
- **Difficulty Level**: Intermediate
- **Learning Objective**: Model vehicle routing with energy, time windows, and charger capacities
- **Related Topics**: Circuit/Path, Time Windows, Cumulative, Element, Table, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [routing, EV, charging, last-mile, sustainability]

---

## 1. Problem Framing

A courier operates 12 EV vans to serve 60 customers from a single depot. Vehicles must plan routes with intermediate fast-charging while respecting battery ranges, station capacities, and customer time windows.

### Scenario: Battery-constrained VRP with charging stops

### Given Information:

**[Data/Parameters Section]**
- Customers V = {1..60}, demand q[i], service time s[i], time windows [a[i], b[i]]
- Depot 0; fleet K = {1..12}; vehicle capacity Q; initial SOC soc0
- Distance dist[i,j], travel time tt[i,j]
- Charging stations S = {c1..c6}, charger slots cap[c], power pwr[c], charge curve f_c(soc)
- Battery capacity B, consumption e[i,j] (kWh)

### Constraints:

**[Constraint Categories]**
1. **Circuit/Path**: Each vehicle forms a route from depot back to depot
2. **Energy**: SOC never below 0 or above B; SOC update via element/table of e[i,j] and charge curve
3. **Cumulative**: At each station time, concurrent charging ≤ cap[c]

### Task/Objective:

Minimize total travel time and lateness; secondary minimize charging costs.

## 2. Problem design

### Domain
Graphs with augmented charging nodes and time-indexed resource usage.

### Variable space
- x[k,i,j] ∈ {0,1}: traverse arc (i→j) by vehicle k
- t[i] ∈ ℤ: arrival time; soc[i] ∈ ℤ: state of charge at i
- y[i,c] ∈ {0,1}: node i uses station c; chg[i] ∈ ℤ: charge duration

### Constraints
- Flow conservation per vehicle; each customer visited exactly once
- Time windows: a[i] ≤ t[i] ≤ b[i]
- Energy updates: soc[j] = soc[i] − e[i,j] + g(c, chg[i]) when charging
- Station capacity: cumulative on chargers

### Objective(s)
Minimize α·Σ travel_time + β·Σ lateness + γ·Σ charging_cost.

### Relaxation opptions
Allow limited time-window violations with penalties; allow SOC floor −ε with large penalty.

## 3. Extra

### Learning Connections
- **Circuit/Path**: Core VRP structure
- **Cumulative**: Shared charger capacity
- **Element/Table**: Energy consumption and charge curves

### Industry Relevance
- **Sustainability**: Lower emissions
- **Cost**: Optimize charging expenses
- **Service**: Meet time windows

### Extensions and Variations
- Heterogeneous fleet with different batteries
- Time-of-use electricity pricing
- Multiple depots

**Advanced Challenges:**
1. Queueing delays at stations
2. Battery degradation costs
3. Stochastic traffic

**Related Problems:**
- VRPTW
- Green VRP

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools VRP + CP-SAT for charging
- **Alternative**: MiniZinc with time-indexing
- **Extensions**: Piecewise charge function via element

**Difficulty Scaling:**
- **Beginner**: 20 customers, 4 vans
- **Intermediate**: 60 customers, 12 vans
- **Advanced**: 120 customers, 24 vans
