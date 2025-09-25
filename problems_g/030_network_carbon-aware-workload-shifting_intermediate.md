# Carbon-Aware Workload Shifting Across Regions (Intermediate)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-030
- **Difficulty Level**: Intermediate
- **Learning Objective**: Route workloads to regions based on carbon intensity and latency
- **Related Topics**: Multi-commodity Flow, Cumulative, Table/Element, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [cloud, carbon, workload, routing]

---

## 1. Problem Framing

A web service routes user requests among three regions. Each region’s grid carbon intensity varies hourly. Requests have latency SLOs and data residency constraints.

### Scenario: Carbon-aware anycast routing with constraints

### Given Information:

**[Data/Parameters Section]**
- Regions R={US,EU,AP}; hourly carbon intensity CO2[r,h]
- Demand dem[h] by user geos G with latency limits to regions
- Capacity cap[r,h]
- Residency: certain data must remain in-region

### Constraints:

**[Constraint Categories]**
1. **Flow Conservation**: Assign all requests across regions
2. **Capacity**: f[r,h] ≤ cap[r,h]
3. **Latency/Residency**: Table of allowed (g→r) mappings

### Task/Objective:

Minimize carbon emissions subject to latency and residency; tie-break by cost.

## 2. Problem design

### Domain
Time-indexed routing of requests.

### Variable space
- f[g,r,h] ≥ 0: requests from geo g to region r at hour h

### Constraints
- Σ_r f[g,r,h] = dem[g,h]
- f[g,r,h] = 0 if (g,r) not allowed
- Capacity per region-hour

### Objective(s)
Minimize Σ_{g,r,h} CO2[r,h]·f[g,r,h] + α·cost[r]·f[g,r,h].

### Relaxation opptions
Allow minimal latency breaches with penalty; allow carbon upper bounds with soft slack.

## 3. Extra

### Learning Connections
- **Flow** with time-varying costs
- **Table/Element** latency feasibility
- **Cumulative** per-hour capacity

### Industry Relevance
- **Sustainability**: Lower emissions
- **Performance**: Latency SLOs
- **Compliance**: Residency rules

### Extensions and Variations
- Renewable matching targets
- Energy price coupling
- Burstiness buffers

**Advanced Challenges:**
1. Uncertain carbon forecasts
2. Pre-warming capacity
3. Data gravity constraints

**Related Problems:**
- CDN routing
- Anycast control

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc flows
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Chance constraints via buffers

**Difficulty Scaling:**
- **Beginner**: 2 regions, 12 hours
- **Intermediate**: 3 regions, 24 hours
- **Advanced**: 5 regions, 48 hours
