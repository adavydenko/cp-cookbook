# Hospital Pharmacy Restocking with Temperature and Time Windows (Intermediate)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-062
- **Difficulty Level**: Intermediate
- **Learning Objective**: Route carts to restock wards with controlled-temperature meds under time windows
- **Related Topics**: Circuit/Path, Time Windows, Capacity, Cumulative, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [hospital, pharmacy, routing, cold-chain]

---

## 1. Problem Framing

A hospital pharmacy must deliver medications and supplies to wards and clinics several times a day. Some meds require 2–8°C handling with limited out‑of‑fridge exposure time. Carts have limited capacity and may carry portable coolers. Wards have time windows aligned with med rounds; elevators create vertical bottlenecks. The goal is to plan restocking routes that respect temperature constraints, time windows, and resource limits while minimizing tardiness and total travel time.

### Scenario: Midday restock wave

There are 20 delivery points (wards/clinics) and 3 carts. Each ward has a 30‑minute preferred window and a service time. Cold‑chain items must not exceed 20 minutes cumulative exposure outside controlled storage before delivery; each cooler allows up to 60 minutes thermal autonomy per pack. Elevators E1/E2 can handle only one cart at a time and cause delays during peak.

### Given Information:

**Data/Parameters Section**
- Nodes N={depot}∪wards; travel times tt[i,j], distances dist[i,j]
- Time windows [a[i],b[i]]; service times s[i]
- Demand volumes vol[i]; cold‑chain demand cold[i]
- Carts K with capacity Q and cooler capacity packs[k]
- Elevator resources with service calendars; exposure budget T_exp=20 min per cold item segment

### Constraints:

**Constraint Categories**
1. Circuit/Path: each cart starts/ends at the pharmacy; each ward visited at most once
2. Capacity: cumulative loaded volume ≤ Q; cooler packs constrain cold items delivered per trip
3. Time Windows: arrivals within [a[i],b[i]] with soft lateness; service adds to schedule
4. Cold‑chain Exposure: cumulative out‑of‑fridge time per item ≤ T_exp, modeled via time between depot/outbound cooler load and delivery
5. Elevator Cumulative: at any time, E1/E2 serve at most one cart (NoOverlap resource)

### Task/Objective:

Minimize total lateness and travel time; secondary minimize elevator waiting and cold‑chain exposure slack.

## 2. Problem design

### Domain
VRPTW with additional temperature exposure and shared elevator resources.

### Variable space
- x[k,i,j]∈{0,1}; t[k,i] arrival times; load[k,i]
- exp[k,i] cumulative exposure for cold items carried to i; elev intervals for elevator rides

### Constraints
- Flow conservation per cart; depot start/end
- Capacity/load progression; cooler pack usage bounds cold deliveries per tour
- Time windows with lateness slack
- Exposure update: exp[k,j] = exp[k,i] + (t[k,j] − t[k,i] − chilled_time) ≤ T_exp
- Elevator NoOverlap on intervals representing rides

### Objective(s)
Lexicographic: (1) minimize Σ lateness[i]; (2) minimize travel + elevator waiting; (3) minimize total exposure slack.

### Relaxation opptions
Allow a small number of window breaches with penalties; allow exposure overruns with very high penalties; allow split deliveries for bulky items.

## 3. Extra

### Learning Connections
- VRPTW core with capacity
- Reified exposure tracking via cumulative time
- Shared resource modeling for elevators

### Industry Relevance
- Patient safety: timely and properly handled meds
- Efficiency: fewer trips and delays
- Compliance: cold‑chain handling requirements

### Extensions and Variations
- Add return flows for waste pickups
- Integrate with pneumatic tube availability
- Multi‑floor zoning with elevator assignment

**Advanced Challenges:**
1. Stochastic elevator delays
2. Inventory coupling with ward PAR levels
3. Multi-wave scheduling with cutoffs

**Related Problems:**
- Hospital food delivery routing
- Cold‑chain last-mile logistics

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 10 wards, 2 carts, 1 elevator
- Intermediate: 20 wards, 3 carts, 2 elevators
- Advanced: 40 wards, 5 carts, complex cold‑chain mixes

**Implementation Hints:**
- Start with a VRPTW model; add elevator NoOverlap as a shared resource tied to time in/out events.
- Track exposure as time since last depot/cooler load; reset when visiting the pharmacy.
- Use lexicographic objectives to prioritize on‑time delivery, then efficiency; penalize exposure overruns heavily.
