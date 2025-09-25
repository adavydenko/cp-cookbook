# E‑Scooter Rebalancing and Charging under Peak Demand (Intermediate)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-036
- **Difficulty Level**: Intermediate
- **Learning Objective**: Plan vehicle routes to rebalance and charge shared scooters with time windows and energy constraints
- **Related Topics**: Circuit/Path, Time Windows, Cumulative, Element/Table, Reified Soft Constraints
- **Estimated Time**: 65 minutes
- **Taga**: [micro-mobility, routing, energy, sustainability, smart-city]

---

## 1. Problem Framing

Shared e‑scooter systems experience strong spatiotemporal imbalances: central business districts and transit hubs see morning inflows and evening outflows, while residential neighborhoods show the opposite. Operators use small vans to collect scooters from over‑supplied zones, drop them where demand will peak later, and decide which units to quick‑charge at depots or portable chargers. The challenge is to design a set of van routes over a short planning horizon (e.g., 4–6 hours) that restores balance before the next peak while respecting traffic conditions, curb access rules, charger capacities, and scooter battery states. Because charging decisions compete with limited truck space and shift time, the model must jointly optimize pickups, drop‑offs, and charging selections.

### Scenario: Demand shaping before commuter peaks

A fleet of 5 vans will operate between 14:00 and 20:00. Forecasts indicate 12 high‑demand deployment zones near transit and nightlife areas between 18:00 and 21:00, and 30 low‑demand zones likely to have surplus stock by 16:00. Scooters have heterogeneous states of charge (SoC) and minimum SoC thresholds for redeployment. Depots have limited fast chargers and staff; a subset of vans is equipped with two portable chargers that can charge while the van is parked. Curb access windows restrict loading/unloading at some blocks to avoid rush hour conflicts.

### Given Information:

**[Data/Parameters Section]**
- Zones V split into pickup candidates P and drop‑off candidates D; each zone v has current inventory inv[v] and target target[v]
- Scooters partitioned by SoC bands B = {critical, low, medium, high}
- Vans K = {1..5} with capacity Q (scooters) and optional portable chargers pc[k] ∈ {0,1}
- Travel time tt[i,j], distance dist[i,j], service time s[v] for curb operations; time windows [a[v], b[v]]
- Depots H with charger count cap[h] and power profiles; charge curve g(SoC, minutes)
- Redeployment feasibility matrix feas_drop[d] (max allowed inventory at drop zones)

### Constraints:

**[Constraint Categories]**
1. **Circuit/Path**: Each van forms a route from depot back to depot, visiting selected zones and depots
2. **Time Windows**: Arrivals at zone v must lie in [a[v], b[v]]; respect service durations
3. **Cumulative**: Charger use at depots and portable chargers cannot exceed cap[h] or on‑van limits over time
4. **Energy/Feasibility**: Only scooters with SoC ≥ θ can be redeployed; others require charge minutes to reach θ using g(·)
5. **Inventory Balance**: Post‑operation stock at each zone should meet target[v] within tolerance; drop zones may not exceed feas_drop

### Task/Objective:

Maximize forecasted demand capture (placing scooters where they will be used) while minimizing total driving time, curb dwell time, and unmet targets. Penalize late arrivals, overfilling drop zones, and deploying under‑charged scooters.

## 2. Problem design

### Domain
Time‑expanded routing with embedded inventory transfers and charging resource allocation.

### Variable space
- x[k,i,j] ∈ {0,1}: van k traverses arc i→j over nodes (depots H ∪ zones V)
- t[k,i] arrival times; load[k,i] scooters on van upon arrival
- c[k,i] ∈ ℤ≥0: charge minutes executed at node i by van k (0 if no charger)
- y[v] ∈ ℤ: net scooters delivered to zone v (positive = drop, negative = pickup)

### Constraints
- Flow and route integrity per van; depot start/end
- Time windows and service times: a[v] ≤ t[k,v] ≤ b[v]
- Load conservation: load update by pickups/drops; 0 ≤ load ≤ Q
- Charging capacity: Σ_{k,i at depot h,time τ} active_charges ≤ cap[h]; portable charger usage ≤ 2 per equipped van
- Energy feasibility: redeployed units must satisfy SoC ≥ θ after c minutes via element/table g
- Inventory attainment: inv[v] + y[v] within [target[v]−δ, target[v]+δ]

### Objective(s)
Minimize α·Σ_k Σ arcs dist + β·Σ lateness + γ·Σ |inv[v]+y[v]−target[v]| + η·unserved_demand_penalty, with a lexicographic preference for meeting targets in top‑priority zones.

### Relaxation opptions
Allow small exceedances of drop caps or target windows with graded penalties; allow at most ε fraction of redeployed units to be slightly below θ (reified soft constraints) when charger capacity is tight.

## 3. Extra

### Learning Connections
This problem integrates:
- **Circuit/Path**: Multi‑vehicle routing with depot returns
- **Time Windows & Cumulative**: Curb access and charger capacities over time
- **Element/Reified**: SoC charge curve lookups and soft feasibility

### Industry Relevance
- **Sustainability**: More trips by micro‑mobility reduce short car journeys
- **Service Quality**: Right‑place, right‑time availability increases ridership and revenue
- **Operational Efficiency**: Joint routing and charging cuts deadhead miles and overtime

### Extensions and Variations
- Multiple depots with heterogeneous charger types
- Demand uncertainty and robust target bands
- Battery swap vs. plug‑in charging trade‑offs

**Advanced Challenges:**
1. Real‑time reoptimization with live telemetry
2. Equity targets ensuring service in underserved neighborhoods
3. Carbon‑intensity‑aware charging schedules

**Related Problems:**
- VRPTW with pickups and deliveries
- Green VRP with energy states

## 4. Implementation Notes

**Implementation Hints:**
- Start with a two‑stage heuristic: (1) choose zone‑level pickups/drops to hit targets and identify scooters needing charge minutes; (2) build van routes that interleave depot charging and zone visits. Then refine with an integrated model that jointly decides c[k,i] charge minutes and routing.
- Discretize SoC bands and use an element/table charge curve to compute reachable SoC after c minutes. Couple charge minutes to dwell times, and cap portable charger usage per van via a small cumulative resource.
- Seed high‑priority deployments first (e.g., transit hubs) and protect them lexicographically. Use penalties on under‑target zones and overfilled drops to guide search away from infeasible placements.
- Keep loads consistent by updating load[k,i] with signed y[v] decisions; ensure van capacity buffers so pickups do not block later drops.

**Difficulty Scaling:**
- **Beginner**: 2 vans, 12 zones, single depot
- **Intermediate**: 5 vans, 40+ zones, multiple charger sites
- **Advanced**: 8 vans, stochastic demand scenarios, portable chargers


