# Privacy-Budgeted Analytics Scheduling with Composition Constraints (Advanced)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-043
- **Difficulty Level**: Advanced
- **Learning Objective**: Allocate differential privacy budgets across queries with composition and release schedules
- **Related Topics**: Reified Constraints, Table/Element, Regular (release cadence), Soft Constraints, Lexicographic Optimization
- **Estimated Time**: 90 minutes
- **Taga**: [privacy, differential-privacy, analytics, governance]

---

## 1. Problem Framing

Organizations increasingly publish metrics computed under differential privacy (DP) to protect individuals while enabling insights. Each released statistic consumes part of a finite privacy budget (ε,δ) per dataset, and repeated queries compose over time. Some metrics depend on overlapping user cohorts, further tightening effective budgets due to group privacy. Compliance policies specify maximum daily and weekly budgets, release cadences (e.g., daily active users at 09:00), and mandatory holdbacks for audits. This problem asks you to select which of 80 candidate queries to release over a week and when, while deciding per‑query noise scales, so that overall privacy constraints are respected and utility is maximized.

### Scenario: Weekly release planning across three datasets

Three datasets (mobile, web, ads) have separate budgets but share partially overlapping cohorts. Candidate queries include counts, sums, and quantiles with different sensitivities. Some metrics are mission‑critical and must be released daily; others are optional. Post‑processing (e.g., ratio of two noisy counts) does not consume extra budget but may reduce utility if the components are too noisy. A governance board requires a minimum audit reserve of ε_audit per dataset and limits daily spikes in ε consumption.

### Given Information:

**[Data/Parameters Section]**
- Datasets D={mobile, web, ads}; base weekly budgets (ε_d, δ_d)
- Candidate queries Q with dataset dq, sensitivity sens[q], type (count/sum/quantile), and utility weight w[q]
- Overlap groups G mapping queries to user cohorts; composition tightening factors comp[g]
- Mandatory cadence cad[q] ∈ {daily, 3×/week, optional}
- Time slots T across 7 days with designated release windows

### Constraints:

**[Constraint Categories]**
1. **Budget/Composition**: Σ ε[q,t] per dataset and group must respect daily and weekly limits minus audit reserve; ε[q,t] depends on chosen noise scale via element(table)
2. **Cadence/Regular**: Queries with cadence must follow specified patterns (e.g., daily at slot t=09:00) using a regular constraint over the week
3. **Reified Selection**: y[q,t]=1 ⇒ allocate ε[q,t]>0 and schedule release; optional queries may be dropped

### Task/Objective:

Maximize total utility Σ w[q]·util(noise_scale[q,t]) subject to privacy constraints, prioritizing mandatory metrics and spreading releases to avoid bursty consumption.

## 2. Problem design

### Domain
Binary selection and scheduling with discrete noise scale choices linked to ε via sensitivity.

### Variable space
- y[q,t] ∈ {0,1}: release query q at time t
- scale[q,t] from a discrete set mapping to ε via element( scale → ε )
- ε_used[d,day], ε_used_group[g,day]

### Constraints
- Dataset/day and dataset/week budgets including audit reserve
- Group composition: Σ_{q∈g,t in day} ε[q,t] ≤ comp[g]·limit
- Cadence: regular patterns over T per q with cad[q]
- Optional consistency rules for ratios: if numerator/denominator selected, enforce time alignment

### Objective(s)
Lexicographic: (1) satisfy all mandatory cadences; (2) maximize utility; (3) minimize peak ε usage per day and variance across days.

### Relaxation opptions
Allow minor cadence gaps with penalties; allow borrowing from next week’s budget with interest; allow publishing smoothed aggregates to boost utility at same ε.

## 3. Extra

### Learning Connections
- **Reified** coupling of selection and budget use
- **Table/Element** mappings for ε vs noise scale
- **Regular** cadence enforcement

### Industry Relevance
- **Trust**: Strong privacy guarantees
- **Continuity**: Predictable release schedules
- **Value**: High‑utility analytics despite DP noise

### Extensions and Variations
- Per‑region DP budgets and data residency constraints
- Advanced composition (RDP/zCDP) approximations
- Multi‑team competing priorities with fairness

**Advanced Challenges:**
1. Unknown overlaps — robust budgeting under uncertainty
2. Post‑processing consistency constraints (e.g., monotone totals)
3. Continuous scale optimization

**Related Problems:**
- Experiment budget allocation
- Feature rollout with quotas

## 4. Implementation Notes

**Implementation Hints:**
- Discretize noise scales and map to ε budgets via an element table; precompute per‑query costs to allow fast reasoning.
- Track ε consumption at daily and weekly horizons; include cohort‑overlap groups that tighten effective budgets.
- Enforce cadences using a regular constraint over a 7‑day slot string; ensure numerator/denominator pairs publish simultaneously for ratios.
- Optimize lexicographically: first satisfy mandatory cadences, then maximize utility, then smooth daily ε to avoid spikes.

**Difficulty Scaling:**
- **Beginner**: 20 queries, 1 dataset
- **Intermediate**: 80 queries, 3 datasets
- **Advanced**: 150 queries, 5 datasets
