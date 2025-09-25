# ICU Bed Allocation with Transfer Minimization (Intermediate)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASM-009
- **Difficulty Level**: Intermediate
- **Learning Objective**: Model patient-to-bed assignment with priorities and fairness
- **Related Topics**: AllDifferent, GCC, atMost/atLeast, Soft Constraints, Reified
- **Estimated Time**: 60 minutes
- **Taga**: [healthcare, ICU, assignment, fairness]

---

## 1. Problem Framing

A regional hospital must assign 34 incoming patients to 28 ICU beds and 10 step-down beds. Patients have acuity levels, isolation needs, and specialty requirements.

### Scenario: Prioritized assignment under capacity limits

### Given Information:

**[Data/Parameters Section]**
- Patients P = {p1..p34}; acuity a[p] ∈ {1..5}; isolation iso[p] ∈ {0,1}
- Beds B_ICU = {i1..i28}, B_SD = {s1..s10}; capabilities cap[b]
- Priorities prio[p]
- Cohorting rules: isolate patients not mixed with non-isolate in same bay

### Constraints:

**[Constraint Categories]**
1. **AllDifferent**: Each bed assigned to at most one patient
2. **atMost/atLeast**: Isolation quotas per bay; specialty counts
3. **GCC**: Distribution of acuity by ward

### Task/Objective:

Minimize transfer penalties and prioritize high-priority patients; secondary balance acuity across wards.

## 2. Problem design

### Domain
Bipartite assignment with side constraints.

### Variable space
- x[p,b] ∈ {0,1}
- y[p] ∈ {0,1}: admitted vs deferred

### Constraints
- Σ_b x[p,b] = y[p] for all p
- Bed capacity: Σ_p x[p,b] ≤ 1
- Compatibility: table(a[p], cap[b]) and isolation rules reified
- GCC across wards for acuity distribution

### Objective(s)
Maximize Σ prio[p]·y[p] − α·transfers − β·acuity_imbalance.

### Relaxation opptions
Allow temporary overflow to step-down with penalty; allow defer up to 3 low-priority patients.

## 3. Extra

### Learning Connections
- **AllDifferent/GCC**: Core assignment
- **Reified**: Isolation compatibility
- **Soft Constraints**: Balance and transfers

### Industry Relevance
- **Outcomes**: Right level of care
- **Efficiency**: Reduce unnecessary transfers
- **Equity**: Fair access

### Extensions and Variations
- Nurse workload integration
- Surge capacity beds
- Inter-hospital transfers

**Advanced Challenges:**
1. Multi-objective scheduling + assignment
2. Cohort outbreak scenarios
3. Rolling admissions

**Related Problems:**
- Resident matching
- OR scheduling

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc with table and GCC
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Equity via lexicographic objectives

**Difficulty Scaling:**
- **Beginner**: 15 patients, 20 beds
- **Intermediate**: 34 patients, 38 beds
- **Advanced**: 80 patients, 70 beds
