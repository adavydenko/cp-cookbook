# Bike‑Share Multi‑Period Rebalancing with Station Capacities (Intermediate)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-080
- **Difficulty Level**: Intermediate
- **Learning Objective**: Plan truck routes and flows to rebalance bikes over multiple periods with station capacity limits
- **Related Topics**: Multi‑period Flow, Cumulative, Circuit/Path, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [bikeshare, rebalancing, routing, flow]

---

## 1. Problem Framing

A bike‑share operator must reposition bikes across stations to meet forecasted demand over the next few hours. Stations have capacity limits and current inventories. A small fleet of trucks moves bikes; each truck has limited capacity and must follow a route with service times. The aim is to choose rebalancing amounts and truck tours over time to minimize shortage/excess penalties while respecting station capacity, truck capacity, and time budgets.

### Scenario: Evening commute

Fifty stations across a downtown area; three 20‑bike trucks operate for 3 hours. Forecasts indicate outbound demand from the core to neighborhoods. Service time per station is 2–4 minutes; travel times given by a network. Shortage penalty is higher than excess.

### Given Information:

**Data/Parameters Section**
- Stations S with capacity cap[s] and initial inventory inv0[s]
- Periods H (e.g., 12×15‑min); forecast net demand dem[s,h]
- Trucks K with capacity Q and max route time T
- Travel times tt[i,j]; service times svc[s]

### Constraints:

**Constraint Categories**
1. Inventory Dynamics: inv[s,h+1] = inv[s,h] − dem[s,h] + Σ_k pickup[k,s,h] − Σ_k drop[k,s,h]
2. Capacity: 0 ≤ inv[s,h] ≤ cap[s]
3. Truck Capacity/Route: per tour and period, Σ load on truck k ≤ Q; enforce path continuity with start/end at depot
4. Time Budget: Σ travel + Σ service per truck ≤ T

### Task/Objective:

Minimize Σ shortage_penalty·short[s,h] + excess_penalty·excess[s,h] + truck travel cost, where short/excess derive from inventory bounds.

## 2. Problem design

### Domain
Multi‑period flow on stations with truck pickup/drop decisions and routing constraints.

### Variable space
- inv[s,h] inventory; short[s,h], excess[s,h] slacks
- pickup[k,s,h], drop[k,s,h] integers; load[k,h]
- x[k,i,j,h]∈{0,1} truck k traverses arc i→j in period h

### Constraints
- Inventory and capacity dynamics as above; short/excess capture bound violations
- Truck flow conservation per period; load updates with pickup/drop; capacity bounds
- Time budget approximated by limiting arcs per period and total route time

### Objective(s)
Minimize Σ_h Σ_s (α·short[s,h] + β·excess[s,h]) + γ·Σ_{k,h,i,j} travel_cost[i,j]·x[k,i,j,h].

### Relaxation opptions
Allow unserved demand via shortages with penalty; allow exceeding route time by small slack; allow fractional pickup/drop for modeling convenience (then round).

## 3. Extra

### Learning Connections
- Coupled inventory flow and vehicle routing
- Capacity constraints over time
- Penalty modeling for service levels

### Industry Relevance
- Better service availability and customer satisfaction
- Efficient truck usage under tight windows
- Scalable to real networks and forecasts

### Extensions and Variations
- Stochastic demand; robust planning
- Heterogeneous trucks and e‑cargo bikes
- Station grouping and micro‑hubs

**Advanced Challenges:**
1. Integrate detailed truck routes (VRP) with time windows
2. Battery levels for e‑bikes and charger capacity
3. Dynamic pricing to reduce shortages alongside rebalancing

**Related Problems:**
- Inventory routing
- Multi‑period assignment with capacity

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 20 stations, 1 truck, 4 periods
- Intermediate: 50 stations, 3 trucks, 12 periods
- Advanced: 120 stations, 6 trucks, 24 periods

**Implementation Hints:**
- Start with a station‑only flow model ignoring truck routing to compute ideal pickups/drops; then fit truck tours to approximate flows.
- Use piecewise penalties with higher weight for shortages than excess to prioritize availability.
- Consider time aggregation (e.g., 30‑min buckets) for tractability, then refine.
