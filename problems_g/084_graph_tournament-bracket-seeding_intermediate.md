# Single-Elimination Tournament Bracket Seeding with Constraints (Intermediate)

## Question Metadata
- **Problem Category**: Graph/Scheduling
- **Question Number**: GRP-084
- **Difficulty Level**: Intermediate
- **Learning Objective**: Construct a seeded bracket respecting separation, regionalization, and fairness constraints
- **Related Topics**: Graph Partitioning, Precedence, atMost/atLeast, Soft Constraints, Symmetry Breaking
- **Estimated Time**: 70 minutes
- **Taga**: [tournament, bracket, seeding, scheduling]

---

## 1. Problem Framing

Creating a single-elimination bracket involves placing teams in a binary tree so that early-round matchups reflect seed strengths and policy constraints: avoid same-conference meetings early, respect geography/region pods, keep rematches apart, and balance travel. Additionally, TV preferences may require certain marquee seeds to be on opposite halves. The challenge is to assign teams to bracket slots that satisfy constraints and maximize a fairness/marketability objective.

### Scenario: 32-team championship with regions

Thirty-two teams with seeds 1–8 in four regions. Constraints: same-conference teams cannot meet before the regional final; rematches from regular season should be avoided until at least round 3; top two overall seeds must be on opposite halves; host teams should be placed in their home region if possible. Travel costs per team-region given.

### Given Information:

**Data/Parameters Section**
- Teams T with seed s[t] (1 best), conference conf[t], home region home[t]
- Regions R; bracket slots S partitioned into regional subtrees
- Travel cost cost[t,region]; rematch matrix rem[t,u]∈{0,1}
- TV preferences: list of marquee teams M that should be separated by halves/quarters

### Constraints:

**Constraint Categories**
1. Seed Placement: 1–8 seeds per region placed with standard pairing (1 vs 8, 4 vs 5, 2 vs 7, 3 vs 6) or a small allowed perturbation
2. Conference Separation: teams with conf[t]=conf[u] must not meet before regional final (implies slot distance in bracket)
3. Rematch Avoidance: if rem[t,u]=1, they must be in distinct quarters (round ≥ 3)
4. TV/Marquee Separation: marquee teams in distinct halves (and possibly distinct quarters)
5. Geography Preference (soft): teams prefer home[t] region; penalize travel cost if not

### Task/Objective:

Minimize weighted sum of conference violations, rematch proximity, travel cost, and TV separation violations, subject to seed rules.

## 2. Problem design

### Domain
Assignment of teams to bracket slots arranged in four regional subtrees, respecting distance in the tree for separation rules.

### Variable space
- x[t,s]∈{0,1}: team t assigned to slot s
- region[s] mapping; round_distance(s1,s2) precomputed
- viol_conf, viol_tv, viol_rem ≥ 0

### Constraints
- Each slot has exactly one team; each team assigned to one slot
- Seed pairing: enforce canonical pair pattern per region or limited swaps via atMost/atLeast
- Conference separation: if x[t,s1] and x[u,s2] with conf equal, require round_distance(s1,s2) ≥ 2 (soft → viol_conf)
- Rematch separation: rem[t,u]=1 ⇒ round_distance(s1,s2) ≥ 2 (soft → viol_rem)
- TV separation: marquee teams in distinct halves (soft → viol_tv)

### Objective(s)
Minimize α·Σ viol_conf + β·Σ viol_rem + γ·Σ_t cost[t,region(slot(t))] + δ·Σ viol_tv.

### Relaxation opptions
Allow limited seed pairing perturbations to resolve conflicts; permit small numbers of early rematches with high penalty.

## 3. Extra

### Learning Connections
- Tree distance constraints for matchup stages
- Soft global constraints for fairness and policy
- Symmetry breaking by fixing overall #1 seed in top slot

### Industry Relevance
- Transparent, policy-compliant brackets
- Balanced travel and compelling matchups
- Automatable selection committee support

### Extensions and Variations
- Double-elimination with winners/losers brackets
- Play-in games for lowest seeds
- TV windowing and venue availability constraints

**Advanced Challenges:**
1. Dynamic re-bracketing after upsets (what-if)
2. Multi-year fairness (avoid repeat regions)
3. Venue/TV slot co-optimization

**Related Problems:**
- Timetabling with soft constraints
- Graph partitioning by distance

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 16 teams, no conference constraints
- Intermediate: 32 teams, conferences and rematch rules
- Advanced: 64 teams, TV and venue constraints

**Implementation Hints:**
- Precompute round distances between slots in the bracket tree; encode separation as atLeast distance constraints.
- Start by fixing top seeds per region; assign remaining seeds greedily, then refine with CP to reduce violations.
- Use symmetry breaking: lock the #1 overall seed at the top slot and mirror pairs to reduce search.
