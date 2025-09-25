# Power Grid Restoration Switching with Radiality and Crew Limits (Advanced)

## Question Metadata
- **Problem Category**: Graph/Scheduling
- **Question Number**: GRP-073
- **Difficulty Level**: Advanced
- **Learning Objective**: Plan switching operations to restore service ensuring radiality, load limits, and crew sequencing
- **Related Topics**: Graph Connectivity, Spanning/Radial Constraints, Cumulative, Precedence, Soft Constraints
- **Estimated Time**: 95 minutes
- **Taga**: [power, restoration, switching, radiality]

---

## 1. Problem Framing

After a storm, a distribution grid must be reconfigured via switching to restore power to the maximum number of customers while keeping the network radial and respecting feeder capacities. Some lines are damaged and must remain open; alternative ties (normally‑open points) can be closed to back‑feed loads. Crews execute switching steps in sequence with travel and clearance times; only a limited number of crews are available simultaneously. The goal is to select switch states and a feasible sequence that restores service safely and quickly.

### Scenario: Feeder back‑feed with tie switches

A 13‑kV network with 4 feeders, 120 line segments, and 22 tie switches. Damage disables 12 segments; 4 ties are candidates to restore downstream sections. Feeder transformer ratings and voltage drop approximations set load limits. Two switching crews operate with 10‑minute travel between adjacent devices and 5‑minute operate time per device.

### Given Information:

**Data/Parameters Section**
- Graph G=(N,E) with feeders as sources; damaged edges E_out ⊂ E forced open
- Candidate ties T ⊂ E that can be closed; sectionalizing switches S ⊂ E togglable
- Load at nodes L[n]; feeder capacity Cap[f]
- Crew count K, travel time tt between switches, operate time op

### Constraints:

**Constraint Categories**
1. Radiality: resulting energized network per feeder is a forest; no cycles; each load assigned to one feeder
2. Connectivity: a load node n is restored only if connected to a source through closed, healthy edges
3. Capacity: Σ loads on feeder f ≤ Cap[f]; approximate voltage/thermal with feeder caps or line limits
4. Sequencing/Crew: switch operations are sequenced with travel and op times; at most K concurrent operations
5. Safety: no close into fault—edges in E_out remain open; switching follows precedence if required for isolation

### Task/Objective:

Maximize restored load (or customers) minus penalties for switching count and time; secondary minimize number of ties closed and crew travel time.

## 2. Problem design

### Domain
Binary edge states (open/closed) for switches; assignment of loads to feeders; time‑indexed crew operation schedule.

### Variable space
- state[e]∈{0,1} for e∈S∪T (1=closed); restore[n]∈{0,1}
- feeder[n]∈F for restored loads; cut[u,v] for cycle prevention
- crew ops: I[o] intervals for operations with start/end; assign crew c

### Constraints
- Radiality via spanning‑forest constraints: for each feeder subgraph, |E_closed| = |N_energized| − (#components)
- Flow/Connectivity: if restore[n]=1 then a path of closed healthy edges exists to some feeder; model with single‑commodity flow or cut constraints
- Capacity: Σ_{n:feeder[n]=f} L[n] ≤ Cap[f]
- Crew schedule: NoOverlap per crew; travel/operate times between consecutive ops
- Safety: e∈E_out ⇒ state[e]=0; precedence for open‑then‑close sequences around faults

### Objective(s)
Maximize Σ_n w[n]·restore[n] − α·Σ_e state[e] − β·(makespan of operations) − γ·crew_travel.

### Relaxation opptions
Allow small feeder over‑capacity with heavy penalties; allow partial restoration weights; allow at most M cycle violations with very large penalties for infeasibility probing.

## 3. Extra

### Learning Connections
- Graph connectivity and forest/radial constraints
- Integrated resource‑constrained project scheduling for switching
- Multi‑objective trade‑offs (restoration vs operations)

### Industry Relevance
- Faster restoration improves reliability indices (SAIDI/SAIFI)
- Safe switching avoids reclosing into faults
- Efficient crew routing reduces time to restore

### Extensions and Variations
- Voltage drop via linearized power flow (DistFlow)
- Mobile generation siting and dispatch
- Crew routing on road network with access restrictions

**Advanced Challenges:**
1. Uncertain damage states with robust planning
2. Multi‑feeder balancing with phase constraints
3. Islanding with temporary microgrids

**Related Problems:**
- Minimum spanning forest with capacity
- RCPSP with travel times

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 1 feeder, 40 edges, 1 crew
- Intermediate: 4 feeders, 120 edges, 2 crews
- Advanced: 8 feeders, 300 edges, voltage/thermal limits

**Implementation Hints:**
- Start with a static radial reconfiguration (no crews) to maximize restored load; then add crew sequencing.
- Encode radiality via flow or cycle elimination (e.g., MTZ‑style cuts) on closed edges per feeder.
- Build operation intervals with travel+operate times; use NoOverlap per crew and a cumulative for at most K concurrent operations.
