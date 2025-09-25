# Wordle Hard‑Mode Strategy and Instance Generation (Advanced)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-090
- **Difficulty Level**: Advanced
- **Learning Objective**: Optimize hard‑mode guessing strategies and generate tough instances with uniqueness-like properties
- **Related Topics**: Reified Constraints, Sequence/Regular, Information Gain, Soft Constraints, Minimax
- **Estimated Time**: 95 minutes
- **Taga**: [wordle, strategy, puzzle-generation, hard-mode]

---

## 1. Problem Framing

In Wordle hard mode, each guess must respect previously revealed greens/yellows (position and inclusion constraints). Given a 5‑letter answer list A and a larger guess list G, we want to (a) compute an optimal or near‑optimal strategy for the first k guesses that minimizes worst‑case remaining candidates (minimax) or maximizes expected information, and (b) generate “tough” daily instances (answers) that resist naive strategies while remaining fairly distinguishable (avoid ambiguous endgames). The challenge is to encode feedback consistency, hard‑mode legality across guess sequences, and an optimization objective over the space of feedback patterns.

### Scenario: Two‑step opener optimization and daily pick filtering

Find an optimal pair of opening guesses (g1,g2) from G that minimizes the worst‑case size of the consistent candidate set after two rounds for any secret in A. Then, among answers in A, select those with high hardness score against the chosen opener but with bounded expected resolution by round 5 under your policy.

### Given Information:

**Data/Parameters Section**
- Answer dictionary A (e.g., 2,315 words), guess dictionary G (≥A)
- Feedback operator f(g, a) → pattern in {G,Y,–}^5
- Hard‑mode legality: each guess must include all greens in position and include known yellow letters not in those positions
- k (rounds for opener optimization, e.g., k=2), total rounds limit R=6
- Hardness measure H(a | policy) (e.g., expected or worst‑case round to solve, tie‑breaks)

### Constraints:

**Constraint Categories**
1. Feedback Consistency: candidate set after t guesses is C_t = {a∈A | ∀i≤t, f(g_i, a) = p_i}
2. Hard‑Mode Legality: for each t>1, g_t must be consistent with all previous feedback p_1..p_{t−1}
3. Opener Optimization: choose (g1..g_k) to minimize max_{a∈A} |C_k(a)| (minimax) or minimize E_a |C_k(a)|
4. Daily Instance Filtering (soft): select answers a with large H(a | policy) but bounded expected rounds ≤ 5; avoid answers with many anagrams/near‑anagrams that cause ambiguity

### Task/Objective:

Compute near‑optimal openers and select a slate of daily answers maximizing hardness/diversity while ensuring fairness (solvable in ≤5 rounds by policy) and avoiding duplicated letter traps beyond a threshold.

## 2. Problem design

### Domain
Finite dictionaries with deterministic feedback; sequence decision variables for guesses, reified legality constraints, and set‑size/entropy objectives.

### Variable space
- Decision guesses g_1..g_k ∈ G
- For each answer a and round t, consistency bool cons[a,t] and candidate size s_t(a)
- Daily pick z[a]∈{0,1}

### Constraints
- cons[a,1]=1 for all a; update: cons[a,t]=cons[a,t−1] ∧ [f(g_t,a)=p_t(a)] where p_t(a) is feedback vs a
- Hard‑mode: g_t must satisfy all positional/inclusion constraints implied by p_1..p_{t−1} (reified letter‑position constraints)
- Candidate counts: s_t(a)=Σ_{b∈A} cons_b_t(a) where cons_b_t(a) indicates b consistent under patterns from playing against a
- Opener objective uses s_k(a) or entropy H_k(a)=Σ_pattern p(pattern|a)·log term if using probabilistic model
- Daily pick: Σ_a z[a]=M (size of calendar), with bounds on hardness and ambiguity metrics

### Objective(s)
- Opener stage: minimize max_a s_k(a) (minimax) or minimize Σ_a s_k(a) (expected) or maximize entropy gain
- Daily pick stage: maximize Σ_a z[a]·(λ·H(a) − μ·ambig(a) + ν·theme[a]) subject to fairness constraints

### Relaxation opptions
Allow approximate legality (e.g., ignore duplicate‑letter subtleties) in a first pass; allow sampling subsets of A for tractability; use soft penalties for slight fairness breaches.

## 3. Extra

### Learning Connections
- Reified sequence constraints for hard‑mode legality
- Minimax vs expected information objectives
- Instance selection with fairness and diversity constraints

### Industry Relevance
- Automated policy design for word puzzles
- Daily puzzle curation balancing difficulty and fun
- A/B testing of openers and calendars

### Extensions and Variations
- Multi‑letter frequency priors; position‑specific entropy
- Adaptive policies after k openers (decision trees)
- Multi‑language dictionaries and letter distributions

**Advanced Challenges:**
1. Exact minimax opener over full A×G with pruning
2. Uniqueness‑like endgame: force single candidate after round k
3. Adversarial answer selection vs a fixed policy

**Related Problems:**
- Mastermind strategy optimization
- Diagnostic test design (information gain)

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: A small (≤500), G=A, k=1
- Intermediate: full A, k=2, expected objective
- Advanced: full A, k=2–3, minimax with pruning and calendar selection

**Implementation Hints:**
- Precompute feedback matrix F[g,a] for all g∈G,a∈A; represent patterns as base‑3 integers for speed.
- Enforce hard‑mode via letter‑position masks accumulated round by round; handle duplicates carefully (exact counts per letter and positional bans).
- For minimax, branch and bound over g_1..g_k using pattern partitions sizes as lower bounds; cache partitions for reuse.
