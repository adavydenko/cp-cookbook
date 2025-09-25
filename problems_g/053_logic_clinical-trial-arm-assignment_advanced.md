# Clinical Trial Arm Assignment with Eligibility and Balance (Advanced)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-053
- **Difficulty Level**: Advanced
- **Learning Objective**: Assign participants to trial arms with stratification, exclusion criteria, and rolling enrollment
- **Related Topics**: Reified Constraints, Table/Element, GCC, Soft Constraints
- **Estimated Time**: 90 minutes
- **Taga**: [clinical, trials, assignment]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: A randomized clinical trial enrolls participants continuously and must assign them to treatment arms while satisfying inclusion/exclusion criteria, balancing strata (age, sex, comorbidities), and respecting site capacities. Some participants have contraindications to specific arms. The objective is to assign each eligible participant to an arm to maximize balance and compliance.]

### Scenario: Two active arms and one control across sites

[PROBLEM_DETAILED_DESC: Over 12 weeks, 600 participants enroll across 8 sites. Eligibility includes lab thresholds and comorbidity exclusions. Arms A and B are active treatments with different contraindications; C is control. Stratification targets per arm per site maintain similar distributions. Some labs arrive late, requiring provisional holds.]

### Given Information:

**[Data/Parameters Section]**
- Participants P with attributes (age band, sex, comorbidities), site s[p]
- Eligibility predicates elig[p] and contraindication matrix contra[p,arm]
- Arm set A={A,B,C}; site capacities cap[site,arm]
- Stratification targets τ[stratum,arm] with tolerances

### Constraints:

**[Constraint Categories]**
1. **Eligibility/Reified**: assign[p,arm] ≤ elig[p]; assign[p,arm] ≤ ¬contra[p,arm]
2. **Capacity/GCC**: Per site and arm counts within cap; global balances per stratum close to τ
3. **Hold/Precedence**: Participants with pending labs held unassigned until results resolve

### Task/Objective:

[PROBLEM_OBJECTIVE: Maximize assignment of eligible participants while minimizing imbalance from stratification targets and avoiding contraindications; tie-break by site load leveling.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: Discrete assignment with categorical attributes and per-site capacity constraints; rolling enrollment modeled in epochs.]

### Variable space
[PROBLEM_VARIABLES: assign[p,arm]∈{0,1}; hold[p]∈{0,1} for pending labs; count[stratum,arm] integer; deviation[stratum,arm] ≥ 0.]

### Constraints
[PROBLEM_CONSTRAINTS: (i) Σ_arm assign[p,arm] + hold[p] = elig[p] (assign exactly one arm if eligible and not held); (ii) assign[p,arm]=0 when contra[p,arm]=1; (iii) Σ_{p:s[p]=site} assign[p,arm] ≤ cap[site,arm]; (iv) |count[stratum,arm] − τ[stratum,arm]| ≤ deviation[stratum,arm]].

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Maximize Σ_p,arm assign[p,arm] − α·Σ deviation − β·Σ hold[p] with lexicographic priority on feasibility and balance.]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow limited over‑capacity at a site with penalties; allow temporary holds until next epoch; allow soft eligibility via physician override with high penalty.]

## 3. Extra

### Learning Connections

This problem integrates:
- **Reified** eligibility/contra rules
- **GCC** for distribution targets
- **Soft** deviations and holds

### Industry Relevance

[Problem domain] problems are important because:
- **Validity**: Balanced arms improve inference
- **Safety**: Respect contraindications
- **Operations**: Site capacity control

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- Adaptive randomization with response information
- Multi‑arm multi‑stage designs
- Cross‑over periods

**Advanced Challenges:**
1. Missing lab data imputation
2. Mid‑study protocol amendments
3. Differential dropout modeling

**Related Problems:**
- Resident matching
- Fair allocation with quotas

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 200 participants, 3 sites
- **Intermediate**: 600 participants, 8 sites
- **Advanced**: 1500 participants, 15 sites

**Implementation Hints:**
- Encode eligibility/contra as reified constraints driving zero assignments when violated.
- Aggregate counts by stratum and arm; penalize deviations from τ with L1 terms to preserve convexity.
- Use holds for pending labs; release in rolling epochs to re-optimize balances.
- Add mild site-level balancing penalties to avoid overloading a single site.
