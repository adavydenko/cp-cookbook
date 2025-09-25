# Public Housing Allocation with Priorities, Quotas, and Lottery Ties (Intermediate)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASM-057
- **Difficulty Level**: Intermediate
- **Learning Objective**: Assign households to units with eligibility, quotas, and fairness targets
- **Related Topics**: AllDifferent, GCC, atMost/atLeast, Table, Soft Constraints, Lexicographic Optimization
- **Estimated Time**: 70 minutes
- **Taga**: [housing, allocation, fairness, quotas]

---

## 1. Problem Framing

A city housing authority must assign eligible households to public housing units while honoring eligibility rules, building-level policies, and equity targets across districts. Households present attributes (income band, family size, disability status, homelessness priority, veteran status). Units differ by bedrooms, accessibility features, and location. Policies include minimum occupancy by bedrooms, disability access matching, district quotas for local preference, and caps to avoid concentration of any single demographic group. Ties among equally eligible applicants are broken via a lottery that should preserve fairness objectives.

### Scenario: End-of-quarter placement with mixed stock

There are 320 available units across 5 districts and 1,150 applicant households on the active list. Of the units, 60 are accessible, 90 are two-bedroom, 30 are three-bedroom. District policies require at least 35% of units go to local residents, and no more than 40% of accessible units may be allocated to non-disabled households even if unused demand remains. Households list up to three preferred districts; commuting distance to work/school is available for soft scoring. Some units are reserved for veterans or seniors.

### Given Information:

**Data/Parameters Section**
- Units U with attributes: bedrooms bed[u], accessible acc[u]∈{0,1}, reserved tag[u]∈{none, veteran, senior}, district dist[u]
- Households H with size siz[h], disability dis[h], income band inc[h], priority pri[h], veteran vet[h], senior sen[h], preferred districts Pref[h]
- Eligibility matrix elig[h,u]∈{0,1} (derived from policies and bedroom-size rules)
- District quotas: minQ[d], maxQ[d] as shares or counts; accessible caps shareAccNonDis≤θ
- Scores: commute_cost[h,u] and preference score pref[h,u]

### Constraints:

**Constraint Categories**
1. AllDifferent: Assign at most one household to each unit, and each household to at most one unit
2. Table/Eligibility: x[h,u]≤elig[h,u]; reserved units require matching tag (veteran/senior)
3. Occupancy/Bedrooms: siz[h] must fit bed[u] via minimum occupancy rules (e.g., at least 1 person per bedroom; families sized for 2–3 BR)
4. GCC/Quotas: Σ_{u:dist[u]=d} Σ_h x[h,u] within [minQ[d], maxQ[d]]; accessible: share to non-disabled ≤ θ
5. atMost/atLeast: Diversity caps per building if provided; minimum share to homelessness-priority households

### Task/Objective:

Minimize a lexicographic objective: (1) maximize total priority satisfaction (e.g., serve homelessness and highest need first); (2) minimize equity deviations from district targets and accessible-share constraints; (3) minimize total commute cost and maximize applicant preferences.

## 2. Problem design

### Domain
Bipartite assignment H↔U under side constraints and group distribution targets.

### Variable space
- x[h,u]∈{0,1}: household h assigned to unit u
- y[h]∈{0,1}: household placed at any unit
- dev[d]≥0: district deviation variables; acc_dev≥0: accessible-share deviation

### Constraints
- For each h: Σ_u x[h,u] ≤ 1; for each u: Σ_h x[h,u] ≤ 1
- x[h,u]≤elig[h,u]; if tag[u]=veteran then x[h,u]=0 unless vet[h]=1; similarly for senior
- Bedroom fit enforced via table between siz[h] and bed[u]
- Quotas: Σ_{u:dist[u]=d} Σ_h x[h,u] = target[d] ± dev[d] within bounds; accessible non-disabled share limited by acc_dev
- y[h]=Σ_u x[h,u]

### Objective(s)
Maximize Σ_h w_pri[h]·y[h] − α·Σ_d dev[d] − β·acc_dev − γ·Σ_{h,u} commute_cost[h,u]·x[h,u] + δ·Σ_{h,u} pref[h,u]·x[h,u] with lexicographic tie-breaking in the listed order.

### Relaxation opptions
Allow limited violations of district min/max via dev[d]; allow small accessible-share excess acc_dev with high penalty; allow a small unfilled-unit slack if eligibility prevents exact fills.

## 3. Extra

### Learning Connections
- AllDifferent assignment augmented with group constraints
- GCC for quotas and distribution fairness
- Table constraints for eligibility and bedroom fit

### Industry Relevance
- Ensures equitable access across neighborhoods
- Respects legal eligibility and local preference policies
- Reduces displacement via commute-aware allocations

### Extensions and Variations
- Add building-level dispersion caps for specific groups
- Rolling admission waves with carry-over waitlists
- Couple with future turnover forecasts (multi-period)

**Advanced Challenges:**
1. Two-sided preferences with applicant and authority utilities
2. Randomized tie-breaking consistency with fairness (ex-ante vs ex-post)
3. Strategic behavior (gaming preferences) and robustness

**Related Problems:**
- School seat assignment with priorities
- Resident matching with quotas

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 100 units, 250 households, 3 districts
- Intermediate: 320 units, 1,150 households, 5 districts
- Advanced: 800 units, 3,000 households, 10 districts, multiple reserved tags

**Implementation Hints:**
- Encode quotas as GCC with deviation variables to keep feasibility; solve lexicographically to honor priorities first.
- Precompute eligibility and bedroom fit as a table; prune x[h,u] domains aggressively.
- If runtime is high, cluster units by district/bedrooms and solve hierarchically (district subproblems, then refine).
