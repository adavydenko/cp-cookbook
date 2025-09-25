# Multimodal Last‑Mile with Transit and Cargo Bikes (Intermediate)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-065
- **Difficulty Level**: Intermediate
- **Learning Objective**: Route parcels via transit trunk lines and cargo bikes to minimize time and emissions
- **Related Topics**: Multi‑commodity Flow, Precedence, Time Windows, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [last-mile, transit, cargo-bikes, emissions]

---

## 1. Problem Framing

A logistics operator uses urban rail/bus as trunk lines and cargo bikes for last‑mile. Parcels originate at depots, travel on transit to micro‑hubs, then are delivered by bikes. Transit has fixed schedules and capacity limits; bikes have time windows and capacity. Some parcels require refrigeration and must avoid long transfers. The objective is to assign parcels to transit trips and bike tours to meet delivery windows while minimizing travel time and emissions.

### Scenario: Evening peak in a dense core

Two depots feed 5 micro‑hubs via 3 rail lines and 2 frequent bus routes. There are 480 parcels with delivery windows, of which 60 require cold‑chain handling. Rail cars have capacity per trip; bus capacity varies by time. Bikes carry up to 50 kg and operate within 3 km of hubs. Emissions from transit are low per unit; van fallback is allowed with high penalties.

### Given Information:

**Data/Parameters Section**
- Transit trips T with departure/arrival times and capacities cap[t]
- Hubs H with bike fleets B_h and bike capacity Q
- Parcels P with origin depot o[p], destination zone z[p], delivery window [a[p],b[p]], weight w[p], cold flag
- Travel times on transit arcs and bike networks; emissions factors

### Constraints:

**Constraint Categories**
1. Precedence: parcel path depot→transit→hub→bike→customer in order
2. Transit Capacity/Schedule: Σ assigned parcels’ weight on trip t ≤ cap[t]; parcels must board before depart and alight after arrive
3. Bike Capacity/Time Windows: per tour load ≤ Q; arrivals within [a[p],b[p]] with soft lateness
4. Cold‑Chain: max transfer dwell ≤ threshold; prefer refrigerated hubs for cold parcels

### Task/Objective:

Minimize total travel time and emissions; secondary minimize lateness and van fallback usage.

## 2. Problem design

### Domain
Time‑expanded network for transit; VRP layer for bike tours per hub.

### Variable space
- y[p,t]∈{0,1} assign parcel p to transit trip t; flow balance along transit legs
- x_h[k,i,j] for bike k at hub h along last‑mile graph; t_h[k,i] arrival times
- v[p]∈{0,1} van fallback usage

### Constraints
- Each parcel chooses one transit path to a hub then one bike tour to destination
- Transit capacity per trip; schedule precedence satisfied
- Bike VRP constraints: flow conservation, capacity, time windows
- Cold‑chain dwell limits between transit arrival and bike pickup

### Objective(s)
Minimize Σ transit_time + bike_time + α·emissions + β·lateness + γ·Σ v[p].

### Relaxation opptions
Allow limited over‑capacity on off‑peak transit with penalties; allow van fallback with large penalties to guarantee feasibility.

## 3. Extra

### Learning Connections
- Multi‑layer modeling: transit flows + bike VRP
- Time‑expanded schedules and capacity constraints
- Soft constraints for service quality and emissions

### Industry Relevance
- Reduces emissions by leveraging transit
- Eases congestion in dense cores
- Maintains service quality with hybrid operations

### Extensions and Variations
- Stochastic arrival of parcels (rolling horizon)
- Dynamic rebalancing of bikes between hubs
- Real‑time trip selection with disruptions

**Advanced Challenges:**
1. Coordinating refrigerated micro‑hubs and cold bikes
2. Service level differentiation (premium vs standard)
3. Rider shift planning integration

**Related Problems:**
- Hub‑and‑spoke distribution
- VRPTW with multi‑modal legs

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 150 parcels, 1 rail line, 2 hubs
- Intermediate: 480 parcels, 3 rail lines, 5 hubs
- Advanced: 1,200 parcels, 5 lines, 10 hubs with dynamic updates

**Implementation Hints:**
- Build a time‑expanded transit graph to select feasible trips; then solve bike VRPs per hub.
- Pre‑assign cold parcels to refrigerated hubs or enforce tight dwell limits; reify van fallback sparingly.
- Use decomposition: fix transit assignment first, then optimize bike tours; iterate if needed.
