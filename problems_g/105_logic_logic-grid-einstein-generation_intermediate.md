# Logic Grid (Einstein) Puzzle Generation with Uniqueness and Difficulty (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-105
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate a logic grid puzzle (people × attributes) with clues yielding a unique solution and target difficulty
- **Related Topics**: AllDifferent, Table/Implication, Reified Constraints, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [logic-grid, einstein, puzzle-generation, uniqueness]

---

## 1. Problem Framing

Logic grid puzzles assign distinct attributes (e.g., person, pet, house color, drink) such that relational clues determine a unique mapping. A generator must select categories, values, and clues to ensure a single consistent solution solvable by logical inference (no brute force), with calibrated difficulty. The goal is to output a themed puzzle (categories and clues) with uniqueness and balanced reasoning (ordering, negations, relative positions). 

### Scenario: 5×5 themed puzzle (Festival Booths)

Five booths sell unique items, staffed by distinct people, located on numbered stalls 1..5, each with a distinct opening time. Generate clue sentences (relative positions, equalities/inequalities, adjacency) that yield a unique solution. Target: mid difficulty, 12–16 clues.

### Given Information:

**Data/Parameters Section**
- Categories: Booth, Item, Staff, Stall (1..5), Time slots
- Variables assign[category,value] mapping across categories
- Clue templates: equality (A=B), inequality (A≠B), relative (Stall(A)=Stall(B)+k), adjacency, ordering (Time(A)<Time(B))
- Difficulty model diff(clues) estimating inference depth (chains, contradictions)

### Constraints:

**Constraint Categories**
1. AllDifferent per category: bijection between each pair of categories
2. Clues as reified implications: e.g., (Booth=Tea) ⇒ (Stall=3); adjacency via |Stall(A)−Stall(B)|=1
3. Consistency: all assignments must satisfy the entire set of clues
4. Uniqueness: exactly one consistent assignment exists

### Task/Objective:

Select category values and generate a set of clues that ensures a unique solution and target difficulty while maintaining theme coherence and clue variety.

## 2. Problem design

### Domain
Bijection constraints across multiple categories; clues encoded as implications/equalities/linear relations.

### Variable space
- Binary x[cat1,v1,cat2,v2] for pairwise matches; or direct integer variables per entity for Stall/Time
- Reified booleans for each clue

### Constraints
- For each category pair, enforce bijection (row/column sums = 1)
- Encode clue templates as linear/reified constraints
- Uniqueness via solution exclusion cut on a second solve

### Objective(s)
Lexicographic: (1) uniqueness; (2) difficulty near target (mix of clue types); (3) minimal clues; (4) thematic variety.

### Relaxation opptions
Allow near‑unique puzzles (two solutions) with penalty, then add one clue to enforce uniqueness.

## 3. Extra

### Learning Connections
- AllDifferent and reified implications
- Translating natural language clues to constraints
- Uniqueness verification by exclusion

### Industry Relevance
- Procedural content for magazines/apps
- Difficulty calibration for user retention
- Thematic puzzle packs

### Extensions and Variations
- Larger grids (6×6)
- Nonlinear relations (e.g., Stall(A) is odd/even)
- Partial clue unlocking (interactive)

**Advanced Challenges:**
1. Prove minimal clue sets for uniqueness
2. Balance clue categories for even reasoning
3. Generate human‑friendly textual clues from symbolic constraints

**Related Problems:**
- Zebra puzzles
- Latin square variants with relational clues

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 4×4, 10–12 clues
- Intermediate: 5×5, 12–16 clues
- Advanced: 6×6, 16–22 clues with complex relations

**Implementation Hints:**
- Start from a random full assignment; sample clues from true relations; iteratively remove redundant clues while checking uniqueness.
- Mix clue types (equality, adjacency, ordering) to diversify reasoning paths; avoid overspecific chains.
- Use a CP solver for uniqueness checks; count forced assignments after each clue addition to estimate difficulty.
