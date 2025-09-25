# Aircraft Maintenance Check Scheduling with Hangar and Crew Limits (Advanced)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-071
- **Difficulty Level**: Advanced
- **Learning Objective**: Schedule A/B/C checks across hangars with crew specialties and flight constraints
- **Related Topics**: NoOverlap, Precedence, Cumulative, Sequence/Stretch, Soft Constraints
- **Estimated Time**: 95 minutes
- **Taga**: [aviation, maintenance, hangars, scheduling]

---

## 1. Problem Framing

An airline must schedule mandatory maintenance checks (A/B overnight, C heavy) for its fleet without disrupting operations. Each aircraft has a latest‑by date in flight hours or calendar days. Hangars have limited bays and specialized crews (structures, avionics, engines). Some tasks require sequence (inspection before repair) and minimum ground times. Ferry flights to maintenance bases are possible but costly. The goal is to assign checks to hangars and start times that meet regulatory deadlines while minimizing ferry cost, overtime, and schedule disruption.

### Scenario: Mixed A/B overnights and upcoming C checks

The fleet has 48 aircraft across 3 families (narrowbody, widebody). Two maintenance bases have 4 and 3 bays respectively; line stations can perform A/B overnights with reduced capability. In the next 30 days, 90 A/B checks and 12 C checks are due. Crew teams are shift‑based with daily hour caps; heavy checks need multi‑team overlaps. Some bays cannot accommodate widebodies.

### Given Information:

**Data/Parameters Section**
- Aircraft set F with type typ[f], location loc[f], due window [ear[f], late[f]] in hours/dates
- Checks K with duration dur[k,typ], crew needs crew[k,disc], bay type requirements
- Bases B with bays bay[b] and type capability; line stations L for A/B only
- Crew disciplines D (structures/avionics/engines) with per‑day capacity cap[d,day]
- Ferry cost fer[f,b]; overtime penalty; ground time constraints for consecutive tasks

### Constraints:

**Constraint Categories**
1. NoOverlap: per bay, at most one aircraft; per aircraft, at most one active check
2. Precedence: inspection → repair tasks within a check; heavy checks require staging
3. Cumulative: crew discipline usage per day ≤ cap[d,day]; heavy checks may require simultaneous disciplines
4. Capability: bay must support aircraft type and check type (table)
5. Deadlines: check must finish by late[f] (soft slack allowed); earliest start ≥ ear[f]

### Task/Objective:

Minimize ferry + overtime + lateness penalties with lexicographic priority on meeting deadlines and capability feasibility.

## 2. Problem design

### Domain
Interval scheduling of checks on bays with daily crew cumulatives and aircraft‑specific deadlines.

### Variable space
- I[f,k] interval if aircraft f gets check k; start/end times
- assign[f,k,b]∈{0,1} bay assignment; use[f,k,d,day] crew hours consumed
- tard[f,k] deadline slack; ferry[f,b] activated if loc[f]≠b

### Constraints
- For each bay b: NoOverlap on intervals assigned to b
- For each aircraft f: at most one active check at a time; sum of checks per policy
- Crew cumulatives: Σ_{f,k at day} use[f,k,d,day] ≤ cap[d,day]
- Capability table: assign only if bay type supports typ[f] and k
- Deadlines: end[f,k] ≤ late[f] + tard[f,k]

### Objective(s)
Lexicographic: (1) minimize Σ tard·weights + infeasible capability penalties; (2) minimize Σ ferry + overtime; (3) minimize idle gaps in bays.

### Relaxation opptions
Allow limited deadline overruns with high penalty; allow crew overtime with escalating cost; allow temporary bay swaps for staging.

## 3. Extra

### Learning Connections
- NoOverlap with resource capabilities
- Crew cumulatives as renewable resources
- Multi‑objective scheduling with deadlines

### Industry Relevance
- Regulatory compliance without disrupting schedule
- Efficient hangar/bay utilization
- Reduced ferry costs and crew overtime

### Extensions and Variations
- Add flight schedule coupling (remove aircraft from rotation)
- Stochastic task durations with buffers
- Outsourcing to MRO partners with slot costs

**Advanced Challenges:**
1. Rolling‑horizon rescheduling after AOG events
2. Cross‑base crew sharing with travel time
3. Tooling/parts constraints with lead times

**Related Problems:**
- Job shop with alternative machines
- Project scheduling with resources

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 12 aircraft, A/B checks only, 2 bays
- Intermediate: 48 aircraft, A/B + C checks, 7 bays
- Advanced: 100 aircraft, multiple bases, stochastic durations

**Implementation Hints:**
- Start with bay feasibility via table filters; place heavy checks first, then fill A/B overnights.
- Model crew usage by day buckets; bind intervals to daily slices to respect caps.
- Use lexicographic priorities: deadline then cost; warm‑start with earliest due date ordering.
