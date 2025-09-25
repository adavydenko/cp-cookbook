# School Bus Driver Assignment with Route Preferences (Basic)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASM-010
- **Difficulty Level**: Basic
- **Learning Objective**: Build a simple assignment with atMost/atLeast and preferences
- **Related Topics**: AllDifferent, atMost/atLeast, Soft Constraints, Symmetry Breaking
- **Estimated Time**: 40 minutes
- **Taga**: [education, transportation, assignment]

---

## 1. Problem Framing

A district must assign 18 drivers to 18 bus routes, considering CDL endorsements, AM/PM split shifts, and driver route preferences.

### Scenario: One-to-one assignment with side constraints

### Given Information:

**[Data/Parameters Section]**
- Drivers D = {d1..d18}; endorsements e[d]
- Routes R = {r1..r18}; requirements req[r]
- Preference score pref[d,r]
- AM/PM split feasibility table

### Constraints:

**[Constraint Categories]**
1. **AllDifferent**: Each route assigned to exactly one driver
2. **atMost/atLeast**: Endorsement coverage
3. **Symmetry Breaking**: Order drivers by index to reduce equivalent assignments

### Task/Objective:

Maximize total preference while respecting feasibility.

## 2. Problem design

### Domain
Bipartite matching with discrete feasibility.

### Variable space
- x[d,r] ∈ {0,1}

### Constraints
- Σ_r x[d,r] ≤ 1; Σ_d x[d,r] = 1
- Table(e[d], req[r]) for endorsement matching
- AM/PM split via table feasibility

### Objective(s)
Maximize Σ pref[d,r]·x[d,r].

### Relaxation opptions
Allow temporary unassigned routes (≤2) with penalty.

## 3. Extra

### Learning Connections
- **AllDifferent** as assignment
- **atMost/atLeast** for coverage
- **Symmetry Breaking** to speed search

### Industry Relevance
- **Service**: On-time transport
- **Fairness**: Respect preferences
- **Safety**: Proper qualifications

### Extensions and Variations
- Part-time drivers
- Multi-day rotation
- Bid-based selection

**Advanced Challenges:**
1. Seniority rules
2. Absenteeism
3. Emergency substitutions

**Related Problems:**
- Crew assignment
- Facility staffing

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools assignment or CP-SAT
- **Alternative**: MiniZinc with GCC
- **Extensions**: Reified soft prefs

**Difficulty Scaling:**
- **Beginner**: 10 drivers/routes
- **Intermediate**: 18 drivers/routes
- **Advanced**: 50 drivers/routes
