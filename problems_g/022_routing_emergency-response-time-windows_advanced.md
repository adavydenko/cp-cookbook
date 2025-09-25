# Emergency Response Routing with Time Windows and Priorities (Advanced)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-022
- **Difficulty Level**: Advanced
- **Learning Objective**: Route heterogeneous responders with priorities, time windows, and staging
- **Related Topics**: Circuit/Path, Time Windows, Precedence, Cumulative, Reified, Soft Constraints
- **Estimated Time**: 90 minutes
- **Taga**: [emergency, EMS, fire, routing, resilience]

---

## 1. Problem Framing

A city must dispatch 14 vehicles (ambulances, fire engines, rescue units) to 60 incidents within service-level windows. Some incidents require multiple unit types and coordinated arrival (e.g., engine before rescue). Stations have limited crews and shift lengths.

### Scenario: Multi-type emergency VRP with coordination and SLAs

### Given Information:

**[Data/Parameters Section]**
- Incidents I={1..60} with type needs need[i] ⊆ {AMB, ENG, RES}, priorities prio[i], time windows [a[i], b[i]], service time s[i]
- Vehicles K typed by type[k] and home stations S(k)
- Travel times tt[u,v] (asymmetric), distances dist[u,v]
- Crew duty windows per vehicle: [start[k], end[k]]; station changeovers limited
- Staging sites H optional for regrouping

### Constraints:

**[Constraint Categories]**
1. **Circuit/Path**: Each vehicle forms a route from station to incidents and returns
2. **Coverage**: For incident i, all required types in need[i] must be assigned; some require simultaneous arrival (|Δt|≤δ)
3. **Precedence/NoOverlap**: If precedence(i) exists (e.g., ENG before RES), enforce start order and resource exclusivity
4. **Cumulative**: Station crew availability limits number of simultaneous departures/returns

### Task/Objective:

Maximize priority-weighted incidents served and minimize response times and lateness; output routes and arrival times.

## 2. Problem design

### Domain
Time-space routing with multi-type coverage and rendezvous constraints.

### Variable space
- x[k,u,v] ∈ {0,1}: vehicle k traverses arc u→v (u,v ∈ nodes: stations H ∪ incidents I)
- t[k,u] ∈ ℤ: arrival time of k at node u
- y[i,t] ∈ {0,1}: incident i served by type t ∈ need[i]

### Constraints
- Flow conservation per vehicle; each required type assigned exactly once per incident
- Time windows: a[i] ≤ t[k,i] ≤ b[i] when y[i,type[k]]=1
- Simultaneity: |t[k1,i]−t[k2,i]| ≤ δ for required pair types when specified
- Precedence per incident; duty windows per vehicle respected

### Objective(s)
Lexicographic: (1) maximize Σ prio[i]·served[i]; (2) minimize Σ response_time[i]; (3) minimize Σ distance.

### Relaxation opptions
Allow deferral of low-priority incidents with penalty; allow rendezvous slack up to ε with cost.

## 3. Extra

### Learning Connections
- **Circuit/Path** with heterogeneous fleets
- **Time Windows/Precedence** for SLAs and coordination
- **Cumulative** for station crew limits

### Industry Relevance
- **Life Safety**: Faster response saves lives
- **Resilience**: Staging sites for surge events
- **Efficiency**: Balanced deployment

### Extensions and Variations
- Dynamic call arrivals (rolling horizon)
- Traffic uncertainty scenarios
- Multi-agency mutual aid

**Advanced Challenges:**
1. Probabilistic response-time constraints
2. Crew rotation constraints
3. Fuel/EV charging for EMS

**Related Problems:**
- VRPTW with synchronization
- Fire station coverage

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools with routing + CP-SAT side constraints
- **Alternative**: MiniZinc path/circuit + time windows
- **Extensions**: Reified simultaneity and precedence

**Difficulty Scaling:**
- **Beginner**: 20 incidents, 6 vehicles
- **Intermediate**: 40 incidents, 10 vehicles
- **Advanced**: 60 incidents, 14 vehicles
