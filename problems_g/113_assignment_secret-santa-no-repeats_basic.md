# Secret Santa Matching with No Reciprocals (Basic)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASN-113
- **Difficulty Level**: Basic
- **Learning Objective**: Model a one-to-one matching with excluded pairs, self bans, and no 2-cycles
- **Related Topics**: AllDifferent, Forbidden Pairs, Reified Constraints, Soft Constraints
- **Estimated Time**: 45 minutes
- **Taga**: [secret-santa, matching, alldifferent]

---

## 1. Problem Framing

In a party game, each participant draws the name of exactly one other participant to give a gift to. Some pairs are disallowed (e.g., spouses cannot draw each other). To increase surprise, organizers want to forbid direct reciprocals (no A↔B 2-cycles). You must create a consistent assignment from givers to receivers satisfying these rules, or report infeasibility. This puzzle demonstrates basic assignment modeling with a small but instructive twist.

### Scenario: Eight participants with exclusions

Participants P={A,B,C,D,E,F,G,H}. Banned pairs: (A,B), (B,A), (C,D) (spouses), and self‑assignment is forbidden. Find a permutation σ over P with σ(p)≠p and (p,σ(p))∉Banned, and also no pair {p,q} such that σ(p)=q and σ(q)=p.

### Given Information:

**Data/Parameters Section**
- Set P of size n=8
- Banned set B of ordered pairs
- Decision variables σ[p] ∈ P

### Constraints:

**Constraint Categories**
1. AllDifferent: σ is a permutation of P
2. No Self: σ[p] ≠ p for all p
3. Forbidden Pairs: (p,σ[p]) ∉ B enforced via reified forbids
4. No 2‑cycles: for all unordered {p,q}, not(σ[p]=q ∧ σ[q]=p)

### Task/Objective:

Find any feasible σ. Optionally maximize novelty by maximizing the number of participants assigned outside their last year’s receiver list.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Permutation with additional binary reifications to forbid self, banned pairs, and mutual 2‑cycles; standard AllDifferent handles bijection.

### Variable space
- σ[p] ∈ P (encoded as integers 1..n)
- z_{p,q} ∈ {0,1} for mutual‑pair indicators (optional)

### Constraints
- AllDifferent(σ[1..n])
- σ[p] ≠ p and (p,σ[p]) ∉ B
- No 2‑cycles: for each p<q, z_{p,q} ↔ (σ[p]=q ∧ σ[q]=p); Σ z_{p,q} = 0

### Objective(s)
Feasibility. Optional: maximize Σ novelty[p] where novelty depends on avoiding last‑year receivers (soft constraints).

### Relaxation opptions
- Allow at most one 2‑cycle with small penalty if infeasible due to bans
- Permit one banned pair as soft with high penalty to reveal tight spots

## 3. Extra

### Learning Connections
This problem integrates:
- **AllDifferent**: bijection across participants
- **Reification**: forbid mutual pairs and banned edges
- **Soft constraints**: encode preferences (e.g., novelty)

### Industry Relevance
Small matching problems mirror real allocation tasks: buddy pairings, peer reviews, or round‑robin assignments with exclusions.
- **Fairness**: avoid undesirable pairings
- **Compliance**: implement hard bans
- **Diversity**: encourage new matches

### Extensions and Variations
- Add group constraints (no intra‑department matches)
- Multi‑year history penalties to diversify matches over time
- Secret Santa with gift budget balancing via additional variables

**Advanced Challenges:**
1. Generate a uniformly random feasible permutation (use constraints to reject and resample)
2. Multi‑exchange variant: cycle decomposition with cycle lengths ≥3
3. Enforce reciprocal distance in a social graph

**Related Problems:**
- Stable marriage (with preferences)
- Tournament scheduling (round‑robins)
- Latin permutation puzzles

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: no 2‑cycle ban, only AllDifferent and self bans
- Intermediate: add forbidden pairs
- Advanced: add novelty maximization and history constraints

**Implementation Hints:**
- Use AllDifferent for the core; then add reified constraints for bans.
- No 2‑cycles can be enforced via z_{p,q} indicators or modeled with a regular language on permutation cycles (length≥3) for small n.
- If infeasible, inspect bans that cause Hall violations; relax those with soft penalties.

---


