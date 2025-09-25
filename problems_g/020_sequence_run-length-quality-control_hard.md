# Run-Length Quality Control in Production Sequences (Hard)

## Question Metadata
- **Problem Category**: Sequences/Regular
- **Question Number**: SEQ-020
- **Difficulty Level**: Hard
- **Learning Objective**: Enforce run-length and pattern constraints with automata
- **Related Topics**: Regular, Sequence/Stretch, Reified, Soft Constraints
- **Estimated Time**: 100 minutes
- **Taga**: [manufacturing, quality, sequences]

---

## 1. Problem Framing

A factory produces items in a sequence on a single line. Defect rates depend on preceding patterns (e.g., no more than 3 heavy items in a row; at most 2 color changes within any window of 5).

### Scenario: Pattern-constrained sequencing for quality assurance

### Given Information:

**[Data/Parameters Section]**
- Items I = {1..N} with attributes: weight class W ∈ {L,M,H}, color {A,B,C}
- Setup cost for color changes; inspection frequency every k items
- Demand for each item type within horizon

### Constraints:

**[Constraint Categories]**
1. **Regular/Sequence**: No more than 3 H in a row; at most 2 color changes per window size 5
2. **Stretch**: Min and max consecutive runs of types
3. **Reified**: Optional relaxation on rare SKUs with penalties

### Task/Objective:

Minimize setup + penalty for pattern violations while meeting demand and maximizing throughput.

## 2. Problem design

### Domain
Permutation with attributes and windowed constraints.

### Variable space
- seq[pos] ∈ SKU set; attributes derived via element
- change[pos] ∈ {0,1}

### Constraints
- Demand satisfaction: GCC on occurrences per SKU
- Automaton enforces pattern rules
- Sequence-dependent setups on color changes

### Objective(s)
Minimize Σ setup_cost·change + λ·violations + μ·idle_time.

### Relaxation opptions
Allow limited violations counted by slack variables tied to automaton with penalties.

## 3. Extra

### Learning Connections
- **Regular/Automata** for pattern rules
- **GCC** for demand counts
- **Reified** slack for soft enforcement

### Industry Relevance
- **Quality**: Lower defects via sequencing
- **Cost**: Reduce setups
- **Throughput**: Stable runs

### Extensions and Variations
- Multi-line coordination
- Maintenance windows
- Energy-aware sequencing

**Advanced Challenges:**
1. Multi-attribute automata
2. Robustness to stochastic defects
3. Integration with batching

**Related Problems:**
- Paper cutting sequences
- DNA sequence constraints

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc regular/sequence
- **Alternative**: OR-Tools CP-SAT with automata
- **Extensions**: Penalized slacks as soft constraints

**Difficulty Scaling:**
- **Beginner**: 40 items, 3 colors
- **Intermediate**: 100 items, 4 colors
- **Advanced**: 300 items, 5 colors
