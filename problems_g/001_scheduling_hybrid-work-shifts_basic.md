# Hybrid Workplace Shift Scheduling (Basic)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-001
- **Difficulty Level**: Basic
- **Learning Objective**: Model shift scheduling with demand, skills, and rest rules
- **Related Topics**: Constraint Satisfaction, Cumulative, AllDifferent, Soft Constraints
- **Estimated Time**: 45 minutes
- **Taga**: [scheduling, workforce, hybrid, pandemic, fairness]

---

## 1. Problem Framing

A mid-size firm operates a hybrid workplace post-pandemic and must create a one-week schedule balancing in-office and remote shifts. Each day has office seat limits for safety and team-specific coverage targets. Employees have skills, individual availability, and preferences (e.g., remote on Fridays).

### Scenario: Hybrid team coverage with limited office capacity

HR needs a feasible weekly roster for 12 employees across 7 days with morning/evening shifts, ensuring minimum coverage by skill and social distancing seat caps.

### Given Information:

**[Data/Parameters Section]**
- Employees E = {e1..e12}, skills: frontend/backend/data
- Days D = {Mon..Sun}, shifts S = {AM, PM}
- Office seats per day: cap[d] ∈ {6..8}
- Required on-site per shift by skill: req[d,s,k]
- Availability avail[e,d,s] ∈ {0,1}
- Preferences pref[e,d,s] ∈ {remote, onsite, none}

### Constraints:

**[Constraint Categories]**
1. **Coverage**: For all d,s,k, on-site employees with skill k ≥ req[d,s,k]
2. **Capacity**: For all d, total on-site ≤ cap[d] (cumulative/noOverlap on seats)
3. **Workload & Rest**: Each employee ≤ 1 shift/day; min 12h rest between AM→PM across days

### Task/Objective:

Minimize preference violations and balance workload while meeting all hard constraints.

## 2. Problem design

### Domain
Employees, days, shifts, skills; binary assignment and modality decisions.

### Variable space
- $x_{e,d,s} \in \{0,1\}$: employee $e$ works shift $s$ on day $d$
- $y_{e,d,s} \in \{0,1\}$: employee $e$ is on-site ($1$) vs remote ($0$) if working
- $z_e \in \mathbb{Z}$: total number of shifts assigned to employee $e$

### Constraints
- For all e,d: Σ_s x[e,d,s] ≤ 1
- For all d,s,k: Σ_{e∈skill(k)} y[e,d,s] ≥ req[d,s,k]
- For all d: Σ_{e,s} y[e,d,s] ≤ cap[d]
- Rest: forbid AM(d) and AM(d+1) with PM(d) adjacency using noOverlap on intervals

### Objective(s)
Minimize Σ pref_penalty[e,d,s](y) + α·max_load_dev(z) with lexicographic fairness, then total preference penalty.

### Relaxation opptions
Allow limited understaffing with penalty; allow exceeding seat cap by 1 with large penalty.

## 3. Extra

### Learning Connections
This problem integrates:
- **Cumulative**: Office seat capacity per day
- **AllDifferent/NoOverlap**: One shift per day and rest windows
- **Soft Constraints**: Preferences and fairness penalties

### Industry Relevance
Scheduling problems are important because:
- **Workforce well-being**: Balanced shifts reduce burnout
- **Compliance**: Adheres to safety limits
- **Productivity**: Ensures coverage by skill

### Extensions and Variations
- Rolling horizon over 4 weeks
- Skill upskilling with training slots
- Team-specific co-location days

**Advanced Challenges:**
1. **Multi-site seats**: Split cap across floors
2. **Equity**: Enforce GCC targets for on-site days per employee
3. **Uncertainty**: Robust coverage with absence scenarios

**Related Problems:**
- Nurse rostering
- Classroom timetabling

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: CP-SAT/OR-Tools
- **Alternative**: MiniZinc with cumulative/noOverlap
- **Extensions**: Soft constraints via penalty variables

**Difficulty Scaling:**
- **Beginner**: 8 employees, 5 days, 1 shift
- **Intermediate**: 12 employees, 7 days, 2 shifts
- **Advanced**: 25 employees, multiple skills and floors
