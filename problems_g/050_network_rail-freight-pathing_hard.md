# Rail Freight Pathing with Meet-Pass and Platform Conflicts (Hard)

## Question Metadata
- **Problem Category**: Network/Scheduling
- **Question Number**: NET-050
- **Difficulty Level**: Hard
- **Learning Objective**: Assign train paths on a single/double-track network with meets, passes, and terminal platform constraints
- **Related Topics**: NoOverlap, Precedence, Cumulative, Regular (timetabling), Soft Constraints
- **Estimated Time**: 110 minutes
- **Taga**: [rail, freight, timetabling, capacity]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: Freight railroads must timetable trains over corridors with mixed single‑ and double‑track segments. Trains differ in speed, length, and priority; meets and passes occur at sidings or on double‑track segments. Terminals have limited platforms and yard leads; construction and passenger overlays constrain capacity. Goal: assign departure times and detailed paths to minimize total delay and priority‑weighted lateness while avoiding conflicts.]

### Scenario: Daytime corridor with work windows

[PROBLEM_DETAILED_DESC: Twenty‑four freight trains traverse a 180‑km corridor with 12 sidings and 2 terminals. Maintenance windows close two single‑track blocks for 30 minutes each. Passenger trains occupy the main at set times near terminals. Speeds vary by class; heavy trains have longer headways and acceleration.] 

### Given Information:

**[Data/Parameters Section]**
- Blocks/segments E with running times run[e,r], headway times hw[e]
- Trains R with priority pr[r], length len[r], speed class, earliest depart ed[r], preferred depart pref_dep[r]
- Sidings S with capacity; terminals with platform capacity and dwell
- Block closures windows; passenger occupancy intervals

### Constraints:

**[Constraint Categories]**
1. **NoOverlap**: On single‑track blocks, opposing directions cannot overlap; headways for same direction
2. **Precedence**: Segment order defines path; required stops observed
3. **Cumulative**: Terminal platforms and yard leads bounded; siding capacity for simultaneous trains

### Task/Objective:

[PROBLEM_OBJECTIVE: Minimize priority‑weighted lateness and total delay; secondary minimize deviations from preferred departures.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: Time‑space pathing of trains across blocks; resource usage on segments, sidings, and terminal platforms.]

### Variable space
[PROBLEM_VARIABLES: Intervals I[r,e] for train r on block e; departure dep[r] and arrival arr[r]; platform occupancy plat[u]; binary meet indicators at sidings if needed.]

### Constraints
[PROBLEM_CONSTRAINTS: (i) NoOverlap on conflicting directions on each single‑track block; (ii) headway transitions on same‑direction successive trains; (iii) Precedence: end(I[r,e_prev]) + turn[r,e_prev] ≤ start(I[r,e_next]); (iv) Terminal platform cumulative occupancy ≤ capacity; siding simultaneous presence ≤ capacity; (v) Maintenance/passenger windows forbid intersection with I[r,e].]

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Minimize Σ pr[r]·lateness[r] + α·total_delay + β·|dep[r]−pref_dep[r]| with lexicographic priority on priority‑weighted lateness.]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow alternate paths; small deviations into closure buffers with large penalty; permits meets outside planned sidings with penalty only if physically feasible.]

## 3. Extra

### Learning Connections

This problem integrates:
- **NoOverlap** on single‑track occupancy
- **Cumulative** terminal/siding resources
- **Regular** patterns for passenger overlays

### Industry Relevance

[Problem domain] problems are important because:
- **Reliability**: Meets and passes planned
- **Throughput**: Better block utilization
- **Safety**: Respect headways and closures

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- Heterogeneous priorities with passenger interactions
- Rolling horizon with disruption recovery
- Energy‑aware driving with speed profiles

**Advanced Challenges:**
1. Train length vs siding length feasibility
2. Crew hour limits and relief points
3. Locomotive/consist circulation coupling

**Related Problems:**
- Train timetabling and dispatching
- Airline ground resource scheduling

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 8 trains, 1 terminal, 6 sidings
- **Intermediate**: 24 trains, 2 terminals, 12 sidings
- **Advanced**: 50 trains, mixed closures and passenger overlays

**Implementation Hints:**
- Model blocks as resources with direction and headway constraints; encode conflicts using NoOverlap on per‑block timelines.
- Build candidate paths and fix them, then optimize timing; or co‑optimize path selection with big‑M constraints sparingly.
- Insert meet/pass decisions by allowing two trains to overlap only at sidings with bounded capacity; penalize long meets.
- Schedule priority trains first to anchor the timetable; then place lower priorities around closures using slack buffers. 