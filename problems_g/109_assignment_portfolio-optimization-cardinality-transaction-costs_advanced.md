# Portfolio Optimization with Cardinality and Transaction Costs (Advanced)

## Question Metadata
- **Problem Category**: Assignment & Resource Allocation
- **Question Number**: ASN-109
- **Difficulty Level**: Advanced
- **Learning Objective**: Model a cardinality- and cost-aware portfolio rebalance balancing return, risk, and turnover
- **Related Topics**: Mixed-Integer Optimization, Piecewise Linear Approximation, Reified Constraints, Soft Constraints, Lexicographic Optimization
- **Estimated Time**: 90 minutes
- **Taga**: [portfolio, cardinality, transaction-costs, turnover, risk]

---

## 1. Problem Framing

A small fund is rebalancing its portfolio at quarter-end under real-world frictions. Zero-commission trading largely eliminated explicit broker fees, yet effective costs persist via bid–ask spreads, market impact, and fixed operational overheads per traded asset. Portfolio managers also limit the number of active positions (cardinality) to reduce monitoring complexity and compliance overhead. In 2024–2025, many mandates additionally control turnover to limit taxes and tracking error. You are asked to choose positions and trade sizes to maximize expected net performance while honoring risk, liquidity, and governance constraints.

### Scenario: Quarterly rebalance with position limit

You manage a long-only portfolio from a baseline allocation. You may hold cash. Opening or closing a position triggers a fixed operational cost; all trades incur proportional costs. A hard limit caps the number of active names. You also limit single-name exposure and the overall risk budget. Objectives may be configured as a single weighted objective or a lexicographic hierarchy (e.g., meet minimum return, then minimize costs and turnover).

### Given Information:

**Data/Parameters Section**
- Assets I = {AAPL, MSFT, TLT, EEM, GLD, XLE, XLV, CASH}
- Baseline weights base[i] = {0.20, 0.20, 0.15, 0.10, 0.10, 0.10, 0.10, 0.05}
- Expected monthly excess returns μ[i] (bps): {35, 32, 8, 28, 12, 18, 16, 3}
- Max weights u[i]: {0.40, 0.40, 0.35, 0.25, 0.25, 0.25, 0.25, 0.20}
- Min active weight l[i] if selected (except CASH): 0.03
- Risk budget (proxy): sector/factor budget or variance cap R_max = 0.012 (per month)
- Cardinality K_max = 5 active non-cash assets
- Fixed cost f[i] (bps of NAV): {8, 8, 6, 10, 6, 7, 7, 0}
- Proportional cost c[i] (bps of traded notional): {6, 6, 3, 9, 3, 5, 5, 0}

### Constraints:

**Constraint Categories**
1. Budget & Box: Σ_i x[i] = 1; 0 ≤ x[i] ≤ u[i]
2. Activation & Minimum Lots: x[i] ≥ l[i]·y[i] and x[i] ≤ u[i]·y[i] for non-cash; y[CASH] fixed to 1
3. Cardinality: Σ_{i∈I\{CASH}} y[i] ≤ K_max (atMost)
4. Turnover definition: b[i] − s[i] = x[i] − base[i]; b[i], s[i] ≥ 0; turnover = Σ_i (b[i] + s[i])
5. Trading indicator: b[i] + s[i] ≤ M·z[i]; z[i] ∈ {0,1} (reified trading)
6. Transaction costs: cost[i] ≥ f[i]·z[i] + c[i]·(b[i] + s[i])
7. Risk budget: Risk(x) ≤ R_max. Choose: variance xᵀΣx (quadratic) or piecewise-linear factor risk budget Σ_k w_k·|F_k·x| ≤ B

### Task/Objective:

Maximize net performance: Σ_i μ[i]·x[i] − λ·Risk(x) − α·Σ_i cost[i] − β·turnover, optionally lexicographic (meet target return first, then minimize costs/turnover).

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Mixed-integer portfolio selection with cardinality and fixed/proportional costs; convex (quadratic or piecewise-linear) risk; optional lexicographic multi-objective.

### Variable space
- x[i] ∈ [0, u[i]]: post-trade weights
- y[i] ∈ {0,1}: active position indicator
- z[i] ∈ {0,1}: trade activity indicator
- b[i], s[i] ≥ 0: buy/sell turnover components
- cost[i] ≥ 0: transaction cost per asset
- Risk proxy variables depending on chosen model (e.g., factor exposures)

### Constraints
- Budget, bounds, activation, and cardinality as above
- Turnover linking b, s to changes from baseline
- Trading indicator reification for fixed costs
- Risk budget using either xᵀΣx ≤ R_max or |F·x| approximated by piecewise-linear segments (Element/Table)
- Optional sector/group caps via GlobalCardinality or atMost per sector

### Objective(s)
Maximize Σ μ[i]·x[i] − λ·Risk − α·Σ cost[i] − β·Σ(b[i]+s[i]). For lexicographic: (1) achieve Σ μ[i]·x[i] ≥ R_target; (2) minimize costs + turnover; (3) minimize deviation from baseline.

### Relaxation opptions
- Soften cardinality: Σ y[i] ≤ K_max + κ with penalty ρ·κ
- Replace fixed costs by smoothed convex surrogate for a feasibility-first phase
- Use risk-budget linear proxy in place of variance for a pure MILP formulation

## 3. Extra

### Learning Connections
This problem integrates:
- **Cardinality/atMost**: modeling position limits with binary activation
- **Reified constraints**: fixed trade cost activation via z[i]
- **Piecewise linearization**: absolute exposures, cost surrogates, or CVaR

### Industry Relevance
Portfolio construction must balance return, risk, and implementability. Cardinality, turnover, and costs materially affect realized performance and are central to mandates, particularly for SMAs and factor portfolios.
- **Compliance & governance**: position count limits and minimum lots
- **Implementation shortfall**: explicit and implicit transaction costs
- **Risk control**: variance/factor budgets, tracking error

### Extensions and Variations
- CVaR or downside risk instead of variance (linearizable via scenarios)
- Tax-aware rebalancing with wash-sale windows and realized gain controls
- Integer lots by shares outstanding and price (Knapsack-style)

**Advanced Challenges:**
1. Two-period rebalance with forecast decay and inventory risk
2. Robust optimization: uncertainty sets for μ and Σ with worst-case objective
3. Sector and ESG score constraints using GCC and Element lookups

**Related Problems:**
- Sparse regression/LASSO analogs (L₀/L₁ trade-offs)
- Facility location with setup costs (fixed-charge models)
- 0–1 knapsack and set selection under budgets

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: remove fixed costs and cardinality (pure convex/linear model)
- Intermediate: add cardinality and min-lot activation; linear risk proxy
- Advanced: CVaR/factor risk, taxes, and multi-period turnover penalties

**Implementation Hints:**
- Model cardinality with y and big‑M: x[i] ≤ u[i]·y[i], x[i] ≥ l[i]·y[i]. Calibrate M to u[i] for tightness.
- Encode turnover using b−s=x−base with b,s≥0; use z to trigger fixed costs with b+s ≤ M·z.
- For variance risk in MILP, start with a linear factor-risk budget; add quadratic refinement if available.
- Use lexicographic optimization: first enforce return ≥ R_target, then minimize total costs/turnover; or scalarize with tuned weights.
- Warm‑start with a greedy heuristic (select top μ[i]/cost[i] subject to caps) to guide the solver.

---


