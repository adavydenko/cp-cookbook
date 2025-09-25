# Operating Room Scheduling with ICU Bed Coupling (Advanced)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-041
- **Difficulty Level**: Advanced
- **Learning Objective**: Coordinate OR schedules with surgeon availability and scarce downstream ICU/step-down capacity
- **Related Topics**: NoOverlap, Precedence, Cumulative, Table, GCC, Soft Constraints
- **Estimated Time**: 95 minutes
- **Taga**: [healthcare, OR, ICU, scheduling, resilience]

---

## 1. Problem Framing

Hospitals strive to maximize the use of expensive operating rooms (ORs) while avoiding downstream bottlenecks in post‑operative care. Complex elective cases compete with urgent add‑ons; specialized equipment (e.g., robotic systems) and qualified teams must be synchronized; and limited ICU or step‑down beds must be available precisely when cases finish. In surge periods, ICUs run near capacity, so upstream scheduling must anticipate bed availability to prevent recovery hallway boarding and cancellation cascades. This problem asks you to produce a day‑ahead OR schedule across 8 rooms for 40 surgical cases, coordinating surgeon calendars, anesthesia staffing, scarce equipment, cleaning turnovers, and coupled ICU/step‑down reservations.

### Scenario: Mixed elective and urgent cases under ICU pressure

There are 12 surgeons across service lines (cardiac, neuro, ortho, general). Two robotic towers are shared; two neuromonitoring teams are available daytime only; anesthesia staffing caps concurrent cases. Case durations are stochastic but scheduled using expected times plus buffers. Forecasts indicate 6–10 ICU beds and 12–18 SD beds available throughout the day with time‑varying releases as prior patients discharge. Urgent cases may arrive with short notice; block time policies encourage assigning elective cases to particular rooms/days but allow overrides.

### Given Information:

**[Data/Parameters Section]**
- Rooms R={1..8} with session windows [open_r, close_r] and turnover times τ_r
- Cases C={1..40} with surgeon s[c], service line sl[c], expected duration p[c], setup/cleanup times, required resources (robotic?, neuromonitoring?)
- Surgeon calendars avail_s[t] and max daily hours; anesthesia provider capacity cap_anes[t]
- ICU and step‑down time‑phased capacities cap_ICU[t], cap_SD[t]; dwell distributions dwell_type[sl] for post‑op length of stay
- Priority prio[c] (urgent/elective); block ownership block[c] with soft adherence weights

### Constraints:

**[Constraint Categories]**
1. **Precedence**: setup → procedure → cleanup; within‑room ordering decisions
2. **NoOverlap**: Rooms run at most one case at a time including turnovers; surgeons cannot overlap; robots and neuromonitoring are shared disjunctive resources
3. **Cumulative**: Anesthesia providers concurrent usage ≤ cap_anes[t]
4. **Bed Coupling**: Case completion reserves ICU or SD bed according to sl[c]; cumulative occupancy profiles must not exceed cap_ICU and cap_SD over time
5. **Block/GCC**: Distribution of elective cases by service line and block adherence within tolerance; GCC on cases per service line per day

### Task/Objective:

Construct a feasible day schedule assigning each case to a room and start time and reserving post‑op beds, minimizing overtime and cancellations while prioritizing urgent cases and respecting block policies.

## 2. Problem design

### Domain
Interval scheduling with shared renewable resources and downstream capacity coupling.

### Variable space
- I[c] intervals for cases; start[c], end[c]
- room[c] ∈ R; robot_used[c], monitor_used[c] ∈ {0,1}
- bed_type[c] ∈ {ICU, SD}; bed_res[c,t] ∈ {0,1} reservation indicators

### Constraints
- Room disjunction with turnovers: NoOverlap({I[c] | room[c]=r}, transitions=τ_r)
- Surgeon disjunction: NoOverlap on surgeon timelines; enforce availability windows
- Shared resources: robots and neuromonitoring teams via NoOverlap resource pools
- Cumulative anesthesia capacity per time t
- Bed coupling: table dwell_type[sl[c]] determines contribution pattern from end[c] to ICU/SD cumulatives

### Objective(s)
Lexicographic: (1) minimize cancellations and ICU overflows; (2) minimize overtime and anesthesia overcapacity; (3) minimize block deviations and equipment idle gaps.

### Relaxation opptions
Allow limited ICU overflow by activating surge beds with large penalty; allow minor surgeon overtime; allow robot swap delays (setup penalties) when towers are shared.

## 3. Extra

### Learning Connections
This problem integrates:
- **NoOverlap/Precedence** for OR sequencing and resource exclusivity
- **Cumulative** for anesthesia and post‑op bed capacities
- **Table/GCC** for dwell distributions and block adherence

### Industry Relevance
- **Safety**: Ensures staffed bed availability post‑op
- **Efficiency**: Higher OR utilization without boarding
- **Fairness**: Honors block policies while accommodating urgencies

### Extensions and Variations
- Stochastic durations with robust buffers
- Multi‑day rolling horizon and PACU coupling
- Add staffing rosters for nurses and scrub techs

**Advanced Challenges:**
1. Real‑time re‑scheduling on urgent arrivals
2. Surgeon preference scores and continuity of care
3. Learning curves reflected in durations

**Related Problems:**
- ICU nurse rostering
- Operating theater block scheduling

## 4. Implementation Notes

**Implementation Hints:**
- Model setup, procedure, and cleanup as distinct intervals with transition times per room; use NoOverlap with transitions for room sequences.
- Encode anesthesia capacity and bed occupancy as cumulatives over discrete time buckets; precompute dwell profiles by service line via table lookups.
- Reserve ICU/SD capacity by convolving case end times with dwell profiles; if needed, add reified surge‑bed activation with large penalties.
- Implement lexicographic goals by prioritizing urgent cases and cancellations first, then overtime/overcapacity, then block deviations.

**Difficulty Scaling:**
- **Beginner**: 4 rooms, 16 cases
- **Intermediate**: 8 rooms, 40 cases
- **Advanced**: 12 rooms, 80 cases
