# School Bus Routing with Time Windows and Equity Zones (Intermediate)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-052
- **Difficulty Level**: Intermediate
- **Learning Objective**: Build bus routes with stop time windows, capacity, ride-time limits, and equity coverage
- **Related Topics**: Circuit/Path, Time Windows, Capacity, Cumulative, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [education, routing, equity, bus]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: A school district must design morning pick-up routes for students with bus capacity limits, stop time windows, and maximum ride-time requirements. Equity zones require minimum service availability and limited walk distances. The objective is to cover all assigned students while minimizing route time and penalizing equity shortfalls.]

### Scenario: Mixed urban–suburban district

[PROBLEM_DETAILED_DESC: The district runs 18 buses serving 240 stops. Elementary and high school bell times differ, creating staggered windows. Some roads have turn restrictions and one-way segments, creating asymmetry. Equity zones require at least one stop within 400 m for every block group. Ride-time must not exceed 45 minutes for elementary, 60 for high school.]

### Given Information:

**[Data/Parameters Section]**
- Graph of stops and schools with travel time tt[i,j], distances dist[i,j]
- Bus fleet K with capacity Q; student counts per stop dem[i]
- Time windows [a[i],b[i]] for stops; school windows [A[s],B[s]] for arrival
- Equity block groups B with coverage matrix cover[i,b]∈{0,1}

### Constraints:

**[Constraint Categories]**
1. **Circuit/Path**: Each bus starts/ends at depot and visits stops
2. **Capacity**: Onboard students never exceed Q
3. **Time Windows**: Arrivals respect [a[i],b[i]] and school arrival windows
4. **Ride Time**: Per-student in-vehicle time capped by level
5. **Equity Coverage**: For each block group b, Σ_{i} cover[i,b]·y[i] ≥ 1

### Task/Objective:

[PROBLEM_OBJECTIVE: Minimize total travel time and lateness, plus penalties for ride-time overruns and equity coverage gaps.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: Time-dependent VRP with capacities, time windows, and additional per-student ride-time constraints; set-cover equity layer.]

### Variable space
[PROBLEM_VARIABLES: x[k,i,j]∈{0,1} bus k traverses i→j; t[k,i] arrival times; load[k,i] onboard counts; y[i]∈{0,1} stop activated; r[student] ride time.]

### Constraints
[PROBLEM_CONSTRAINTS: (i) Flow conservation per bus; (ii) Σ_k visits to stop i equals y[i]; (iii) Time windows for stops and schools; (iv) Load progression along arcs with capacity Q; (v) Ride-time r[student] computed along path and bounded; (vi) Equity coverage per block group; (vii) Optional route duration limit per bus.]

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Minimize Σ travel_time + α·lateness + β·Σ ride_overruns + γ·equity_gaps with lexicographic preference for feasibility and equity.]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow skipping low-demand stops with penalties; allow a small number of ride-time exceedances with high penalties; allow transfers at hubs for complex zones.]

## 3. Extra

### Learning Connections

This problem integrates:
- **VRPTW** structure
- **Capacity/Load** propagation
- **Set-cover** equity requirements

### Industry Relevance

[Problem domain] problems are important because:
- **Safety**: Reasonable ride times
- **Equity**: Access across neighborhoods
- **Efficiency**: Reduced fleet time

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- PM return routing
- Special education constraints
- Weather closure scenarios

**Advanced Challenges:**
1. Walk-to-stop distances per grade
2. Transfer hubs with timed connections
3. Multi-objective cost–equity tradeoffs

**Related Problems:**
- Dial-a-ride
- Maximum coverage

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 6 buses, 60 stops
- **Intermediate**: 18 buses, 240 stops
- **Advanced**: 40 buses, 600 stops

**Implementation Hints:**
- Build routes with insertion heuristics honoring windows; then refine with CP for equity and ride-time constraints.
- Track load evolution to enforce capacity and compute per-student ride-time accurately.
- Add hub nodes for transfer options if needed; reify a small number of ride-time violations to avoid infeasibility.
- Use lexicographic objectives: feasibility, then equity, then travel time.
