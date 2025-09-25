# Student–Project Assignment with Diversity and Prerequisites (Intermediate)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASM-033
- **Difficulty Level**: Intermediate
- **Learning Objective**: Assign students to projects with capacity, prerequisites, and diversity quotas
- **Related Topics**: GCC, atLeast/atMost, Table, Soft Constraints, Symmetry Breaking
- **Estimated Time**: 60 minutes
- **Taga**: [education, assignment, diversity]

---

## 1. Problem Framing

A CS department assigns 120 students to 40 projects supervised by 18 faculty. Projects have capacities, prerequisite course requirements, and target diversity quotas across backgrounds.

### Scenario: Fair assignment maximizing preferences

### Given Information:

**[Data/Parameters Section]**
- Students S with ranked preferences pref[s,p]
- Projects P with capacities cap[p] and required prereqs prereq[p]
- Diversity groups G (e.g., discipline, gender, veteran status) with target shares τ[g]
- Faculty supervision limits sup[f]

### Constraints:

**[Constraint Categories]**
1. **Capacity**: Σ_s x[s,p] ≤ cap[p]
2. **Prerequisites**: table(courses[s], prereq[p]) for eligibility
3. **GCC**: Distribution of selected students per group in each project within tolerance
4. **Faculty Load**: atMost on projects per faculty

### Task/Objective:

Maximize total preference score and fairness; output assignment matrix.

## 2. Problem design

### Domain
Bipartite assignment with side constraints.

### Variable space
- x[s,p] ∈ {0,1}
- y[g,p] counts for diversity tracking

### Constraints
- Each student assigned to ≤1 project
- Eligibility via table
- GCC on per-project/group counts

### Objective(s)
Maximize Σ pref[s,p]·x[s,p] − α·divergence_from_targets − β·unassigned.

### Relaxation opptions
Allow small deviations from diversity targets; allow waitlist with penalty.

## 3. Extra

### Learning Connections
- **GCC** for quotas
- **Table** for prereqs
- **Symmetry Breaking** ordering within same preference ties

### Industry Relevance
- **Fairness** in academic assignments
- **Satisfaction** of preferences
- **Compliance** with quotas

### Extensions and Variations
- Multi-term projects
- Team skill balance requirements
- Cross-department projects

**Advanced Challenges:**
1. Stable matching variant with side constraints
2. Lottery-based tie-breaking fairness
3. Advisor capacity over time

**Related Problems:**
- Resident matching with couples
- Course allocation

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc with GCC
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Lexicographic fairness

**Difficulty Scaling:**
- **Beginner**: 40 students, 12 projects
- **Intermediate**: 120 students, 40 projects
- **Advanced**: 300 students, 100 projects
