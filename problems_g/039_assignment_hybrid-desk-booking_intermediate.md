# Hybrid Workplace Desk Booking with Team Cohesion (Intermediate)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASM-039
- **Difficulty Level**: Intermediate
- **Learning Objective**: Assign employees to desks over a horizon with proximity, equity, and capacity constraints
- **Related Topics**: AllDifferent, GCC, atMost/atLeast, Table, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [hybrid-work, assignment, office, fairness]

---

## 1. Problem Framing

Post‑pandemic, many companies operate hoteling systems where employees reserve desks on the days they come in. Facilities teams must allocate limited desks while keeping teams co‑located for collaboration, respecting accessibility needs, and ensuring fair in‑office opportunities. This problem models a weekly assignment of employees to desks that balances team cohesion (desks near each other), accessibility (height‑adjustable, quiet zones), and individual preferences (days in office), while satisfying seat capacities and neighborhood occupancy limits.

### Scenario: A 5‑day horizon with fluctuating demand

There are 180 employees across 6 teams, with declared in‑office days (some flexible). The office floor has 140 hot desks, 20 quiet‑zone desks, and 10 accessible desks. Neighborhoods are mapped to teams’ collaboration zones. Fire code and comfort policies limit occupancy per neighborhood and cap total density. Employees prefer to sit near their teammates on days with scheduled sprints or design reviews; some cross‑functional meetings require mixing teams in common areas.

### Given Information:

**[Data/Parameters Section]**
- Employees E, Teams T, Days D={Mon..Fri}
- Desks S partitioned into neighborhoods N with capacity cap[n] and categories cat[s] ∈ {hot, quiet, accessible}
- Employee requirements req[e] (e.g., accessible), preferences pref[e,d,n]
- Team co‑location events coloc[t,d] indicating higher value of proximity
- Distance matrix dist[s,s′] on the floor plan

### Constraints:

**[Constraint Categories]**
1. **AllDifferent per day**: An employee uses at most one desk per day; a desk hosts at most one employee per day
2. **Capacity/GCC**: Per‑neighborhood occupancy ≤ cap[n]; ensure minimum seats for each team per coloc[t,d]
3. **Compatibility/Table**: req[e] must match desk category cat[s]

### Task/Objective:

Maximize total satisfaction combining proximity within teams on coloc days, preference adherence, and fairness of desk allocations across employees and teams.

## 2. Problem design

### Domain
Multi‑day assignment with spatial proximity costs and group quotas.

### Variable space
- x[e,s,d] ∈ {0,1}
- y[t,n,d] counts of team t in neighborhood n on day d

### Constraints
- For each e,d: Σ_s x[e,s,d] ≤ 1; for each s,d: Σ_e x[e,s,d] ≤ 1
- GCC per neighborhood/day: Σ_{e∈E} x[e,s∈n,d] ≤ cap[n]
- Compatibility: x[e,s,d] = 0 if req[e] incompatible with cat[s]
- Team quotas on coloc days: Σ_{s∈zones(t)} Σ_{e∈team t} x[e,s,d] ≥ minTeam[t,d]

### Objective(s)
Maximize Σ pref[e,d,zone(s)]·x[e,s,d] + α·team_proximity_gain − β·inequity_penalty, where proximity is measured via pairwise distances dist[s,s′] among seated teammates.

### Relaxation opptions
Allow limited over‑capacity in neighborhoods with penalties; allow soft satisfaction of coloc quotas.

## 3. Extra

### Learning Connections
- **AllDifferent/GCC** foundational assignment and capacity modeling
- **Table** for compatibility
- **Soft Constraints** to capture fairness and preferences

### Industry Relevance
- **Collaboration**: Better co‑location on critical days
- **Accessibility**: Right seats for needs
- **Fairness**: Equitable in‑office opportunities

### Extensions and Variations
- Multi‑floor buildings with inter‑floor travel costs
- Meeting room coupling
- Rolling‑horizon reassignments with last‑minute changes

**Advanced Challenges:**
1. Seniority and bidding rules
2. Noise spillover constraints
3. Desk sanitization buffers between consecutive uses

**Related Problems:**
- Nurse/crew rostering with locations
- Student seat assignment

## 4. Implementation Notes

**Implementation Hints:**
- Start by satisfying per‑day AllDifferent and neighborhood capacities; then add team coloc quotas as soft constraints to find an initial feasible plan.
- Compute team proximity using a precomputed distance matrix aggregated over pairs of seated teammates; consider limiting pairs to nearest neighbors to keep costs tractable.
- Add fairness as a rolling count of in‑office days per employee over the week, penalizing deviations from targets; this stabilizes allocations across days.
- Use lexicographic optimization: meet accessibility and capacity first, then maximize proximity preferences, then minimize inequity.

**Difficulty Scaling:**
- **Beginner**: 60 employees, 3 teams, 80 desks
- **Intermediate**: 180 employees, 6 teams, 170 desks
- **Advanced**: 400 employees, 10 teams, 350 desks


