# Smart Waste Collection with Time Windows (Intermediate)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-007
- **Difficulty Level**: Intermediate
- **Learning Objective**: Model VRP with time windows and street-side constraints
- **Related Topics**: Circuit/Path, Time Windows, Capacity, NoOverlap
- **Estimated Time**: 60 minutes
- **Taga**: [smart-city, waste, routing, time-windows]

---

## 1. Problem Framing

A city plans daily routes for 8 collection trucks to service 200 bins with time-window restrictions due to noise and traffic.

### Scenario: Urban routing with operational constraints

### Given Information:

**[Data/Parameters Section]**
- Bins V = {1..200}, volumes q[i], time windows [a[i], b[i]]
- Trucks K = {1..8}, capacity Q, depot 0
- Street segments have directionality and turn restrictions
- Service time s[i], travel times tt[i,j]

### Constraints:

**[Constraint Categories]**
1. **Circuit/Path**: Each truck forms a route from depot
2. **Capacity**: Σ collected volume ≤ Q per truck
3. **NoOverlap**: Street segments with single-lane bridges forbid head-on conflicts via temporal ordering

### Task/Objective:

Minimize total distance and late arrivals; secondary balance workload.

## 2. Problem design

### Domain
Directed street graph with time-windowed nodes.

### Variable space
- x[k,i,j] ∈ {0,1}
- t[i] ∈ ℤ arrival times
- load[k,i] ∈ ℤ

### Constraints
- Flow conservation and single visit per bin
- Time windows and service times
- Capacity accumulation along route
- Single-lane segments modeled with disjunctive noOverlap on traversal intervals

### Objective(s)
Minimize α·distance + β·lateness + γ·workload_imbalance.

### Relaxation opptions
Allow skipping up to 2% of bins with penalty; soft time-window breaches with linear penalties.

## 3. Extra

### Learning Connections
- **Circuit/Path** for VRPTW
- **NoOverlap** for single-lane segments
- **Soft Constraints** for service quality

### Industry Relevance
- **Efficiency**: Fewer miles and emissions
- **Service**: On-time pickups
- **Safety**: Respect street constraints

### Extensions and Variations
- Multi-day routing with fill-level predictions
- Electric trucks with charging
- Split deliveries

**Advanced Challenges:**
1. Road closures
2. Stochastic bin fill levels
3. Priority zones

**Related Problems:**
- Snowplow routing
- Street sweeping

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools VRPTW
- **Alternative**: MiniZinc path/circuit constraints
- **Extensions**: Reified disjunctions for noOverlap

**Difficulty Scaling:**
- **Beginner**: 60 bins, 3 trucks
- **Intermediate**: 200 bins, 8 trucks
- **Advanced**: 500 bins, 15 trucks
