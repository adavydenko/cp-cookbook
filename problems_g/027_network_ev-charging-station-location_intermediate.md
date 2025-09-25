# EV Charging Station Location with Equity and Grid Limits (Intermediate)

## Question Metadata
- **Problem Category**: Network/Facility Location
- **Question Number**: NET-027
- **Difficulty Level**: Intermediate
- **Learning Objective**: Site charging stations under coverage, equity, and transformer limits
- **Related Topics**: Set Cover/Facility Location, GCC, Cumulative, Table, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [EV, charging, facility-location, equity, grid]

---

## 1. Problem Framing

A city plans 40 public EV chargers to serve drivers within a 5-minute walk of home or work while respecting transformer capacities and ensuring equitable access across districts.

### Scenario: Coverage-maximizing siting with power constraints

### Given Information:

**[Data/Parameters Section]**
- Candidates L (parking lots, curbsides) with install cost cost[l], max ports Pmax[l]
- Demand points U with weights w[u] and feasible coverage if dist(u,l) ≤ 400 m
- Districts D with minimum coverage targets τ[d]
- Transformer nodes T with capacity cap[t]; mapping g[l]→t
- Budget B

### Constraints:

**[Constraint Categories]**
1. **Coverage**: A user u is covered if any selected location within 400 m has ≥1 port
2. **Budget**: Σ cost[l]·y[l] ≤ B
3. **Cumulative (Grid)**: Σ ports at locations mapping to transformer t ≤ cap[t]
4. **GCC (Equity)**: Coverage per district ≥ τ[d]

### Task/Objective:

Maximize weighted coverage and equity while respecting grid limits; output chosen sites and number of ports.

## 2. Problem design

### Domain
Binary site selection and integer port counts per site.

### Variable space
- y[l] ∈ {0,1}: open site l
- p[l] ∈ ℤ≥0: number of ports at l
- c[u] ∈ {0,1}: user u covered

### Constraints
- 0 ≤ p[l] ≤ Pmax[l]·y[l]
- c[u] ≤ Σ_{l:dist(u,l)≤400} y[l]
- Σ_{l:g[l]=t} p[l] ≤ cap[t] for all t
- Equity: Σ_{u∈d} c[u] ≥ τ[d]·|d|

### Objective(s)
Maximize Σ w[u]·c[u] − α·unmet_equity + β·port_utilization.

### Relaxation opptions
Allow small transformer overload ε with large penalty; allow equity shortfall soft constraints.

## 3. Extra

### Learning Connections
- **Set Cover/Facility Location**
- **Cumulative** transformer capacities
- **GCC** equity targets

### Industry Relevance
- **Sustainability**: Accelerate EV adoption
- **Equity**: Avoid charger deserts
- **Grid**: Avoid overload

### Extensions and Variations
- Time-of-day demand profiles
- Fast vs. Level-2 charger mix
- Curbside time restrictions

**Advanced Challenges:**
1. Transformer upgrade options
2. Carbon-intensity-aware siting
3. V2G participation constraints

**Related Problems:**
- P-median with capacities
- Maximum coverage

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc set cover with cumulative
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Lexicographic equity-first

**Difficulty Scaling:**
- **Beginner**: 60 candidates, 300 users
- **Intermediate**: 150 candidates, 900 users
- **Advanced**: 400 candidates, 2500 users
