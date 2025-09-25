# Multi‑Skill Field Technician Routing with Appointments (Intermediate)

## Question Metadata
- **Problem Category**: Routing
- **Question Number**: ROU-067
- **Difficulty Level**: Intermediate
- **Learning Objective**: Route and schedule technicians with skills, parts, and appointment windows
- **Related Topics**: Circuit/Path, Time Windows, Skill Matching, Inventory, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [technician, routing, skills, appointments]

---

## 1. Problem Framing

A utility must schedule daily visits for field technicians to perform installations and repairs. Jobs require specific skills (e.g., fiber splicing, HVAC) and sometimes specific parts. Customers have appointment windows (AM/PM or exact times). Technicians have home depots, start/end times, and individual skill sets; vans carry limited parts inventory. The goal is to assign jobs to technicians and sequence routes so windows and skills are respected while minimizing lateness and travel.

### Scenario: Mixed installs and repairs

There are 60 jobs: 30 installs (longer, with parts), 30 repairs (shorter). Ten technicians with distinct skill matrices; three depots. Some high‑priority repairs must be served within 4 hours. Travel times vary by time of day. Parts are restocked at depots; a mid‑day depot stop is allowed.

### Given Information:

**Data/Parameters Section**
- Jobs J with location, service time s[j], window [a[j],b[j]], skill req req[j]⊆Skills, parts need parts[j]
- Techs T with skill[t]⊆Skills, depot dep[t], shift [start[t], end[t]], van capacity Q
- Travel time tt[i,j,tod]; depot restock time
- Priority flags and penalties

### Constraints:

**Constraint Categories**
1. Assignment: each job assigned to at most one tech; tech capacity limited by shift length
2. Time Windows: arrivals within [a[j],b[j]] or penalized; service and travel respected
3. Skill Matching: assign only if req[j]⊆skill[t]
4. Inventory: cumulative parts used along route ≤ Q; optional restock stop resets inventory
5. Priority: high‑priority repairs have tighter lateness penalties or must be scheduled early

### Task/Objective:

Minimize total travel + lateness penalties + missed priority penalties; secondary balance workload across techs.

## 2. Problem design

### Domain
VRPTW with multi‑skill assignment and inventory consumption.

### Variable space
- x[t,i,j]∈{0,1} travel arcs; y[t,j]∈{0,1} job assignment
- t_arr[t,j] arrival; inv[t,j] remaining parts after job j

### Constraints
- Flow per tech with depot start/end; y consistency with arcs
- Time windows and service propagation with travel time
- Skills: y[t,j]=0 if req[j]⊄skill[t]
- Inventory progression: inv decreases by parts[j]; inv ≥ 0; depot visit resets inv to Q

### Objective(s)
Minimize Σ travel + α·Σ lateness + β·miss_priority + γ·imbalance.

### Relaxation opptions
Allow a small number of unserved low‑priority jobs with penalties; allow overtime with cost; allow parts substitution with penalty.

## 3. Extra

### Learning Connections
- VRPTW with skills and inventory
- Appointment windows and priority penalties
- Balanced routing metrics

### Industry Relevance
- Improves on‑time service
- Utilizes specialized skills efficiently
- Controls inventory and travel costs

### Extensions and Variations
- Stochastic job durations and same‑day emergency jobs
- Team jobs requiring two techs
- Skill training sessions within the day

**Advanced Challenges:**
1. Time‑dependent travel with congestion profiles
2. Multi‑day continuity for long installs
3. SLA‑tiered penalties

**Related Problems:**
- Technician routing and scheduling problem (TRSP)
- VRPTW with resources

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 20 jobs, 6 techs, single depot
- Intermediate: 60 jobs, 10 techs, 3 depots
- Advanced: 150 jobs, 20 techs, skills+inventory+teams

**Implementation Hints:**
- Solve assignment on skills first (bipartite feasibility) to prune; then build routes with insertion heuristics and refine with CP.
- Model inventory as a simple cumulative along the route; insert depot restock nodes when needed.
- Use lexicographic objectives: meet priority windows first, then minimize lateness and travel.
