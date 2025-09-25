# Pixel Art Row with Run-Length and Color Balance (Basic)

## Question Metadata
- **Problem Category**: Sequences/Regular
- **Question Number**: SEQ-122
- **Difficulty Level**: Basic
- **Learning Objective**: Enforce simple run-length constraints and color balance over a 1D pixel row
- **Related Topics**: Regular, Stretch, GlobalCardinality, Soft Constraints
- **Estimated Time**: 40 minutes
- **Taga**: [pixel, run-length, pattern]

---

## 1. Problem Framing

Design a one-dimensional pixel art strip of length 20 using colors {B (black), W (white), R (red)} under simple style rules: avoid long monochrome runs, ensure at least a few red accents, and keep an overall balance between black and white. This compact sequence problem demonstrates Regular and count constraints.

### Scenario: Simple pixel strip

Let x_1..x_20 ∈ {B,W,R}. Avoid runs longer than 3; ensure at least 3 red pixels; keep black and white counts within ±2 of each other. Optionally place white at ends for a framed look.

### Given Information:

**Data/Parameters Section**
- Alphabet Σ={B,W,R}; length T=20
- Run limit maxRun=3; minRed=3
- Balance tolerance tol=2 for |count(B)−count(W)|≤tol

### Constraints:

**Constraint Categories**
1. Regular/Stretch: disallow runs longer than 3 for any color
2. atLeast: count(R) ≥ 3; GCC over x to track counts
3. Balance: |count(B)−count(W)| ≤ 2
4. Optional frame: x_1=W and x_20=W (soft)

### Task/Objective:

Find a feasible sequence; optionally maximize pattern diversity or adjacency changes.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Finite sequence over Σ with Regular automaton for runs; GCC for color counts; absolute difference via auxiliary variable.

### Variable space
- x_t ∈ Σ for t=1..20
- cntB,cntW,cntR
- d ≥ 0 for |cntB−cntW|

### Constraints
- Regular on (last color, run length) states with maxRun=3
- GCC counts; d≥cntB−cntW and d≥cntW−cntB; d≤2
- Optional soft: encourage x_1=W and x_20=W

### Objective(s)
Feasibility; optional maximize the number of color changes Σ [x_t≠x_{t+1}].

### Relaxation opptions
- Allow one run of length 4 with penalty
- Relax balance to ±3 if infeasible

## 3. Extra

### Learning Connections
This problem integrates:
- **Regular/Stretch**: control run lengths
- **GCC**: track color counts
- **Absolute difference**: simple reified linearization

### Industry Relevance
Run-length limits and color balance appear in printing, encoding, and test sequence design.
- **Printing**: avoid banding
- **Communications**: RLL codes
- **Testing**: balanced pattern generation

### Extensions and Variations
- Add forbidden substrings (e.g., no RBR) via Regular
- Two-row coupling with NoOverlap on shared accent columns
- Palindromic or periodic constraints

**Advanced Challenges:**
1. Optimize adjacency changes under balance/runs
2. Enumerate top‑k diverse sequences
3. Learn weights from a reference pattern

**Related Problems:**
- Rhythm pattern design
- Bar‑code style RLL constraints
- Simple nonogram rows

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: only run limit
- Intermediate: add balance and minRed
- Advanced: add forbidden substrings and diversity objective

**Implementation Hints:**
- Build the Regular automaton once; store as (state×symbol→state) transitions.
- Implement absolute difference with a single variable and two inequalities.
- GCC provides counts efficiently; add soft preferences as linear terms.

---


