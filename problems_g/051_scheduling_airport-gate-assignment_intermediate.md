# Airport Gate Assignment with Turnaround Buffers (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-051
- **Difficulty Level**: Intermediate
- **Learning Objective**: Assign flights to gates with buffers, compatibility, and passenger connection priorities
- **Related Topics**: NoOverlap, Precedence, Cumulative, Table, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [aviation, airport, gates, turnaround]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: Airports must allocate arriving/departing flights to gates while respecting aircraft–gate compatibility and non-overlapping occupancies with safety buffers for docking and pushback. Operational realities—late arrivals, remote stands, and passenger connections—create side constraints and soft preferences. The goal is to assign each flight to a gate and schedule its occupancy interval to minimize towing and connection costs while avoiding conflicts.]

### Scenario: Morning bank with mixed fleet

[PROBLEM_DETAILED_DESC: A hub airport manages a 4-hour morning bank with 72 flights spanning narrowbody and widebody types. Gates are distributed across three piers with equipment constraints (dual jetways, A380-ready). Some flights can use remote stands with towing cost. Several passenger connection pairs are critical and prefer nearby gates within the same pier to reduce minimum connecting time (MCT). Turnaround buffers (arr buffer, dep buffer) must wrap the service interval.]

### Given Information:

**[Data/Parameters Section]**
- Flights F with scheduled on/off blocks, aircraft type type[f], service time turn[f]
- Gates G with compatibility comp[type,g]∈{0,1}, pier(g), adjacency graph for walking
- Buffers buf_arr, buf_dep per type or globally
- Remote stands R with towing cost tow[f] if used
- Connection pairs C⊆F×F with importance w[c] and MCT

### Constraints:

**[Constraint Categories]**
1. **NoOverlap**: Gate occupancies (arrival buffer + turnaround + departure buffer) cannot overlap on the same gate
2. **Compatibility/Table**: comp[type[f],g]=1 to assign f to g; remote stands allowed for all with towing
3. **Precedence**: service interval lies between on-block and off-block times with buffers applied
4. **Cumulative (Optional)**: Pier corridor capacity per 5-min slice to limit simultaneous movements

### Task/Objective:

[PROBLEM_OBJECTIVE: Minimize towing and connection costs while avoiding gate conflicts and incompatibilities; tie-break by balancing pier utilization.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: Discrete time horizon H in minutes; resources are gates with unit capacity and optional pier corridor capacity limits.]

### Variable space
[PROBLEM_VARIABLES: x[f,g]∈{0,1} gate assignment; I[f] interval with start s[f], end e[f] representing occupancy including buffers; y[f]∈{0,1} remote stand use; z[c] distance/walking penalty for connections.]

### Constraints
[PROBLEM_CONSTRAINTS: (i) Σ_g x[f,g]+y[f]=1 ∀f; (ii) NoOverlap({I[f] | x[f,g]=1}) ∀g; (iii) s[f]≥on[f]−buf_arr[type[f]], e[f]≤off[f]+buf_dep[type[f]], e[f]−s[f]≥turn[f]+buf_arr+buf_dep; (iv) x[f,g]≤comp[type[f],g]; (v) For c=(f1,f2), enforce connection feasibility: s[f2]−e[f1]≥MCT−walk_cost(pier(g1),pier(g2)) with slack; (vi) Optional pier cumulatives.]

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Minimize Σ_f tow_cost·y[f] + Σ_c w[c]·slack_conn[c] + β·pier_imbalance + γ·idle_fragmentation.]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow a limited number of connections to violate MCT with graded penalties; allow temporary over-capacity on pier corridors with heavy penalties; allow a small number of remote stands to resolve incompatibilities.]

## 3. Extra

### Learning Connections

This problem integrates:
- **NoOverlap** for resource-exclusive gate occupancies
- **Table** for aircraft–gate compatibility
- **Soft Constraints** for passenger connections

### Industry Relevance

[Problem domain] problems are important because:
- **Punctuality**: Reduces tug moves and conflicts
- **Passenger Experience**: Better connections
- **Efficiency**: Balanced pier operations

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- Robust buffers for delay uncertainty
- Gate re-timing with rolling horizon
- Dual-jetway utilization modeling

**Advanced Challenges:**
1. Interleaving tow moves with pushback slots
2. De-icing pad constraints in winter ops
3. Multi-day stand planning with aircraft routings

**Related Problems:**
- Stand planning
- Runway sequencing

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 24 flights, 12 gates
- **Intermediate**: 72 flights, 30 gates
- **Advanced**: 180 flights, 70 gates

**Implementation Hints:**
- Build occupancy intervals including buffers before assignment; propagate conflicts via NoOverlap.
- Use compatibility tables to prune candidate gates; add pier-balance penalties to spread load.
- Model connection costs via pier distance penalties or adjacency shortest paths; reify limited MCT violations.
- Warm-start by assigning fixed-fleet gates first (widebody to A380-capable) to reduce search.
