# Mastermind Codebreaker with Peg Feedback (Basic)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-111
- **Difficulty Level**: Basic
- **Learning Objective**: Encode Mastermind feedback (black/white pegs) via reified equalities and global cardinality
- **Related Topics**: Reified Constraints, GlobalCardinality (GCC), Element/Table, Soft Constraints
- **Estimated Time**: 50 minutes
- **Taga**: [mastermind, puzzle, logic, gcc]

---

## 1. Problem Framing

Mastermind is a code-breaking game: a hidden code of length L over C colors must be guessed from feedback. For each guess you receive the number of exact matches (black pegs) and color-only matches (white pegs), with white pegs counting colors that are present but misplaced and not double-counted. You are asked to model a small instance that can generate or validate a unique hidden code consistent with several guess/feedback pairs, then discuss how to scale up and detect ambiguity (multiple solutions).

### Scenario: Length‑4, 6 colors, three past guesses

Code length L=4 over colors {1..6}. You have three past guesses and their feedback:
- g1 = [1,2,3,4] → (black=1, white=1)
- g2 = [1,1,5,5] → (black=0, white=2)
- g3 = [6,6,2,2] → (black=1, white=0)
The goal is to find a hidden code h[1..4] consistent with all feedback, or prove there are multiple/zero solutions.

### Given Information:

**Data/Parameters Section**
- Length L=4, colors C={1..6}
- Guesses G={g1,g2,g3} with arrays g[g,1..L]
- Feedback arrays b[g] (black pegs), w[g] (white pegs)

### Constraints:

**Constraint Categories**
1. Exact matches: for each g and position p, eq[g,p] ↔ (h[p] = g[g,p]); Σ_p eq[g,p] = b[g]
2. Color counts: let cntH[c] be occurrences of color c in h, cntG[g,c] in guess g; enforce cntH via GCC on h; whiteAux[g,c] = min(cntH[c], cntG[g,c]); w[g] = Σ_c whiteAux[g,c] − b[g]
3. Domains: h[p] ∈ {1..6}; eq[g,p] ∈ {0,1}; cnt/aux nonnegative integers

### Task/Objective:

Find a code h consistent with feedback. Optionally maximize uniqueness by penalizing alternative solutions or add a soft preference for diverse colors.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Finite-domain logic with reified equalities and global cardinality; piecewise relationships via min() can be linearized with Element or Table.

### Variable space
- h[p] ∈ {1..6} for p=1..4
- eq[g,p] ∈ {0,1} for each guess g and position p
- cntH[c] ≥ 0 occurrences of color c
- whiteAux[g,c] ≥ 0

### Constraints
- GCC(h[1..4], cntH[1..6]) to count colors in the hidden code
- For each g: Σ_p eq[g,p] = b[g], eq[g,p] ↔ (h[p]=g[g,p])
- For each g,c: whiteAux[g,c] = min(cntH[c], cntG[g,c]) via Element/Table; w[g] = Σ_c whiteAux[g,c] − b[g]

### Objective(s)
Feasibility primary. Optional objective: maximize Σ_c [cntH[c]>0] to encourage diverse codes (use reification), or minimize deviation from a prior distribution.

### Relaxation opptions
- Allow ±1 tolerance on white pegs as soft constraints with penalties for noisy feedback
- Add “no three identical colors” if multiple solutions persist and uniqueness is desired

## 3. Extra

### Learning Connections
This problem integrates:
- **Reified**: peg equality indicators per position
- **GlobalCardinality**: color counts with consistent white peg computation
- **Element/Table**: implement min() over discrete counts

### Industry Relevance
Code/feedback modeling appears in reconciliation, test oracle design, and diagnostics, where observations constrain hidden states.
- **Diagnostics**: infer hidden states from aggregate counts
- **Testing**: oracle construction from partial results
- **Security games**: model attacker/defender information

### Extensions and Variations
- Longer codes (L up to 6–8), larger color sets
- Require unique solution; otherwise enumerate all solutions
- Add banned colors or position bans to reflect side knowledge

**Advanced Challenges:**
1. Design guesses that minimize solution set size (puzzle generation)
2. Robust to noisy/mistyped feedback via soft penalties
3. Multi-round interactive strategy selection

**Related Problems:**
- Wordle strategy (letter counts vs positions)
- Cryptarithmetic with digit counts
- Latin square colorings

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 1–2 guesses, L=3, C=4
- Intermediate: L=5, C=6, ensure uniqueness
- Advanced: puzzle generation (select guesses) with uniqueness constraint

**Implementation Hints:**
- Implement GCC once; reuse for each guess’s white peg calculation via min(cntH, cntG).
- Use reified equality for black pegs; ensure white = sum(mins) − black to avoid double counting.
- If Table feels simpler, precompute per-guess color counts and map (cntH) → white using a small Table.

---


