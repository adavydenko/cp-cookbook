# Kakurasu with Row/Column Weight Targets and Uniqueness (Hard)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-119
- **Difficulty Level**: Hard
- **Learning Objective**: Model Kakurasu with cell selection, weighted sums, and uniqueness enforcement
- **Related Topics**: Reified Sums, Uniqueness via Hitting Constraints, Soft Constraints
- **Estimated Time**: 90 minutes
- **Taga**: [kakurasu, puzzle, logic, weights]

---

## 1. Problem Framing

Kakurasu is a grid puzzle where you choose cells to blacken so that row and column sums of cell indices match given targets. In an n×n grid, row r has weights 1..n left‑to‑right; column c has weights 1..n top‑to‑bottom. The sum of weights of black cells in each row/column must equal the target for that row/column. This model encodes a 7×7 instance and also adds uniqueness constraints to ensure a single solution.

### Scenario: 7×7 target grid with uniqueness requirement

Given row targets R[1..7] and column targets C[1..7], select binary variables x[r,c] to mark black cells. To enforce uniqueness, add cuts that eliminate alternative solutions (e.g., lexicographic minimum, or solution blocking clause) after finding one; or embed a sufficient uniqueness pattern.

### Given Information:

**Data/Parameters Section**
- Size n=7
- Row targets R = {8, 12, 10, 14, 7, 15, 11}
- Column targets C = {6, 13, 9, 16, 8, 10, 15}
- Binary variables x[r,c]∈{0,1}

### Constraints:

**Constraint Categories**
1. Row sums: Σ_{c=1..n} c·x[r,c] = R[r] for each r
2. Column sums: Σ_{r=1..n} r·x[r,c] = C[c] for each c
3. Uniqueness: optional lexicographic minimality on the flattened x, or solution‑blocking if a second solution exists

### Task/Objective:

Find a solution (unique if possible). Optionally minimize or maximize a simple secondary aesthetic (e.g., number of black cells) once feasibility is achieved.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Binary matrix with linear weighted sum constraints; uniqueness can be enforced post‑hoc by checking for alternates and adding blocking constraints.

### Variable space
- x[r,c] ∈ {0,1}

### Constraints
- Weighted sums per row and column; optionally symmetry breaking by fixing x[1,1]=1 if consistent with targets

### Objective(s)
Feasibility first; optional tie‑break by minimizing Σ x[r,c] or enforcing a center‑heavy pattern.

### Relaxation opptions
- Allow ±1 tolerance on some targets to generate near‑miss puzzles
- Add penalties to steer toward unique solutions when strict uniqueness is hard

## 3. Extra

### Learning Connections
This problem integrates:
- **Weighted sums**: linear constraints over binaries
- **Uniqueness**: augment model to avoid multiple solutions
- **Puzzle design**: choose R and C to induce interesting patterns

### Industry Relevance
Weighted selection is common in subset design, budget allocation, and feature selection where uniqueness or identifiability matters.
- **Subset selection**: achieve target metrics
- **Explainability**: uniqueness aids interpretability
- **Generation**: design instances with specific properties

### Extensions and Variations
- Larger boards (n=10–12)
- Diagonal weight variants
- Randomized target generation followed by uniqueness testing

**Advanced Challenges:**
1. Add parity or shape constraints (e.g., connectedness) via additional variables
2. Full generator: iteratively propose R,C and block non‑unique instances
3. Analyze sensitivity of uniqueness to small perturbations in targets

**Related Problems:**
- Kakuro and KenKen
- Subset sum and combinational design
- Binary matrix design with row/column metrics

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 5×5 without uniqueness
- Intermediate: 7×7 with lexicographic tie‑break
- Advanced: generator with blocking constraints for uniqueness

**Implementation Hints:**
- Implement weighted row/column sums directly; use vectorized constraints if available.
- For uniqueness, after one solution, add a blocking clause Σ (x≠x*) ≥ 1 and resolve.
- Use simple symmetry breaking (e.g., prefer top‑left black) to reduce multiplicity before blocking.

---


