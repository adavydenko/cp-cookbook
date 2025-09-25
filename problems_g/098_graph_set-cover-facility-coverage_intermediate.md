# Facility Coverage as Set Cover with Equity and Budget (Intermediate)

## Question Metadata
- **Problem Category**: Packing & Covering
- **Question Number**: PAC-098
- **Difficulty Level**: Intermediate
- **Learning Objective**: Select facilities to cover demand points under budget and equity constraints
- **Related Topics**: Set Cover, GCC, Soft Constraints, Multi-objective
- **Estimated Time**: 70 minutes
- **Taga**: [set-cover, facility, coverage, equity]

---

## 1. Problem Framing

Given candidate facility locations and demand points with coverage radii, choose a subset of facilities to open so that all (or most) demand points are covered while meeting a budget. Add equity constraints: ensure each district achieves a minimum coverage fraction. The objective is to maximize covered demand with minimal cost and equitable distribution.

### Scenario: Public Wi‑Fi hotspots

A city plans public Wi‑Fi hotspots. Each candidate site covers nearby blocks within 200 m. Budget allows up to B sites. Districts require at least τ coverage fraction. Sites have different costs and throughputs; overlapping coverage is allowed but diminishing returns should be discouraged.

### Given Information:

**Data/Parameters Section**
- Demand points D with weight w[d] and district dist[d]
- Candidate sites L with cost c[l] and coverage sets N(l)⊂D
- Budget B; district targets τ[dist]

### Constraints:

**Constraint Categories**
1. Budget: Σ_l c[l]·y[l] ≤ B
2. Coverage: for each d, covered[d] ≤ Σ_{l: d∈N(l)} y[l]
3. Equity/GCC: Σ_{d:dist[d]=g} w[d]·covered[d] ≥ τ[g]·Σ_{d:dist[d]=g} w[d]
4. Diminishing returns (soft): penalize multiple coverage overlaps in the same district

### Task/Objective:

Maximize Σ_d w[d]·covered[d] − α·overlap_penalty − β·Σ_l c[l]·y[l], subject to constraints.

## 2. Problem design

### Domain
Binary site selection with induced coverage indicators and equity constraints.

### Variable space
- y[l]∈{0,1} open site l
- covered[d]∈{0,1} demand point covered (or in [0,1] fractional)
- overlap[g] proxy for redundant coverage in district g

### Constraints
- Budget and coverage as above; link covered[d] ≤ Σ y[l]
- Equity per district via GCC on covered counts
- Overlap proxy: Σ_{l covering d} y[l] − covered[d] contributes to penalty

### Objective(s)
Maximize coverage minus cost and overlap penalties, with equity satisfied (hard) or penalized if infeasible.

### Relaxation opptions
Allow small equity shortfalls with high penalties; allow budget exceedance by ε with very high penalty for robustness tests.

## 3. Extra

### Learning Connections
- Classic set cover with fairness
- GCC for per‑group coverage
- Soft penalties for redundancy

### Industry Relevance
- Equitable infrastructure planning
- Budget‑constrained public services
- Transparent, auditable decisions

### Extensions and Variations
- Multi‑period rollout with discounting
- Capacity‑limited sites (set cover + flow)
- Reserve a fraction for underserved areas explicitly

**Advanced Challenges:**
1. Lexicographic fairness before efficiency
2. Robust coverage under uncertain demand
3. Joint location and routing for maintenance crews

**Related Problems:**
- Max‑coverage
- P‑median with coverage constraints

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 100 points, 40 candidates, 3 districts
- Intermediate: 500 points, 120 candidates, 6 districts
- Advanced: 2,000 points, 400 candidates, multi‑period

**Implementation Hints:**
- Build coverage incidence matrix; use binary covered[d] with big‑M linking to y[l].
- Encode equity with district‑wise weighted sums; tune α,β to trade off efficiency vs cost vs redundancy.
- Warm‑start with greedy max‑coverage by district quotas, then refine with CP/SAT.
