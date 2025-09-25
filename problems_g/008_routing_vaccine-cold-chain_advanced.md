# Vaccine Cold Chain Distribution with Time and Temperature (Advanced)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-008
- **Difficulty Level**: Advanced
- **Learning Objective**: Model VRP with perishable goods, time, and temperature constraints
- **Related Topics**: Circuit/Path, Time Windows, Cumulative, Precedence, Reified
- **Estimated Time**: 90 minutes
- **Taga**: [vaccine, cold-chain, routing, healthcare]

---

## 1. Problem Framing

A public health agency must distribute mRNA vaccines to 45 clinics from a regional depot. Shipments require strict −70°C handling, limited door-open events, and delivery within 8 hours of packing.

### Scenario: Perishable routing under strict cold-chain rules

### Given Information:

**[Data/Parameters Section]**
- Clinics V = {1..45}, demands d[i], time windows [a[i], b[i]]
- Vehicles K = {1..10}, capacity Q, insulated compartments ccomp
- Travel times tt[i,j], distances dist[i,j]
- Pack time window: max travel+service ≤ 8h
- Door opens count limit per route L_open

### Constraints:

**[Constraint Categories]**
1. **Circuit/Path**: Depot start/end per vehicle
2. **Temperature**: Each door open increases thermal load; cumulative thermal budget ≤ B_th
3. **Precedence**: Pack→Load→Depart sequencing with noOverlap on dock resources

### Task/Objective:

Minimize number of vehicles and total distance while satisfying cold-chain limits.

## 2. Problem design

### Domain
Time-expanded network with thermal budget tracking.

### Variable space
- x[k,i,j] ∈ {0,1}; t[i] ∈ ℤ
- open_count[k] ∈ ℤ; thermal[k] ∈ ℤ
- dock intervals for packing/loading

### Constraints
- Time windows and service times
- Thermal budget: thermal[k] = base + Σ δ_open·open_events ≤ B_th
- L_open per route constraint; cumulative dock capacity

### Objective(s)
Minimize α·vehicles + β·distance + γ·thermal_margin_violation.

### Relaxation opptions
Allow limited thermal budget overrun with large penalty; allow split deliveries.

## 3. Extra

### Learning Connections
- **Circuit/Path** with perishable constraints
- **Cumulative** on dock and thermal budgets
- **Precedence/NoOverlap** on packing/loading

### Industry Relevance
- **Public Health**: Maintain vaccine efficacy
- **Cost**: Minimize fleet usage
- **Equity**: Serve remote clinics

### Extensions and Variations
- Multi-depot distribution
- Real-time temperature sensors
- Dry ice replenishment stops

**Advanced Challenges:**
1. Stochastic delays and thermal leakage
2. Multi-compartment vehicles
3. Equity constraints on delivery times

**Related Problems:**
- Perishable goods VRP
- Pharmacy distribution

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools with extra state for thermal budget
- **Alternative**: MiniZinc with path and cumulative
- **Extensions**: Reified door-open events

**Difficulty Scaling:**
- **Beginner**: 15 clinics, 4 vehicles
- **Intermediate**: 45 clinics, 10 vehicles
- **Advanced**: 100 clinics, 20 vehicles
