# Boardgame Night Seat Swap without Neighbors Repeat (Basic)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASN-123
- **Difficulty Level**: Basic
- **Learning Objective**: Assign players to seats over two rounds avoiding neighbor repeats and honoring simple preferences
- **Related Topics**: AllDifferent, NoOverlap, Table/Element, Soft Constraints
- **Estimated Time**: 45 minutes
- **Taga**: [assignment, seating, puzzle]

---

## 1. Problem Framing

At boardgame night, 8 players sit around a round table for two games. For round 2, the organizer wants a new seating assignment such that no player sits next to someone they were adjacent to in round 1. Some players also prefer not to sit at specific numbered seats (e.g., near the door). Model and compute a round‑2 seating that satisfies these constraints.

### Scenario: Two rounds, circular adjacency

Players P={1..8}. Round‑1 seating is fixed as s1[1..8] around a circle (indices mod 8). Round‑2 seating is a permutation s2[1..8]. Neighbors are adjacent indices mod 8. Avoid repeats of neighbor pairs from round 1; avoid dispreferred seats where specified.

### Given Information:

**Data/Parameters Section**
- Players P={1..8}; seats S={1..8}
- Round‑1 permutation s1
- Preference bans B[p]⊆S (optional)
- Variables s2[i] ∈ P; inverse inv[p] seat index of player p

### Constraints:

**Constraint Categories**
1. AllDifferent(s2[1..8]) and AllDifferent(inv[1..8]), with channeling between them
2. Neighbor no‑repeat: for each i, {s2[i], s2[i+1]} ≠ {s1[i], s1[i+1]} as unordered pairs
3. Seat bans: inv[p] ∉ B[p]

### Task/Objective:

Find any feasible round‑2 arrangement; optionally optimize soft preferences like keeping pairs near but not adjacent.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Permutation with circular adjacency constraints; pairwise inequality over unordered neighbor sets; channeling ensures consistency between seat and player views.

### Variable space
- s2[i] ∈ P for i=1..8
- inv[p] ∈ S with inv and s2 channeling
- u[i] ∈ {0,1} violation flags (optional)

### Constraints
- AllDifferent(s2) and channeling to inv
- For each i, disallow unordered pair equality with prior neighbor pair
- Seat bans via inv[p]∉B[p]

### Objective(s)
Feasibility; optional minimize Σ u[i] if allowing soft neighbor carryover in edge cases.

### Relaxation opptions
- Allow one repeated neighbor pair with penalty
- Rotate whole table equivalently (fix one player at seat 1 to break symmetry)

## 3. Extra

### Learning Connections
This problem integrates:
- **AllDifferent + channeling**: two model views
- **Pairwise forbids**: unordered adjacency constraints
- **Symmetry breaking**: fix a reference player/seat

### Industry Relevance
Round‑based assignments with “no immediate repeats” appear in peer reviews, speed networking, and workshop rotations.
- **Exposure maximization**: rotate neighbors
- **Constraints**: avoid undesired seatings
- **Fairness**: balance preferences across rounds

### Extensions and Variations
- Three or more rounds with no repeat neighbors across all rounds
- Distance‑2 neighbor forbids (second‑order)
- Soft preferences for seat groups (window vs door)

**Advanced Challenges:**
1. Model unordered pair forbids compactly using canonical mapping
2. Add pair attraction/repulsion scores and optimize total utility
3. Ensure rotational symmetry handling to avoid equivalent solutions

**Related Problems:**
- Tournament round‑robin shuffling
- Classroom seating rotations
- Assignment with local adjacency constraints

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: ignore seat bans, just avoid neighbor repeats
- Intermediate: add seat bans and symmetry breaking
- Advanced: multi‑round with distance‑2 neighbor forbids

**Implementation Hints:**
- Channeling improves propagation; fix s2[1] to a chosen player to break rotational symmetry.
- Encode unordered pair inequality by mapping {a,b} to an ordered canonical tuple (min,max) and compare.
- If necessary, add Table of forbidden (s2[i], s2[i+1]) pairs derived from round‑1 neighbors.

---


