# Container Yard Space‑Time Stacking with Crane Constraints (Intermediate)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-064
- **Difficulty Level**: Intermediate
- **Learning Objective**: Assign containers to stacks over time with crane access and rehandle minimization
- **Related Topics**: NoOverlap 2D/3D (stacking), Precedence, Cumulative, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [ports, container, yard, stacking]

---

## 1. Problem Framing

A terminal yard receives import, export, and transshipment containers with known arrival and departure ETAs. Containers are stored in stacks (bays, rows, tiers). Crane operations require that containers departing sooner be accessible without excessive rehandles. Some containers are reefers requiring powered slots; overweight containers have stacking limits. The goal is to assign each container to a bay/row/tier over time to minimize rehandles and travel distances while respecting stack heights, reefer slot availability, and crane workload limits.

### Scenario: Mixed import/export window

Over a 24‑hour window, 600 containers arrive and 500 depart, with 6 RTGs and 2 reachstackers operating. Max stack height is 5. Reefers must be placed in powered slots in designated rows. Export boxes for the morning vessel should be consolidated for fast retrieval. Yards are partitioned into zones with different travel costs to cranes.

### Given Information:

**Data/Parameters Section**
- Containers C with arrival a[c], departure d[c], weight class w[c], reefer flag r[c]
- Yard layout: bays B, rows R, tiers T=1..H with powered slots P⊂(B×R)
- Moves cost travel(bay,row) to cranes; rehandle cost per overstack
- Cranes K with hourly capacity capK[h]

### Constraints:

**Constraint Categories**
1. Stacking/NoOverlap: at most one container per (b,r,t) at any time; stack order must respect departure times to avoid deadlocks
2. Height/Weight: Σ tiers ≤ H; overweight containers limited to lower tiers
3. Reefers: containers with r[c]=1 must be assigned to powered slots
4. Crane Capacity: hourly moves ≤ capK[h] across active cranes

### Task/Objective:

Minimize total rehandles and travel costs; secondary balance crane workloads across hours.

## 2. Problem design

### Domain
Space‑time packing in discrete time buckets; stacks are 1D with FIFO‑like precedence by departure.

### Variable space
- pos[c]=(b,r,t) assignment; time intervals store[c] from a[c] to d[c]
- rehandle[c] count; moves[h] crane moves per hour

### Constraints
- Mutual exclusion per slot over time (no two containers in same (b,r,t) interval)
- If c is below c' in same stack then d[c] ≥ d[c'] (departure ordering)
- Reefers only in powered slots; tier limits and overweight tier caps
- Σ moves[h] ≤ capK[h]

### Objective(s)
Minimize Σ rehandle[c] + α·Σ travel(pos[c]) + β·Σ_h |moves[h] − targetMoves[h]|.

### Relaxation opptions
Allow a small number of reefer exceptions with very high penalty; allow temporary departure ordering violations with modeled rehandle counts.

## 3. Extra

### Learning Connections
- 3D/space‑time packing with stack precedence
- Cumulative hourly crane capacity
- Soft costs for rehandles and travel

### Industry Relevance
- Faster vessel operations by reducing rehandles
- Energy and cable management for reefers
- Crane smoothing avoids peaks

### Extensions and Variations
- Dynamic arrivals with rolling horizon
- Multiple crane types and interference zones
- Yard reshuffle planning before vessel cut‑off

**Advanced Challenges:**
1. Stochastic arrival uncertainties
2. Vessel window synchronization
3. Multi‑objective emissions vs. travel

**Related Problems:**
- Stack rearrangement
- Storage location assignment

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 150 containers, H=4, 2 cranes
- Intermediate: 600 containers, H=5, 8 cranes
- Advanced: 1500 containers, H=6, multiple reefer zones

**Implementation Hints:**
- Enforce departure precedence within stacks to avoid deadlocks; use big‑M or reified ordering.
- Pre‑assign reefers to powered slots first; then fill export groups near crane access lanes.
- Approximate rehandles by counting inversions (containers with earlier departures under later ones) and penalize.
