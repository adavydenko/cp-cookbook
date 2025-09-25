# Multi‑Round Gift Exchange with Cycle Length ≥3 and History Bans (Hard)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASN-126
- **Difficulty Level**: Hard
- **Learning Objective**: Schedule multi‑round assignments avoiding 2‑cycles, self, and last‑year pairs; cycles must be length ≥3 each round
- **Related Topics**: AllDifferent per round, Cycle Decomposition, Regular over permutations, Soft Constraints
- **Estimated Time**: 100 minutes
- **Taga**: [assignment, cycles, multi-round]

---

## 1. Problem Framing

You are organizing a 3‑round gift exchange for n=12 participants. In each round, every participant gives to exactly one person and receives from exactly one person (a permutation). Constraints: (a) no self, (b) no pair (u→v) that appeared last year, (c) no 2‑cycles inside any round (i.e., avoid u↔v), (d) across rounds, each ordered pair occurs at most once. Optionally preference balance across departments.

### Scenario: Three rounds with history bans

Let rounds r∈{1,2,3}. For each r, permutation σ_r over P={1..12}. History H is a set of banned ordered pairs from last year. Enforce cycle length ≥3 for each σ_r.

### Given Information:

**Data/Parameters Section**
- Participants P={1..12}
- History H⊆P×P (banned ordered pairs)
- Variables σ_r[p]∈P and their inverses inv_r[p]

### Constraints:

**Constraint Categories**
1. AllDifferent(σ_r[1..n]) and AllDifferent(inv_r[1..n]) per round with channeling
2. No self: σ_r[p]≠p
3. History bans: (p,σ_r[p]) ∉ H
4. No 2‑cycles: forbid σ_r[p]=q ∧ σ_r[q]=p for all p<q
5. Across rounds distinctness: for any p,q, the ordered pair (p→q) appears in at most one round

### Task/Objective:

Find permutations σ_1..σ_3 satisfying constraints. Optionally balance department pairs by atMost/atLeast bounds.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Multiple permutations with inter‑round coupling. 2‑cycle eliminations ensure cycles of length ≥3; stronger constraints can enforce lower bounds on cycle lengths via Regular over permutation cycles.

### Variable space
- σ_r[p]∈P, inv_r[p]∈P
- z_{r,p,q} indicators for 2‑cycle forbids (optional)

### Constraints
- Core: AllDifferent per round, channeling, no self, history bans
- No 2‑cycles per round; across rounds (p→q) uniqueness

### Objective(s)
Feasibility; optional minimize cross‑department assignments variance or enforce quotas.

### Relaxation opptions
- Allow one repeated pair across rounds with penalty
- Permit one 2‑cycle in exactly one round with heavy penalty for debugging

## 3. Extra

### Learning Connections
This problem integrates:
- **AllDifferent/channeling**: bijection per round
- **Cycle constraints**: eliminate short cycles
- **Coupling across rounds**: history and uniqueness

### Industry Relevance
Rotational assignments avoid repetition and promote cross‑team interactions.
- **Peer review rotations**
- **Mentor/mentee programs**
- **Secret Santa multi‑event seasons**

### Extensions and Variations
- Enforce cycle length ≥4 via additional constraints
- Add fairness scores and optimize
- Add department graph distance constraints

**Advanced Challenges:**
1. Model cycle length constraints using a Regular over permutation representations
2. Benders‑style decomposition by rounds with cuts for repeated pairs
3. Count solutions per round and maximize inter‑round diversity

**Related Problems:**
- Round‑robin tournaments
- Derangements with structure
- Multi‑period roster rotations

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: single round, no history, only no self
- Intermediate: add no 2‑cycles
- Advanced: three rounds, history bans, and across‑round uniqueness

**Implementation Hints:**
- Channeling σ and inv gives stronger propagation on neighbor constraints.
- Encode no 2‑cycles with pairwise implications or z indicators; for larger n, consider Regular to bound cycle lengths more generally.
- To avoid rotational symmetries, fix σ_1[1] to a specific receiver.

---


