# Release Train Planning with Feature Gating and Compliance (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-048
- **Difficulty Level**: Intermediate
- **Learning Objective**: Select and schedule features across release trains with dependencies, flags, and compliance checks
- **Related Topics**: Reified Constraints, Table/Element, Precedence, Regular (cadence), Soft Constraints
- **Estimated Time**: 65 minutes
- **Taga**: [software, release, flags, compliance]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: Product organizations ship on fixed release trains while gating risky features behind flags. Some features require backend and mobile changes in different trains; others require legal/privacy reviews or security approvals. The goal is to choose features per train/platform, enforce prerequisites and approvals, and sequence gate‑on stages to maximize value under capacity and compliance.]

### Scenario: Six trains across web, iOS, Android

[PROBLEM_DETAILED_DESC: There are 40 candidate features with value, effort by team, and cross‑platform coupling. Releases occur every two weeks for 12 weeks (6 trains). Each feature has dependencies (APIs before apps), required approvals (privacy/security), and a rollout plan with flag states (internal→beta→GA). Team capacities per train bound total effort; some trains are blocked by holidays. Compliance mandates privacy disclosures for certain features.]

### Given Information:

**[Data/Parameters Section]**
- Features F with value v[f], effort eff[f,team], precedence deps (f′→f)
- Trains T={1..6}, platforms P={web,iOS,Android}; capacity cap[team,t]
- Approvals A={privacy,security,legal} with durations/windows; flag states G={internal,beta,GA}
- Compliance mapping comp[f]

### Constraints:

**[Constraint Categories]**
1. **Precedence/Reified**: deps satisfied before scheduling f; approvals required if comp[f]=1
2. **Capacity**: Σ_f eff[f,team] over train t ≤ cap[team,t]
3. **Regular/Cadence**: internal→beta→GA across trains; GA requires required platforms

### Task/Objective:

[PROBLEM_OBJECTIVE: Maximize delivered value by the end of train 6 while minimizing late dependencies, over‑capacity, and compliance violations.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: Discrete time trains; platform assignments; approval timelines and rollout states.] 

### Variable space
[PROBLEM_VARIABLES: y[f,t,p]∈{0,1} feature f coded for platform p in train t; a[f,aType,t]∈{0,1} approval completion; g[f,state,t]∈{0,1} rollout state achieved by train t.]

### Constraints
[PROBLEM_CONSTRAINTS: (i) If y[f,t,*]=1 then ∀(f′→f) ∃ t′≤t with y[f′,t′,*]=1; (ii) Σ_f eff[f,team]·y[f,t,*] ≤ cap[team,t]; (iii) internal ≤ beta ≤ GA over trains; GA allowed only if approvals complete when comp[f]=1 and required platforms are shipped.]

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Maximize Σ v[f]·g[f,GA,6] − α·lateDeps − β·overCap − γ·complianceSlacks with lexicographic priority on delivered value.]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow slipping low‑value features to a parking lot; single‑platform GA when multi‑platform infeasible; expedited approvals with penalties.]

## 3. Extra

### Learning Connections

This problem integrates:
- **Reified** approvals and gating
- **Regular** progression of rollout states
- **Capacity** limits across trains and teams

### Industry Relevance

[Problem domain] problems are important because:
- **Predictability**: Reliable trains
- **Safety**: Gated risky features
- **Compliance**: Proper approvals

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- Canary cohorts with phased percentages
- Cross‑region privacy requirements
- Emergency hotfix preemption

**Advanced Challenges:**
1. Dependencies across platforms with differing cadences
2. Shadow traffic and experiment coupling
3. Value decay for delayed features

**Related Problems:**
- Portfolio planning
- Project scheduling with approvals

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 15 features, 3 trains
- **Intermediate**: 40 features, 6 trains
- **Advanced**: 80 features, 8 trains, multiple teams

**Implementation Hints:**
- Topologically sort features and allocate earliest feasible trains; then enforce team capacities and adjust.
- Couple approvals to features with reified variables only when comp[f]=1; ensure durations fit earlier trains.
- Encode rollout progression as a regular pattern; tie GA to completion on required platforms.
- Penalize late dependencies to encourage early API work that unblocks apps. 