# Hat-Check Derangement with Group Bans (Basic)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASN-121
- **Difficulty Level**: Basic
- **Learning Objective**: Model derangements (no fixed points) with AllDifferent and group-based forbidden pairs
- **Related Topics**: AllDifferent, Forbidden Pairs, atMost/atLeast, Soft Constraints
- **Estimated Time**: 45 minutes
- **Taga**: [derangement, assignment, puzzle]

---

## 1. Problem Framing

At a party, guests check their hats. The attendant returns hats randomly—but to make it fun, no one may receive their own hat. Additionally, guests came as couples, and organizers prefer that no one receives their partner’s hat either. Given these rules, construct an assignment from guests to hats that is a derangement with group bans, or report infeasibility for certain group structures.

### Scenario: Eight guests with couple bans

Guests P={A,B,C,D,E,F,G,H}, hats H identified by the same labels. Couples: (A,B), (C,D), (E,F), (G,H). Each guest p must receive exactly one hat σ[p], with σ[p]≠p and σ[p] not equal to their partner’s label. The goal is a feasible assignment; optionally encourage diversity by avoiding same-initial matches.

### Given Information:

**Data/Parameters Section**
- Participants P, hats H (|P|=|H|=8)
- Couples Cpl = {(A,B),(C,D),(E,F),(G,H)}
- Decision variables σ[p] ∈ H

### Constraints:

**Constraint Categories**
1. AllDifferent: {σ[p]|p∈P} are all distinct
2. No self: σ[p] ≠ p for all p
3. Couple bans: for each (u,v)∈Cpl, σ[u]≠v and σ[v]≠u
4. Optional pattern bans: forbid σ[p] from a small disfavored set if desired (soft)

### Task/Objective:

Find a feasible derangement with couple bans. Optionally maximize a novelty score (e.g., avoid same initial letter) or minimize the number of soft ban violations if feasibility is tight.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Finite assignment with permutation structure and additional exclusions; feasibility suffices for the base puzzle.

### Variable space
- σ[p] ∈ {A..H}
- z[p,h] ∈ {0,1} indicators for σ[p]=h (optional)

### Constraints
- AllDifferent(σ[P])
- σ[p]≠p and σ[u]≠v for banned (u,v)
- Optional soft set: Σ_{h∈Disfav[p]} [σ[p]=h] minimized

### Objective(s)
Feasibility; optional minimize Σ soft indicators to prefer diverse assignments.

### Relaxation opptions
- Allow at most one couple ban violation with a high penalty if infeasible
- Merge small couples to one meta-group and re-expand after solving to test sensitivity

## 3. Extra

### Learning Connections
This problem integrates:
- **AllDifferent**: core permutation structure
- **Forbidden pairs**: encode exclusions cleanly via reified inequalities
- **Soft constraints**: preferences without breaking feasibility

### Industry Relevance
Derangement-style constraints appear in rotation schedules, randomization, and anonymized assignments.
- **Rotations**: avoid self-assignments
- **Anonymity**: break identity links
- **Fairness**: avoid sensitive pairings

### Extensions and Variations
- Larger n with groups of size >2 (family bans)
- Multi-year history bans (avoid last year’s hat) with soft penalties
- Randomized selection under constraints (sample uniformly among feasible derangements)

**Advanced Challenges:**
1. Count all feasible derangements under bans
2. Add distributional parity across groups (balanced receiving of partner’s group)
3. Generate instances that have exactly k solutions

**Related Problems:**
- Secret Santa matchings
- Latin permutations with forbidden symbols
- Roommate assignment with exclusions

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: no couple bans, pure derangement
- Intermediate: add couple bans
- Advanced: add multi-year history and soft penalties

**Implementation Hints:**
- Use AllDifferent on σ; implement bans as simple disequalities.
- If modeling with indicators z[p,h], constrain Σ_h z[p,h]=1 and Σ_p z[p,h]=1; then zero out z[p,p] and z[u,v] for couples.
- If infeasible, examine Hall subsets (rows vs columns) to identify tight structures.

---


