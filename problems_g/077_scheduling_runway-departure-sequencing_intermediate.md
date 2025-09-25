# Runway Departure Sequencing with Wake Turbulence and CTOTs (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-077
- **Difficulty Level**: Intermediate
- **Learning Objective**: Sequence departing aircraft with wake separation, slot times, and runway occupancy
- **Related Topics**: NoOverlap, Precedence, Sequence/Stretch, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [aviation, runway, departures, wake]

---

## 1. Problem Framing

An airport must sequence departing flights on a single runway subject to wake turbulence separation, runway occupancy time, and Coordinated Take‑Off Times (CTOTs) issued by flow management. Flights have pushback readiness windows and taxi times to the runway. The tower seeks an order that respects minimum separations between pairs depending on leader/follower wake categories, meets CTOT windows, and avoids excessive holding at the threshold. The objective is to minimize total delay and CTOT violations while maintaining runway throughput.

### Scenario: Morning peak wave

Fifty departures (categories Heavy, Medium, Light) are planned between 07:00 and 08:30. CTOT windows of ±5 minutes apply to 20 of them. Runway occupancy per departure is 45–60 seconds. Taxi times vary by gate and congestion. Minimum separations range from 60 to 120 seconds depending on wake pairing. Some flights have connection priorities and should be advanced if feasible.

### Given Information:

**Data/Parameters Section**
- Flights F with wake cat cat[f]∈{H,M,L}, earliest lineup etax[f], CTOT windows [cmin[f], cmax[f]] (optional), priority w[f]
- Pairwise separation sep[cat[leader], cat[follower]] (seconds)
- Runway occupancy occ[f]; optional lineup buffers
- Taxi times already absorbed in etax[f]

### Constraints:

**Constraint Categories**
1. Sequence/Separation: for consecutive flights i→j, takeoff_time[j] ≥ takeoff_time[i] + max(occ[i], sep[cat[i],cat[j]])
2. Readiness: takeoff_time[f] ≥ etax[f]
3. CTOT Windows: cmin[f] ≤ takeoff_time[f] ≤ cmax[f] + slack[f] for flights with CTOT; slack penalized
4. Single Runway: one flight departs at a time (implied by separation)

### Task/Objective:

Minimize total delay from earliest feasible times plus CTOT slack penalties; secondary minimize weighted priority delays.

## 2. Problem design

### Domain
Single‑machine sequencing with pair‑dependent setup (wake separation) and release dates (etax) and time windows (CTOTs).

### Variable space
- Order variables (permutation) or binary y[i,j] indicating i precedes j
- Takeoff times t[f] continuous; slack[f]≥0 for CTOT violations

### Constraints
- For any pair i≠j: y[i,j] + y[j,i] = 1
- If y[i,j]=1 then t[j] ≥ t[i] + max(occ[i], sep[cat[i],cat[j]])
- t[f] ≥ etax[f]
- CTOT windows with slack

### Objective(s)
Minimize Σ_f (t[f] − etax[f]) + α·Σ_f slack[f] − β·Σ_f w[f]·advancement[f] (or add negative delay weights for priorities).

### Relaxation opptions
Allow limited separation shortfalls with huge penalties (for what‑if only); allow swapping adjacent pairs to reduce priority delay.

## 3. Extra

### Learning Connections
- Sequence‑dependent setup times
- Release dates and time windows
- Prioritized delay minimization

### Industry Relevance
- Improves departure punctuality and runway throughput
- Complies with wake safety separations
- Integrates flow management CTOTs

### Extensions and Variations
- Multiple runways with crossing constraints
- Taxiway conflicts and pushback metering
- Mixed arrivals/departures sequencing

**Advanced Challenges:**
1. Stochastic taxi and lineup times
2. Variable separations with RECAT
3. Collaborative decision making with airlines

**Related Problems:**
- Single machine with sequence‑dependent setups
- Job sequencing with release dates

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 15 flights, 2 wake classes, no CTOTs
- Intermediate: 50 flights, 3 wake classes, CTOTs
- Advanced: 120 flights, crossing runways and mixed ops

**Implementation Hints:**
- Use permutation variables or position‑based assignment; compute separations from leader/follower categories.
- Pre‑sort by earliest feasible time to seed a good order; local‑search swap to reduce delay before CP refinement.
- Model CTOT windows with soft slacks to maintain feasibility; tune α to enforce compliance.
