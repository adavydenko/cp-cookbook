# TSP with Time Windows and Consolidation Hubs (Intermediate)

## Question Metadata
- **Problem Category**: Routing & Transportation
- **Question Number**: ROU-099
- **Difficulty Level**: Intermediate
- **Learning Objective**: Plan a tour with time windows and optional visits to consolidation hubs to reduce service times
- **Related Topics**: TSP with Time Windows, Precedence, Soft Constraints, Cumulative (service effects)
- **Estimated Time**: 70 minutes
- **Taga**: [tsp, time-windows, routing, hubs]

---

## 1. Problem Framing

A courier must visit a set of customers within specified time windows. Optional consolidation hubs allow batching paperwork, reducing per‑customer service time if visited beforehand. Hubs can be visited at most once and incur a fixed time. The objective is to find a feasible tour that respects windows and travel times, optionally visiting hubs to reduce service time, and minimizes total completion time or lateness penalties.

### Scenario: Urban loop with two hubs

There are 25 customers with time windows (width 30–90 minutes) and base service time 8 minutes. Visiting a nearby hub reduces service time to 4 minutes for subsequent customers within the next 90 minutes. Two hubs exist, each usable once. Travel times are asymmetric.

### Given Information:

**Data/Parameters Section**
- Customers V with windows [a[i],b[i]] and base service s0
- Hubs H each with visit time htime; effect duration Teff=90 minutes; reduced service s1
- Travel time tt[i,j]

### Constraints:

**Constraint Categories**
1. Tour: single Hamiltonian cycle (start/end depot); each customer visited once
2. Time Windows: arrival t[i] ∈ [a[i], b[i]] (soft lateness allowed)
3. Hub Effects: if a hub h is visited at time T_h, then for customers served in (T_h, T_h+Teff], service time becomes s1; otherwise s0; each hub used ≤1
4. Precedence: hub must be visited before benefiting customers

### Task/Objective:

Minimize total travel + service + lateness penalties; secondary minimize number of hubs visited.

## 2. Problem design

### Domain
TSPTW with time‑dependent service times triggered by optional hub visits.

### Variable space
- Binary x[i,j] tour arcs; arrival time t[i]
- y[h]∈{0,1} visit hub h; T_h arrival at hub h
- z[i,h]∈{0,1} indicates customer i benefits from hub h

### Constraints
- Flow conservation for tour; subtour elimination (MTZ or cuts)
- Time windows with service durations s0 or s1 depending on z
- If z[i,h]=1 then y[h]=1 and t[i] ∈ (T_h, T_h+Teff]; s[i]=s1; else s[i]=s0
- Each customer can benefit from at most one hub: Σ_h z[i,h] ≤ 1

### Objective(s)
Minimize Σ_{i,j} tt[i,j]·x[i,j] + Σ_i s[i] + α·Σ lateness[i] + β·Σ_h y[h].

### Relaxation opptions
Allow limited window violations with penalty; allow repeated hub visits with large penalties for diagnostics; approximate hub effects with binary intervals.

## 3. Extra

### Learning Connections
- TSPTW with time‑dependent service
- Optional node visits with global effects
- Precedence and reification for time‑triggered changes

### Industry Relevance
- Paperwork/clearance hubs in courier and field service
- Vaccination drives with pre‑check hubs
- Retail deliveries with staging areas

### Extensions and Variations
- Multiple vehicles (VRPTW)
- Capacity with pickups/deliveries
- Stochastic travel times

**Advanced Challenges:**
1. Piecewise service reductions by multiple hubs
2. Time‑dependent travel on arterial roads
3. Synchronization with other agents

**Related Problems:**
- Prize‑collecting TSP with time windows
- Orienteering with resource boosts

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 10 customers, 1 hub
- Intermediate: 25 customers, 2 hubs
- Advanced: 50 customers, multiple hubs, VRP extension

**Implementation Hints:**
- Use MTZ or flow‑based subtour cuts; time propagation includes service duration s[i].
- Introduce big‑M constraints to model z[i,h] → time interval membership and service choice.
- Heuristic warm start: solve TSPTW without hubs; then insert hubs to reduce service time on congested segments.
