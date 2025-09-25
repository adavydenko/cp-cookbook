# Supply Contract Portfolio Selection with Quotas and Risk (Advanced)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-078
- **Difficulty Level**: Advanced
- **Learning Objective**: Select supplier contracts under category quotas, budget, exclusivity, and risk limits
- **Related Topics**: Reified Constraints, GCC, atMost/atLeast, Table, Soft Constraints, Lexicographic Optimization
- **Estimated Time**: 95 minutes
- **Taga**: [sourcing, contracts, risk, portfolio]

---

## 1. Problem Framing

A manufacturer must choose a portfolio of supplier contracts for the next year across categories (metals, plastics, electronics). Each contract specifies price, volume commitments, delivery lead time, ESG score, and risk class (low/med/high). Policies include category quotas (min/max spend), exclusivity clauses (choosing A forbids B), and diversification caps on high‑risk exposure. Some contracts offer discounts if combined with a logistics bundle. The objective is to maximize value (cost savings and service level) while satisfying constraints and limiting risk concentration.

### Scenario: Annual renewal with diversification targets

There are 120 candidate contracts; total budget is capped. Each category must meet a minimum volume and cannot exceed a spend share. High‑risk suppliers cannot exceed 25% of total volume. A few pairs are mutually exclusive due to IP concerns; others must be bundled to receive discounts. ESG thresholds apply: average ESG ≥ 70.

### Given Information:

**Data/Parameters Section**
- Contracts i∈I with category cat[i], price p[i], volume v[i], risk r[i]∈{L,M,H}, ESG esg[i]
- Budget B; minimum category volumes Vmin[c]; maximum spend shares Smax[c]
- Exclusivity pairs Excl={(i,j)}; bundles Bundles={(S,disc)} offering discount disc if all in set S are chosen
- Risk cap: share of H‑risk volume ≤ 0.25

### Constraints:

**Constraint Categories**
1. Selection: x[i]∈{0,1} choose contract i; Σ p[i]·x[i] ≤ B
2. Category Quotas/GCC: Σ_{i:cat[i]=c} v[i]·x[i] ≥ Vmin[c]; spend share Σ_{i:cat[i]=c} p[i]·x[i] ≤ Smax[c]·Σ_i p[i]·x[i]
3. Exclusivity/Bundles: x[i]+x[j] ≤ 1 for (i,j)∈Excl; for bundle S, y[S] ≤ x[i] ∀i∈S and y[S]≥Σ_i x[i] − |S| + 1
4. Risk Diversification: Σ_{i:r[i]=H} v[i]·x[i] ≤ 0.25·Σ_i v[i]·x[i]
5. ESG Average: (Σ esg[i]·v[i]·x[i]) / (Σ v[i]·x[i]) ≥ 70

### Task/Objective:

Maximize value = Σ value[i]·x[i] + Σ y[S]·disc[S] − penalties for quota deviations (if soft), with lexicographic priority on feasibility of quotas and risk/ESG constraints.

## 2. Problem design

### Domain
Binary selection with ratio and share constraints, exclusivity, and bundle activation variables.

### Variable space
- x[i]∈{0,1} selection; y[S]∈{0,1} bundle activation
- total_spend, total_vol continuous; deviations dev[c]≥0 if quotas softened

### Constraints
- Budget and category constraints as above
- Share/risk/ESG ratios linearized via auxiliary totals and big‑M or by fixing denominator with total_vol
- Bundle activation reified by all‑selected condition

### Objective(s)
Lexicographic: (1) minimize Σ dev[c] and risk/ESG violations (ideally zero); (2) maximize Σ value[i]·x[i] + Σ y[S]·disc[S].

### Relaxation opptions
Allow small violations of category minimums via dev[c] with penalties; allow slight ESG shortfall with high penalty; allow replacing strict spend shares with soft bounds.

## 3. Extra

### Learning Connections
- Reified bundles and exclusivity
- GCC/share constraints across categories
- Ratio constraints for risk/ESG

### Industry Relevance
- Balances cost with resilience and ESG goals
- Avoids over‑exposure to high‑risk suppliers
- Captures real‑world bundling/exclusivity

### Extensions and Variations
- Multi‑period with contract expiries
- Currency and tariff scenario costs
- SLA penalties for long lead‑time risks

**Advanced Challenges:**
1. Chance‑constrained risk exposure
2. Supplier capacity limits with multi‑buyer competition
3. Lead‑time variability and service penalties

**Related Problems:**
- Portfolio selection with side constraints
- Knapsack with conflicts and quotas

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 40 contracts, 3 categories, simple quotas
- Intermediate: 120 contracts, bundles and exclusivity
- Advanced: 300 contracts, multi‑period, stochastic risk

**Implementation Hints:**
- Normalize value[i] from price, lead time, and SLA scores; keep units consistent.
- Linearize ESG and risk shares using auxiliary totals; guard against division by zero with minima on total_vol.
- Apply a two‑phase solve: enforce hard quotas/risk/ESG first, then optimize value with bundle discounts.
