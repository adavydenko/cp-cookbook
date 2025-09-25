# Urban EV Charging Allocation with Dynamic Pricing and Equity (Intermediate)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-075
- **Difficulty Level**: Intermediate
- **Learning Objective**: Allocate charging sessions across stations with dynamic prices and equity constraints
- **Related Topics**: Multi-period Flow, Cumulative, GCC, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [EV, charging, pricing, equity]

---

## 1. Problem Framing

A city manages a network of public EV chargers with time‑varying electricity prices and occupancy caps. Drivers request charging sessions with arrival times, required energy, and maximum willingness to pay. The city aims to steer demand to underused stations and off‑peak hours via dynamic pricing while ensuring equitable access across neighborhoods. The problem is to assign sessions to stations and time slots respecting station capacity, meeting energy needs, and maximizing social welfare subject to equity targets.

### Scenario: Evening peak in mixed neighborhoods

Station set includes 10 fast chargers and 30 level‑2 clusters across 6 districts. Prices can be adjusted hourly within a band and must be consistent across clusters in the same district. Target: at least τ fraction of sessions in equity‑priority districts; avoid station overload. Drivers have elastic demand: sessions may be deferred within a 2‑hour window if priced lower.

### Given Information:

**Data/Parameters Section**
- Sessions R with arrival a[r], latest start b[r], energy need E[r], duration dur[r], max WTP wtp[r]
- Stations S with slots H, capacity cap[s,h] (simultaneous plugs), base price base[s,h]
- Price bounds Δmin/Δmax per district; equity districts D_eq with target share τ
- Conversion from price to acceptance (simple threshold or elasticity model)

### Constraints:

**Constraint Categories**
1. Capacity/Cumulative: Σ assigned sessions at station s, slot h ≤ cap[s,h]
2. Timing: start[r] within [a[r],b[r]]; occupy dur[r] consecutive slots
3. Energy/Acceptance: assigned only if price[s,h] ≤ wtp[r] and energy E[r] delivered by dur[r]
4. Equity/GCC: share of assigned sessions in D_eq ≥ τ
5. Pricing Consistency: price[s,h] = base[s,h] + Δ[district(s),h], with Δ within [Δmin,Δmax]

### Task/Objective:

Maximize social welfare Σ (wtp[r] − price at assignment) over accepted sessions − penalties for equity shortfall and overload risk; secondary smooth prices over time.

## 2. Problem design

### Domain
Time‑indexed assignment of sessions to station slots; district‑level price offsets; equity share constraints.

### Variable space
- x[r,s,h]∈{0,1} assign session r to start at station s, slot h
- Δ[d,h] price offset; accepted[r]∈{0,1}
- eq_short≥0 equity shortfall

### Constraints
- For each r: Σ_{s,h∈[a,b]} x[r,s,h] = accepted[r]
- Capacity per (s,h..h+dur−1)
- Pricing acceptance: if x[r,s,h]=1 then base[s,h]+Δ[district(s),h] ≤ wtp[r]
- Equity: Σ_{r,s∈D_eq,h} x[r,s,h] ≥ τ·Σ_{r,s,h} x[r,s,h] − eq_short

### Objective(s)
Maximize Σ_{r,s,h} x[r,s,h]·(wtp[r] − base[s,h] − Δ[district(s),h]) − α·eq_short − β·Σ |Δ[d,h] − Δ[d,h−1]|.

### Relaxation opptions
Allow small capacity overruns with penalty; allow a small fraction of sessions to be unserved; permit price smoothness violations.

## 3. Extra

### Learning Connections
- Multi‑period assignment with price decision variables
- Equity share constraints via GCC/ratio
- Price smoothing as temporal regularization

### Industry Relevance
- Improves charger utilization and fairness
- Manages peak load via pricing
- Aligns with city policy goals

### Extensions and Variations
- Elastic demand with probabilistic acceptance
- Demand response coupling to feeders
- Reservation priority classes

**Advanced Challenges:**
1. Stochastic arrivals; online pricing
2. Cross‑district spillover effects
3. V2G sessions with exports

**Related Problems:**
- Facility assignment with capacity
- Pricing and assortment optimization

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 200 sessions, 10 stations, 3 districts
- Intermediate: 800 sessions, 40 stations, 6 districts
- Advanced: 2,000 sessions, 100 stations, elastic demand

**Implementation Hints:**
- Start with fixed Δ to find feasible assignments; then optimize Δ to improve welfare subject to equity and capacity.
- Use cumulative constraints to enforce consecutive slot occupancy; model acceptance via simple thresholds first.
- Penalize Δ changes across hours to produce smooth district price profiles.
