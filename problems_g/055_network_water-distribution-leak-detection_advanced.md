# Water Distribution Scheduling with Leak Detection and Pressure Zones (Advanced)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-055
- **Difficulty Level**: Advanced
- **Learning Objective**: Operate pumps/valves to meet demand while maintaining pressures and scheduling leak detection crews
- **Related Topics**: Multi-period Flow, Cumulative, Precedence, Soft Constraints
- **Estimated Time**: 95 minutes
- **Taga**: [water, utilities, leak-detection, pressure]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: A city water utility operates a distribution network with pumps, tanks, and pressure-reducing valves (PRVs). It must meet hourly demand while maintaining pressure ranges per zone and scheduling leak detection crews that require segment shut-ins. Energy tariffs vary by hour. The goal is to schedule pump/valve states and crew activities to minimize energy and service disruption while satisfying hydraulic constraints.]

### Scenario: Summer peak with nighttime leak surveys

[PROBLEM_DETAILED_DESC: Over 48 hours, hourly demands and tank level bounds are given. Two pump stations have variable-speed pumps; three zones need PRVs to maintain target ranges. Leak detection crews must isolate segments at night (0–5 h) to avoid customer impact, requiring valve closures that reduce connectivity. Energy prices peak in afternoon; night rates are low.]

### Given Information:

**[Data/Parameters Section]**
- Network graph N=(V,E) with segments e, nodes v, tanks T with level bounds
- Hourly demand d[v,h]; pump curves and efficiency; energy price price[h]
- PRV set with pressure targets; valve states open/closed
- Crew jobs J on segments with duration and allowable windows

### Constraints:

**[Constraint Categories]**
1. **Flow/Connectivity**: When valves closed for a job, remaining graph must supply all demands; tank mass balance holds
2. **Pressure Zones**: Node pressures within target ranges when applicable (abstract as constraints or penalties)
3. **Cumulative**: Concurrent crews ≤ crew_cap; pump power ≤ station limits
4. **Precedence**: Some jobs require prior inspection before isolation

### Task/Objective:

[PROBLEM_OBJECTIVE: Minimize energy cost and service disruption penalties while meeting all demands and pressure constraints; schedule crews within allowed windows.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: Time-indexed network operation with binary valve states and continuous flows/levels; discrete crew scheduling overlay.]

### Variable space
[PROBLEM_VARIABLES: f[e,h] flow on segment e at hour h; p[v,h] pressure proxy; u[valve,h]∈{0,1} state; level[t,h] tank level; y[j,h] crew job activity; power[station,h].]

### Constraints
[PROBLEM_CONSTRAINTS: (i) Nodal mass balance with demands; (ii) Tank levels: level[t,h+1]=level[t,h]+Σ inflow−outflow; (iii) If u[valve,h]=0 (closed) then f on incident edges =0; ensure connectivity to all demand nodes; (iv) Pressure proxies within bounds; (v) Crew cumulative Σ y[j,h] ≤ crew_cap; jobs within allowed windows; (vi) Pump power within station rating; precedence between jobs.]

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Minimize Σ_h price[h]·power[h] + α·pressure_violations + β·unserved_demand + γ·crew_night_overflow.]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow small pressure violations and unserved demand with heavy penalties; allow shifting crew jobs across nights; allow temporary valve throttling states.]

## 3. Extra

### Learning Connections

This problem integrates:
- **Network flow** with operations over time
- **Cumulative** crew and power constraints
- **Precedence** in maintenance scheduling

### Industry Relevance

[Problem domain] problems are important because:
- **Resilience**: Maintain service under maintenance
- **Efficiency**: Reduce peak energy usage
- **Quality**: Meet pressure targets

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- Detailed hydraulics (headloss) coupling
- Pump on/off cycling penalties
- Leak repair and pressure management co-optimization

**Advanced Challenges:**
1. Stochastic demands and price forecasts
2. PRV setpoint optimization
3. Multi-crew routing between job sites

**Related Problems:**
- Power grid unit commitment analogs
- Water network DMA operations

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 12 hours, 1 pump station, 2 crew jobs
- **Intermediate**: 48 hours, 2 stations, 6 jobs
- **Advanced**: 96 hours, 3 stations, 12 jobs

**Implementation Hints:**
- Start with feasibility: meet mass balance and tank levels ignoring crews; then layer crew jobs and valve states.
- Use binary valve states to enforce connectivity during jobs; penalize any unserved demand strongly.
- Approximate pressures with zone proxies if full hydraulics are out of scope; add penalties for violations.
- Shift pumping to off-peak hours where possible while preserving tank levels for peak service.
