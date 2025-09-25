# Coastal Evacuation with Contraflow Lane Reversals (Hard)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-040
- **Difficulty Level**: Hard
- **Learning Objective**: Optimize evacuation flows with time-expanded networks and contraflow decisions
- **Related Topics**: Multi-period Flow, Precedence, Cumulative, Reified, Soft Constraints
- **Estimated Time**: 115 minutes
- **Taga**: [evacuation, disaster, contraflow, traffic]

---

## 1. Problem Framing

Emergency managers must evacuate coastal communities ahead of a category‑4 hurricane. Traffic capacity on outbound arterials is the limiting factor. Authorities can implement contraflow (lane reversals) on key segments to increase outbound capacity, but doing so requires setup time, law enforcement resources, and introduces conflicts at ramps and intersections. Shelter capacities and opening times add further constraints. The core decision is where and when to apply contraflow and how to route evacuees over a 12‑hour horizon to minimize clearance time and shelter overloads.

### Scenario: 12 hours to clear surge zones

Three evacuation zones (A,B,C) with populations 40k/25k/30k must reach inland shelters across a freeway network with bottlenecks at two river crossings. Lane reversals on four freeway segments can double outbound capacity after a 45‑minute setup, during which capacity drops. Some ramps must be closed when contraflow is active to avoid head‑on conflicts. Shelters open at staggered times and have capacity limits; pet‑friendly capacity is especially scarce.

### Given Information:

**[Data/Parameters Section]**
- Directed graph G=(V,E) with baseline capacity cap[e], travel time tt[e]
- Candidate contraflow edges C ⊆ E with reversal gain gain[e] and setup time setup[e]
- Time horizon H in 5‑minute steps; demand profile dem[z,h] for zones z∈{A,B,C}
- Shelter nodes S with capacity cap_s[s] and opening times open[s]
- Ramp compatibility matrix compat[e] that must be closed if adjacent contraflow is active

### Constraints:

**[Constraint Categories]**
1. **Time-Expanded Flow**: f[e,h] respects capacity per time step; flow conservation at nodes
2. **Contraflow Decisions**: binary y[e] indicate reversal; if active, capacity profile over time reflects setup, then gain[e]
3. **Precedence/Closure**: y[e]=1 ⇒ closure of incompatible ramps; setup intervals modeled with noOverlap to avoid resource conflicts for police units
4. **Shelter Capacity/Cumulative**: arrivals at s cannot exceed cap_s over time; opening times enforced

### Task/Objective:

Minimize time‑to‑clear (when last evacuee arrives) and minimize unsheltered overflow, with a secondary objective to minimize the number and duration of contraflow operations.

## 2. Problem design

### Domain
Time‑indexed multi‑commodity flows (by zone) with binary contraflow decisions and resource‑constrained setups.

### Variable space
- f[z,e,h] ≥ 0: flow from zone z on arc e at time h
- y[e] ∈ {0,1}: contraflow active
- I[e] interval for setup with duration setup[e]; police resource capacity cap_pol per district

### Constraints
- Flow conservation at all nodes and time steps; initial supplies at zone sources
- Capacity per arc/time depends on y[e] and setup profile
- Setup intervals I[e] require police resources; cumulative across district ≤ cap_pol
- Shelter inflow limited; arrivals before open[s] prohibited

### Objective(s)
Lexicographic: (1) minimize clearance time; (2) minimize overflow and travel time; (3) minimize total contraflow duration and count.

### Relaxation opptions
Allow small temporary shelter queueing with penalties; allow partial contraflow activations with reduced gains.

## 3. Extra

### Learning Connections
- **Time-expanded flows** with binary capacity augmentation
- **NoOverlap/Cumulative** for setup resource scheduling
- **Precedence** for closures and openings

### Industry Relevance
- **Public Safety**: Faster, safer evacuations
- **Resource Use**: Efficient deployment of police and DOT crews
- **Robustness**: Plans resilient to uncertainty in compliance and traffic

### Extensions and Variations
- Compliance uncertainty scenarios (fraction of evacuees who depart late)
- Staged evacuation orders by zone (phasing)
- Transit plus highway multimodal flows

**Advanced Challenges:**
1. Signal timing adjustments at surface streets
2. Fuel availability constraints
3. Real‑time re‑routing with sensor feedback

**Related Problems:**
- Disaster logistics
- Survivable network design

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc time‑expanded flow model with binary 
decisions
- **Alternative**: OR‑Tools CP‑SAT with intervals for setups
- **Extensions**: Scenario‑based robustness and lexicographic 
objectives

**Implementation Hints:**
- Build a time‑expanded network and test baseline clearance without contraflow to identify binding bottlenecks; this guides which segments to consider for reversal.
- Model contraflow as binary edge states with setup intervals that temporarily reduce capacity; ensure ramp closures are triggered by reified implications.
- Stage shelters with opening times and rolling capacities; add slack variables for temporary queues to avoid infeasibility and penalize them heavily.
- Optimize lexicographically: clearance time first, then overflow and total contraflow duration; this produces operationally sensible plans.

**Difficulty Scaling:**
- **Beginner**: Single zone, 2 contraflow candidates
- **Intermediate**: 3 zones, 4 contraflow segments
- **Advanced**: 5+ zones, 8+ contraflow segments, multiple police districts


