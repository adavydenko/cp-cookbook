# Crossword Grid and Fill Generation with Symmetry and Uniqueness (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-102
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate an American-style crossword grid and fill with rotational symmetry, connectivity, and unique fill
- **Related Topics**: Reified Constraints, Regular (dictionary), Connectivity, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [crossword, puzzle-generation, symmetry, uniqueness]

---

## 1. Problem Framing

American-style crosswords require 180° rotational symmetry of blocks, all letters placed on connected white cells, no two-letter words, and a valid fill from a dictionary. Good construction aims for unique fills, low block count, and theme entries placed symmetrically. The task is to decide block pattern and place words to achieve a unique fill with minimal blocks and target aesthetics.

### Scenario: 15×15 weekday crossword with three themers

Place three theme entries (lengths 11, 11, 13) symmetrically. Enforce 180° block symmetry, full connectivity, no isolated sections, and avoidance of two-letter entries. Prefer high average word score (based on letter distribution) and minimize crosswordese.

### Given Information:

**Data/Parameters Section**
- Grid size 15×15; variables cell[r,c]∈{#,A..Z}
- Theme entries with fixed rows/cols and orientations (or flexible within symmetric constraints)
- Dictionary D; word scoring function score(w)
- Minimum word length 3; black cell '#'

### Constraints:

**Constraint Categories**
1. Rotational Symmetry: cell[r,c] is '#' iff cell[16−r,16−c] is '#'
2. Connectivity: all white cells form a single connected component
3. Fill Validity: each across/down slot matches a dictionary word (regular constraint) and length ≥ 3
4. Themer Placement: theme words placed in symmetric slots

### Task/Objective:

Minimize number of blocks and maximize Σ score(words) while ensuring unique fill (single solution) and compliance with theme placements.

## 2. Problem design

### Domain
Binary block decisions plus letter assignments constrained by slot patterns and dictionary membership.

### Variable space
- block[r,c]∈{0,1}; letter[r,c]∈Σ for white cells
- slot variables for across/down words with index sets

### Constraints
- Symmetry on block; derive white cells
- Extract across/down slots and apply regular constraints from D (trie/automaton)
- Connectivity on white cells via flow or spanning tree
- Uniqueness: solve once; add exclusion on at least one slot word; re-solve to check infeasibility

### Objective(s)
Lexicographic: (1) uniqueness; (2) minimize blocks; (3) maximize fill quality Σ score; (4) enforce theme placement.

### Relaxation opptions
Allow two distinct fills with small penalty then add a block or theme anchor to force uniqueness.

## 3. Extra

### Learning Connections
- Regular constraints with dictionary tries
- Global connectivity on a grid
- Symmetry constraints in design

### Industry Relevance
- Automated crossword construction assistance
- Quality metrics for editorial standards
- Themer-driven layout search

### Extensions and Variations
- 21×21 Sunday grids
- Rebus (multi-letter cells)
- Themed shape grids with custom symmetry

**Advanced Challenges:**
1. Minimal-block symmetric grids
2. Unique fill with tight themers
3. Letter-distribution balancing

**Related Problems:**
- Word search generation
- Nonogram generation

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 13×13, 2 themers, small dictionary
- Intermediate: 15×15, 3 themers
- Advanced: 21×21, large theme set and rebuses

**Implementation Hints:**
- Use an automaton per slot from a trie of D; propagate letters between crossing slots.
- Enforce symmetry early to prune; check connectivity after placing major blocks.
- For uniqueness, record selected words by slot; add a clause forbidding the exact slot tuple and re-solve.
