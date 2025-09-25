# Demand-Responsive Microtransit with Pooling and SLAs (Intermediate)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-042
- **Difficulty Level**: Intermediate
- **Learning Objective**: Route shuttles to serve on-demand requests with pooling, detour limits, ADA compatibility, and time windows
- **Related Topics**: Circuit/Path, Pickup-and-Delivery with Time Windows, Cumulative, Reified Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [microtransit, routing, pooling, ADA, smart-city]

---

## 1. Problem Framing

Demand‑responsive microtransit sits between fixed‑route buses and point‑to‑point ride‑hailing. Riders submit pickup/drop‑off requests with time windows; the operator assigns trips to shared shuttles to balance convenience with cost. Pooling works only if detours, in‑vehicle times, and pickup lateness remain within service‑level agreements (SLAs). This problem asks you to build routes for 12 shuttles to serve 180 requests over a two‑hour horizon with strict capacity, detour, and wait‑time constraints. A subset of shuttles is wheelchair‑accessible, and curb‑management rules limit simultaneous dwell at popular virtual stops.

### Scenario: Peak commute period in a mixed‑density corridor

Requests cluster near transit hubs and spread across residential blocks. Institutional customers (universities, hospitals) have tighter wait SLAs. The fleet includes 3 ADA vehicles. Several nodes are designated virtual stops to simplify curb usage; dwell capacity is limited to avoid congestion. Travel times are asymmetric due to one‑way segments and bus lanes; some short turns are prohibited.

### Given Information:

**[Data/Parameters Section]**
- Requests i=1..180 with pickup p_i, drop d_i, pickup window [a_i,b_i], latest drop L_i, passenger count q_i, ADA flag
- Shuttles K=12 with capacity Q_k, ADA flag
- Travel time tt[u,v], distance dist[u,v], service time s[u]
- Virtual stops V with dwell limit cap_dwell[v]
- Detour limit Δ: in‑vehicle time ≤ (1+Δ)·direct_tt(p_i,d_i)

### Constraints:

**[Constraint Categories]**
1. **Pickup-and-Delivery**: Precedence per request (pickup before drop) on the same vehicle
2. **Time Windows**: Pickup within [a_i,b_i]; drop by L_i
3. **Capacity/Cumulative**: Vehicle load along route ≤ Q_k; dwell at virtual stop v limited via cumulative resource
4. **Detour/Service**: In‑vehicle time per rider bounded by Δ; optional soft slacks for a small fraction of riders
5. **ADA Compatibility**: ADA requests must be served by ADA vehicles; table of accessible stops

### Task/Objective:

Maximize served demand and on‑time pickups while minimizing total distance and lateness penalties; output feasible routes and timetables.

## 2. Problem design

### Domain
Pickup‑and‑delivery VRP with time windows and per‑rider detour constraints.

### Variable space
- x[k,u,v] ∈ {0,1}: vehicle k uses arc u→v; sequence positions pos[k,n]
- t[k,u] arrival times; load[k,u] onboard counts
- y[i] ∈ {0,1}: request served indicator; slack variables for detour/wait if soft

### Constraints
- Flow conservation per vehicle; each served request visited exactly once (pickup and drop)
- Precedence t[k,d_i] ≥ t[k,p_i] + s[p_i] + tt[p_i,d_i]
- Capacity along route via load conservation; 0 ≤ load ≤ Q_k
- Detour time measured by ride time vs direct_tt via element/table; enforce limit or penalize slack
- Dwell capacity at virtual stops via cumulative resource across vehicles in time
- ADA feasibility: x disallowed if stop not accessible for ADA request

### Objective(s)
Lexicographic: (1) maximize Σ y[i]; (2) minimize weighted lateness and detour slacks; (3) minimize total distance.

### Relaxation opptions
Allow a capped number of SLA breaches with high penalties; allow transfers to fixed routes via virtual stops with transfer penalties.

## 3. Extra

### Learning Connections
- **Pickup‑and‑delivery** modeling with time windows
- **Cumulative** dwell limits at virtual stops
- **Reified** detour slacks for fairness and service quality

### Industry Relevance
- **Accessibility**: ADA compliance
- **Efficiency**: High pooling rates reduce cost per rider
- **Reliability**: SLA adherence drives adoption

### Extensions and Variations
- Stochastic arrivals (online/rolling horizon)
- Fleet heterogeneity (EVs with charging)
- Zone‑based incentives and geofenced service areas

**Advanced Challenges:**
1. Rebalancing idle vehicles between peaks
2. Driver shift and break constraints
3. Integration with fixed routes for timed transfers

**Related Problems:**
- Dial‑a‑Ride Problem (DARP)
- First/last‑mile design

## 4. Implementation Notes

**Implementation Hints:**
- Pair each request’s pickup and drop with precedence on the same vehicle; start from a greedy insertion that respects time windows and detour caps.
- Maintain onboard load via load conservation; cap dwell per virtual stop using a shared resource to avoid unrealistic clustering.
- Treat detour and wait as soft slacks for at most a small fraction of riders; penalize them to steer toward SLA compliance.
- Solve lexicographically: maximize served, then minimize lateness and detour slack, then total distance.

**Difficulty Scaling:**
- **Beginner**: 40 requests, 6 shuttles
- **Intermediate**: 180 requests, 12 shuttles
- **Advanced**: 400 requests, 24 shuttles
