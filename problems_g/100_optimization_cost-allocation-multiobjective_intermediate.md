# Multi‑Objective Cost Allocation with Budget, Fairness, and Performance (Intermediate)

## Question Metadata
- **Problem Category**: Optimization & Design
- **Question Number**: OPT-100
- **Difficulty Level**: Intermediate
- **Learning Objective**: Allocate costs across departments to fund initiatives under budget, fairness, and performance metrics
- **Related Topics**: Multi‑objective Optimization, Soft Constraints, GCC, Lexicographic
- **Estimated Time**: 70 minutes
- **Taga**: [optimization, cost, multi-objective, fairness]

---

## 1. Problem Framing

A company must allocate a fixed budget to a set of initiatives (security, analytics, growth) while charging departments proportionally. Each initiative delivers performance improvements that benefit different departments unequally. The allocation must satisfy budget, minimum funding thresholds, and fairness criteria across departments (e.g., charges scaled to benefit; deviation from historical shares limited). The goal is to choose initiative funding levels and departmental cost shares to maximize performance and fairness while staying within budget.

### Scenario: Annual planning across 5 departments

Three initiatives with nonlinear performance curves; five departments with differing benefit weights. Budget cap B; minimum funding for security; fairness metric penalizes deviations from historical charge ratios; ROI metric rewards performance per dollar.

### Given Information:

**Data/Parameters Section**
- Initiatives I with funding x[i]≥0 and performance perf[i](x[i]) (piecewise or concave)
- Budget B and min thresholds min[i]
- Departments D with benefit weights w[d,i]; historical charge share h[d]
- Allocation y[d,i] ≥ 0 cost charged to department d for initiative i

### Constraints:

**Constraint Categories**
1. Budget/Initiatives: Σ_i x[i] ≤ B and x[i] ≥ min[i]
2. Charge Consistency: Σ_d y[d,i] = x[i] for all i
3. Fairness (soft/GCC): total charge per department Y[d]=Σ_i y[d,i] close to h[d]·Σ_i x[i]; deviations dev[d] penalized
4. Benefit Proportionality (soft): y[d,i] roughly proportional to w[d,i]·x[i]

### Task/Objective:

Maximize Σ_i perf[i](x[i]) − α·Σ dev[d] − β·Σ proportionality_penalties subject to budget/thresholds.

## 2. Problem design

### Domain
Continuous funding variables with linearized piecewise performance; charge allocation variables; soft fairness constraints.

### Variable space
- x[i] funding; y[d,i] allocation; dev[d]≥0
- Auxiliary variables for piecewise perf[i]

### Constraints
- Budget, thresholds, and charge balancing as above
- Fairness: |Y[d] − h[d]·Σ x| ≤ dev[d]
- Proportionality: |y[d,i] − κ·w[d,i]·x[i]| ≤ slack[d,i] with penalty

### Objective(s)
Maximize performance minus fairness/proportionality penalties.

### Relaxation opptions
Allow budget overshoot with heavy penalty; allow minimum threshold violations at steep cost for feasibility analysis.

## 3. Extra

### Learning Connections
- Multi‑objective trade‑offs modeled via weighted sums or lexicographic priorities
- Piecewise linearization for concave performance curves
- GCC‑style fairness across departments

### Industry Relevance
- Budget planning with fairness and ROI
- Transparent allocation policies
- Supports scenario analysis

### Extensions and Variations
- Add risk constraints (must fund risk‑reducing initiatives)
- Department caps/floors
- Robust allocation against uncertain benefits

**Advanced Challenges:**
1. Pareto frontier generation across α,β settings
2. Lexicographic fairness first, ROI second
3. Nonlinear performance with diminishing returns

**Related Problems:**
- Portfolio optimization with allocation constraints
- Cost sharing mechanisms

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 2 initiatives, linear performance
- Intermediate: 3 initiatives, piecewise concave, 5 departments
- Advanced: 5 initiatives, nonlinear, uncertainty

**Implementation Hints:**
- Linearize perf[i] using breakpoints; maximize sum with standard MILP.
- Encode fairness deviations with absolute value linearization.
- Explore α,β weights to trace the trade‑off curve; optionally solve lexicographically.
