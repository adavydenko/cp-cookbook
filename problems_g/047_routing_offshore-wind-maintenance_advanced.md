# Offshore Wind Farm Maintenance Routing with Weather Windows (Advanced)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-047
- **Difficulty Level**: Advanced
- **Learning Objective**: Plan crew transfer vessel (CTV) routes with time windows, access constraints, and crew hours under weather uncertainty
- **Related Topics**: Circuit/Path, Time Windows, Precedence, Cumulative, Soft Constraints
- **Estimated Time**: 95 minutes
- **Taga**: [offshore-wind, maintenance, routing, weather]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: Offshore wind maintenance involves visiting dispersed turbines with crew transfer vessels (CTVs) subject to sea-state access limits and crew hour regulations. Long sailing times and limited berths complicate routing. The goal is to choose turbine visits, sequence them, and time departures within weather windows and hour limits to maximize availability and minimize cost.]

### Scenario: Spring maintenance week with volatile seas

[PROBLEM_DETAILED_DESC: Two CTVs operate 10‑hour day shifts for a 5‑day window. There are 48 turbines; each requires a 45–90 minute service. Weather forecasts yield per‑turbine hourly access windows and speed reductions on certain routes. Berths at some turbines allow only one CTV at a time; a jack‑up barge at two turbines blocks access for part of the week. Crew cannot exceed 10 hours/day including sailing; a rest buffer is required between days.]

### Given Information:

**[Data/Parameters Section]**
- Turbines V={1..48} with service durations dur[i], priority pr[i], access windows by hour
- Base port 0; vessels K={1,2} with speed, Hmax hours/day, crew size, and fuel cost
- Time‑dependent sailing times tt[i,j,h] and forbidden arcs at high waves
- Berth capacity cap[i]∈{0,1}; crane/jack‑up windows blocking some i

### Constraints:

**[Constraint Categories]**
1. **Circuit/Path**: Each CTV route starts/ends at base
2. **Time Windows**: Arrive within access windows; service within allowed sea state
3. **Cumulative**: Daily crew hours per vessel ≤ Hmax; berths cap[i] enforced (NoOverlap at i)
4. **Precedence**: Some tasks require inspection before replacement on the same turbine

### Task/Objective:

[PROBLEM_OBJECTIVE: Maximize priority‑weighted serviced turbines and minimize lost production and fuel/time costs; output daily routes and arrival times.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: Time‑dependent routing on a directed graph with node service durations and resource limits (crew hours, berths).]

### Variable space
[PROBLEM_VARIABLES: Binary x[k,i,j,h] indicating vessel k sails i→j departing at hour h; continuous t[i] service start times; binary y[i] service decision; day[i] assignment to day d.]

### Constraints
[PROBLEM_CONSTRAINTS: (i) Flow conservation per vessel/day; (ii) If y[i]=1 then exactly one arrival and service; (iii) t[i] must be within allowed access hours; forbid arcs (i,j,h) when tt[i,j,h] undefined; (iv) Σ sailing+service ≤ Hmax per vessel/day; (v) NoOverlap at each i for berths; (vi) Precedence for inspection→repair pairs.]

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Maximize Σ pr[i]·y[i] − α·lost_prod[i] − β·fuel_cost − γ·lateness with lexicographic priority on Σ pr[i]·y[i].]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow small crew hour overruns with penalties; allow shifting service between adjacent days; allow partial diagnostic visits.] 

## 3. Extra

### Learning Connections

This problem integrates:
- **Time‑dependent VRP** with node service
- **NoOverlap/Cumulative** at berths and crew hours
- **Precedence** within turbine tasks

### Industry Relevance

[Problem domain] problems are important because:
- **Availability**: Faster repairs reduce downtime
- **Safety**: Respect access limits
- **Cost**: Reduce charter/fuel spend

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- Add SOV with offshore base
- Multi‑day rolling horizon with weather ensembles
- Shared spares logistics coupling

**Advanced Challenges:**
1. Stochastic access windows (robust routing)
2. Technician skill mix and crew composition
3. Offshore substation constraints

**Related Problems:**
- VRPTW with time‑dependent travel
- Technician routing and scheduling

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 20 turbines, 1 CTV, static weather
- **Intermediate**: 48 turbines, 2 CTVs, hourly access
- **Advanced**: 80 turbines, 3 CTVs, stochastic access

**Implementation Hints:**
- Build a time‑expanded network by hour and prune arcs using access thresholds to establish feasibility quickly.
- Pre‑assign high‑priority turbines to early days; route the remainder using insertion heuristics that respect berth NoOverlap.
- Track daily crew hours as cumulatives on each vessel’s timeline, including sailing, service, and buffers.
- Add robustness by allowing limited slack around access windows and penalizing departures into marginal weather. 