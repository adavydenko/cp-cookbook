# Cryptarithmetic Puzzle Generation with Uniqueness and Theming (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-093
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate a cryptarithm (alphametic) with a unique digit assignment and target difficulty
- **Related Topics**: AllDifferent, Reified Arithmetic, Soft Constraints, Symmetry Breaking
- **Estimated Time**: 70 minutes
- **Taga**: [cryptarithm, alphametic, puzzle-generation, uniqueness]

---

## 1. Problem Framing

Cryptarithmetic puzzles replace letters with digits so that an arithmetic equation holds. Good alphametics have a unique solution, thematic words, and reasonable deduction paths (no brute-force only). We aim to generate a sum or product equation over words subject to base‑10 constraints, with a unique mapping from letters to digits, leading zeros forbidden, and a difficulty score reflecting forced carries and cross‑word interactions.

### Scenario: SEND + MORE = MONEY style, themed word list

Given a dictionary of candidate words grouped by theme, construct one or more addends and a result word such that the resulting alphametic is uniquely solvable. Prefer reuse of popular patterns (two- or three‑addend sums) and visible carry structures.

### Given Information:

**Data/Parameters Section**
- Word lists W by theme; base B=10
- Variables d[L]∈{0..9} per letter L; AllDifferent across letters in use
- Equation form: Σ_i word_i = result (or variants with products)
- Leading letters must map to nonzero digits
- Difficulty model diff(equation) estimating deduction difficulty

### Constraints:

**Constraint Categories**
1. AllDifferent: all used letters map to distinct digits 0..9
2. Arithmetic: column‑wise addition with carries; reified constraints enforce sums per position
3. No Leading Zeros: leading syllables (most significant) must be nonzero
4. Uniqueness: exactly one assignment satisfies all constraints

### Task/Objective:

Select words and equation structure so that there is a single solution, on‑theme wording, and difficulty near target; minimize number of distinct letters to increase solvability, or maximize if targeting advanced solvers.

## 2. Problem design

### Domain
Integer assignment to letters with column‑wise arithmetic and carry variables; search over candidate word tuples.

### Variable space
- d[L] for each letter; carry c[k] per column
- Word selection vars sel[w] if generating from a dictionary
- Difficulty score d_score

### Constraints
- Column equations: for each column k, Σ letters at k + carry_in = digit(result_k) + 10·carry_out
- Leading letter nonzero; AllDifferent(d[L])
- Uniqueness via second‑solution exclusion (Σ |d−d*| ≥ 1)

### Objective(s)
Lexicographic: (1) uniqueness; (2) |d_score − target| small; (3) theme adherence score high; (4) minimize/limit number of used letters.

### Relaxation opptions
Allow near‑unique (two solutions) with small penalty then add constraints (extra word or fixed letter) to force uniqueness.

## 3. Extra

### Learning Connections
- Reified carries enable column‑wise propagation
- AllDifferent for digit assignment
- Uniqueness via exclusion cuts

### Industry Relevance
- Automated puzzle content
- Difficulty calibration for casual/educational apps
- Thematic branding in word choices

### Extensions and Variations
- Multiplication cryptarithms (alphamultiplication)
- Non‑decimal bases
- Multiple equations sharing letters

**Advanced Challenges:**
1. Minimal alphametics (each letter necessary)
2. Multiple‑word carries creating forced chains
3. Symmetry‑broken generation to avoid isomorphic renamings

**Related Problems:**
- Sudoku with arithmetic cages
- Kakuro with letter labels

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: two‑addend sums, ≤8 distinct letters
- Intermediate: three‑addend sums, 9–10 letters
- Advanced: products or two‑equation systems, 10–12 letters

**Implementation Hints:**
- Precompute candidate themed word tuples; filter by distinct letter count ≤10.
- Encode column sums with carry variables; use AllDifferent to prune early.
- Solve once; add exclusion cut; if second solution exists, add a gentle constraint (fix letter, change word) to achieve uniqueness.
