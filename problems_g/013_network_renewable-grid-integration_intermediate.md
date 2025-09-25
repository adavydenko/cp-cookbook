# Renewable Grid Integration with Storage Dispatch (Intermediate)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-013
- **Difficulty Level**: Intermediate
- **Learning Objective**: Model power flow with storage and time-of-use demand
- **Related Topics**: Multi-commodity Flow, Cumulative, Piecewise Linear, Element
- **Estimated Time**: 60 minutes
- **Taga**: [energy, grid, storage, renewables]

---

## 1. Problem Framing

A city grid integrates rooftop solar, wind, and battery storage to meet hourly demand over 24 hours, considering feeder capacities.

### Scenario: Dispatch and network capacity planning

### Given Information:

**[Data/Parameters Section]**
- Nodes N; edges E with capacity cap[e]
- Generation profiles gen_solar[h], gen_wind[h]
- Demand dem[n,h]
- Storage units S with capacity B[s], charge/discharge limits and efficiency η
- Prices price[h]

### Constraints:

**[Constraint Categories]**
1. **Flow Conservation**: At each node and hour
2. **Capacity**: Edge flows ≤ cap[e]
3. **Storage Dynamics**: SoC updates with efficiency; cumulative power limits

### Task/Objective:

Minimize total cost (imports − exports revenue) while serving demand; output per-edge flows and storage schedules.

## 2. Problem design

### Domain
Time-expanded network with energy storage states.

### Variable space
- f[e,h] ∈ ℝ: power flow
- ch[s,h], dis[s,h] ∈ ℝ; soc[s,h] ∈ ℝ
- imp[h], exp[h] ∈ ℝ

### Constraints
- Nodal balance per hour
- Edge capacity limits
- SoC dynamics: soc[h+1] = soc[h] + η·ch − dis/η

### Objective(s)
Minimize Σ_h price[h]·imp[h] − revenue·exp[h] + peak_demand_penalty.

### Relaxation opptions
Allow small load shedding with penalty; allow curtailment of renewables.

## 3. Extra

### Learning Connections
- **Network Flow**: Dispatch on a grid
- **Piecewise**: Tariffs and battery round-trip losses
- **Cumulative**: Power limits

### Industry Relevance
- **Sustainability**: Higher renewable penetration
- **Cost**: Reduce peak imports
- **Reliability**: Respect feeder limits

### Extensions and Variations
- DC power flow linearization
- Stochastic wind/solar scenarios
- Demand response participation

**Advanced Challenges:**
1. N−1 contingency constraints
2. Battery degradation costs
3. Dynamic pricing

**Related Problems:**
- Microgrid operation
- Unit commitment

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: CP-SAT with time-indexed flows
- **Alternative**: MiniZinc linear flows
- **Extensions**: Piecewise cost via element

**Difficulty Scaling:**
- **Beginner**: 6 nodes, 24 hours
- **Intermediate**: 12 nodes, 24 hours
- **Advanced**: 30 nodes, 48 hours
