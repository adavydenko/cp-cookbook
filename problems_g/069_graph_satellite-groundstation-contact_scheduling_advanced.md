# Satellite–Ground Station Contact Scheduling with Conflicts (Advanced)

## Question Metadata
- **Problem Category**: Graph/Scheduling
- **Question Number**: GRP-069
- **Difficulty Level**: Advanced
- **Learning Objective**: Allocate satellite downlink/uplink passes to ground stations with conflicts and priorities
- **Related Topics**: Interval Graph Coloring, NoOverlap, Precedence, Soft Constraints
- **Estimated Time**: 95 minutes
- **Taga**: [satellite, groundstation, passes, scheduling]

---

## 1. Problem Framing

A constellation of satellites generates visibility windows (passes) over several ground stations. Each pass has start/end times, elevation, and data volume. Ground stations can handle at most one pass at a time per antenna chain; some passes require specific bands or polarization. Conflicts arise when passes overlap at the same station. Priority missions (e.g., disaster imagery) should be served first. The task is to select and schedule passes to stations to maximize weighted data return while avoiding conflicts and honoring per‑satellite and per‑station constraints.

### Scenario: Morning descending node cluster

Sixteen satellites and four ground stations; each satellite has 3–6 passes in a 4‑hour window. S‑band and X‑band antennas differ by station. Some satellites cannot downlink to specific stations due to regulatory limits. Weather degrades a subset of passes (lower data rate).

### Given Information:

**Data/Parameters Section**
- Passes P with (sat[p], station candidates S_p, band[p], start[p], end[p], capacity cap[p], priority w[p])
- Stations S with antenna chains A_s per band; per‑chain NoOverlap
- Compatibility matrix compat[p,s]∈{0,1}; degraded rate factor deg[p]∈(0,1]
- Minimum contact durations or setup times between passes on the same chain

### Constraints:

**Constraint Categories**
1. NoOverlap: at each station chain, scheduled passes must not overlap; include setup times
2. Compatibility: schedule pass p only at stations s with compat[p,s]=1 and band match
3. Per‑Satellite Limits: at most one downlink simultaneously per satellite; optional daily data cap per satellite
4. Precedence (optional): certain calibration passes must occur before data passes

### Task/Objective:

Maximize Σ scheduled w[p]·cap_eff[p], where cap_eff considers degraded rates and partial allocations if allowed; secondary minimize number of station switches.

## 2. Problem design

### Domain
Interval scheduling and coloring on station chains with selection among candidate stations per pass.

### Variable space
- y[p,s]∈{0,1} select station s for pass p; I[p] interval for scheduled contacts
- z[p]∈{0,1} whether pass scheduled; chain assignment c[p] at station s

### Constraints
- For each station chain, NoOverlap on I[p] where y[p,s]=1 and chain matches
- Σ_s y[p,s] = z[p] and y[p,s]≤compat[p,s]
- Per‑satellite: overlapping passes for same satellite not both scheduled
- Setup times between consecutive passes on same chain

### Objective(s)
Maximize Σ_p w[p]·cap[p]·deg[p]·z[p] − α·Σ station_switch penalties; optional partial scheduling with proportional cap.

### Relaxation opptions
Allow small NoOverlap violations via short overlaps with heavy penalty; allow alternative stations with lower deg when primary is full.

## 3. Extra

### Learning Connections
- Interval graph coloring across resources
- Optional precedence for calibration
- Soft costs for switching

### Industry Relevance
- Higher data return from limited ground resources
- Robustness under weather and station outages
- Priority support for urgent missions

### Extensions and Variations
- Multi‑orbit periods with daily planning
- Weather scenarios with stochastic capacity
- Cross‑support between agencies with costs

**Advanced Challenges:**
1. Antenna pointing constraints and slew time
2. Multi‑beam stations with partial overlaps
3. Joint uplink/downlink coordination

**Related Problems:**
- Machine scheduling with alternative machines
- Weighted interval scheduling

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 6 satellites, 2 stations, S‑band only
- Intermediate: 16 satellites, 4 stations, S/X bands
- Advanced: 40 satellites, mixed bands, weather scenarios

**Implementation Hints:**
- Build per‑station-chain NoOverlap sets; add setup times via transition times.
- Pre‑filter station candidates per pass by compatibility, band, and elevation; sort by priority.
- Use lexicographic optimization: first maximize weighted cap, then minimize switches.
