# University Course Allocation with Preferences and Quotas (Intermediate)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASM-070
- **Difficulty Level**: Intermediate
- **Learning Objective**: Allocate students to courses with capacity, prerequisites, and preference scores
- **Related Topics**: AllDifferent, GCC, atMost/atLeast, Table, Soft Constraints, Lexicographic Optimization
- **Estimated Time**: 70 minutes
- **Taga**: [university, allocation, preferences, quotas]

---

## 1. Problem Framing

A university must allocate students to limited‑capacity courses for the next term. Students list ranked preferences; some courses require prerequisites; time‑table clashes must be avoided. Departments impose quotas (min/max seats) for majors and exchange students. Fairness targets limit the number of students who receive none of their top‑k choices. The goal is to assign students to course sections respecting constraints while maximizing preference satisfaction and meeting departmental quotas.

### Scenario: Core + electives across time slots

There are 2,000 students and 120 sections of 40 courses. Sections run in fixed time slots; students must not be scheduled for overlapping slots. Some courses have lab co‑requisites. Quotas: at least 40% of seats in intro CS reserved for first‑year majors; exchange student caps per department.

### Given Information:

**Data/Parameters Section**
- Students S with major maj[s], year yr[s], prerequisite set passed[s]
- Courses C with sections Sec[c], capacities cap[sec], time slot slot[sec]
- Preferences pref[s,sec] (rank scores)
- Prerequisite sets pre[c], co‑req pairs coreq[c,lab]
- Department quotas q_min/q_max by (course, group)

### Constraints:

**Constraint Categories**
1. Capacity: Σ_s x[s,sec] ≤ cap[sec]
2. Clash Avoidance: for each s, at most one section per time slot
3. Eligibility/Table: x[s,sec]=0 if pre[c]⊄passed[s]
4. Co‑req: if x[s,sec(c)] = 1 then also assign one section of coreq[c]
5. Quotas/GCC: seats allocated to group g in course c within [q_min, q_max]

### Task/Objective:

Maximize total preference score; secondary minimize number of students who receive none of their top‑k choices; tertiary balance majors across sections.

## 2. Problem design

### Domain
Bipartite assignment S↔Sec with side constraints on eligibility, time slots, and quotas.

### Variable space
- x[s,sec]∈{0,1} assignment decision
- y[s]∈{0,1} indicator that student s gets any top‑k choice
- z[c,g] counts for quota tracking

### Constraints
- Σ_{sec∈Sec} x[s,sec] ≤ max_load[s] (course load)
- For each s and slot h: Σ_{sec:slot[sec]=h} x[s,sec] ≤ 1
- Eligibility and co‑req constraints as above
- Quota GCC on z[c,g] derived from x

### Objective(s)
Maximize Σ_{s,sec} pref[s,sec]·x[s,sec] + α·Σ_s y[s] − β·imbalance.

### Relaxation opptions
Allow priority overrides for final‑year students; allow small quota deviations with penalties; allow waitlist assignments.

## 3. Extra

### Learning Connections
- GCC for group quotas
- Table constraints for prerequisites and co‑reqs
- Lexicographic preference satisfaction

### Industry Relevance
- Transparent and fair course allocation
- Better student satisfaction and progression
- Efficient section utilization

### Extensions and Variations
- Two‑stage allocation (core then electives)
- Market‑clearing with bidding points
- Stable matching variants with side constraints

**Advanced Challenges:**
1. Time‑table repair after late section changes
2. Instructor load balancing
3. Cross‑listing with de‑duplication of seats

**Related Problems:**
- School choice with priorities
- Residency matching with quotas

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 300 students, 30 sections
- Intermediate: 2,000 students, 120 sections
- Advanced: 6,000 students, 400 sections, complex quotas

**Implementation Hints:**
- Pre‑filter eligibility per student/section; collapse duplicate time slots to speed clash checks.
- Solve core co‑req pairs as joint items or enforce via reified pairs; add GCC per course/group.
- Use lexicographic objective or weighted sum to ensure many students receive a top‑k choice.
