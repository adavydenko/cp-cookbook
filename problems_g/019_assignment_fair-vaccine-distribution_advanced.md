# Fair Vaccine Distribution Across Demographic Groups (Advanced)

## Question Metadata
- **Problem Category**: Assignment/Allocation
- **Question Number**: ASM-019
- **Difficulty Level**: Advanced
- **Learning Objective**: Allocate doses with equity targets and travel limits
- **Related Topics**: GCC, atLeast/atMost, Table, Soft Constraints, Lexicographic Optimization
- **Estimated Time**: 90 minutes
- **Taga**: [public-health, vaccines, equity]

---

## 1. Problem Framing

A health department allocates 120,000 doses across 25 clinics and demographic groups (age, race/ethnicity, disability). Each clinic has throughput limits and cold-chain capacity.

### Scenario: Equity-aware dose allocation with access constraints

### Given Information:

**[Data/Parameters Section]**
- Demographic groups G with target shares τ[g]
- Clinics K with capacity cap[k], daily throughput th[k]
- Regional mapping region[k]; max travel distance dist_max for each census tract
- Priority weights w[g]

### Constraints:

**[Constraint Categories]**
1. **Capacity**: Σ_g x[g,k] ≤ cap[k]
2. **GCC**: Σ_k x[g,k] approximates τ[g]·Total with bounds
3. **Access**: Assignments respect travel distance via table of tract→clinic feasibility

### Task/Objective:

Maximize equity (minimize deviation from targets) and minimize travel burden.

## 2. Problem design

### Domain
Dose counts assigned per group to clinics.

### Variable space
- x[g,k] ∈ ℤ≥0
- dev_pos[g], dev_neg[g] ≥ 0: deviation variables

### Constraints
- Σ_k x[g,k] − τ[g]·Total = dev_pos[g] − dev_neg[g]
- Σ_g Σ_k x[g,k] = Total
- Per-clinic capacity and throughput constraints

### Objective(s)
Lexicographic: minimize max_g (dev_pos[g]+dev_neg[g]) then minimize Σ travel_cost[g,k]·x[g,k].

### Relaxation opptions
Allow small over-capacity with penalty; allow rolling allocation over weeks.

## 3. Extra

### Learning Connections
- **GCC** equity targets
- **Lexicographic** optimization for fairness
- **Table** access feasibility

### Industry Relevance
- **Equity**: Fair access across communities
- **Throughput**: Efficient clinic utilization
- **Compliance**: Meet policy targets

### Extensions and Variations
- Second-dose scheduling coupling
- Mobile pop-up clinics
- Cold-chain constraints by vaccine type

**Advanced Challenges:**
1. Robust targets under uncertain population counts
2. Vaccine type compatibility (age, contraindications)
3. Priority phases over time

**Related Problems:**
- Hospital bed allocation
- School seat assignment

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc with GCC and lexicographic objectives
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Scenario-based robustness

**Difficulty Scaling:**
- **Beginner**: 20,000 doses, 10 clinics
- **Intermediate**: 60,000 doses, 15 clinics
- **Advanced**: 120,000 doses, 25 clinics
