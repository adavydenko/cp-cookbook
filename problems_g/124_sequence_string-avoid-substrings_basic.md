# String Design Avoiding Forbidden Substrings (Basic)

## Question Metadata
- **Problem Category**: Sequences/Regular
- **Question Number**: SEQ-124
- **Difficulty Level**: Basic
- **Learning Objective**: Build a fixed-length string over an alphabet avoiding a set of substrings
- **Related Topics**: Regular, Automata, Reified Constraints, Soft Constraints
- **Estimated Time**: 40 minutes
- **Taga**: [string, regex, forbidden]

---

## 1. Problem Framing

Design a length‑12 string over Σ={A,B,C,D} such that none of the substrings {"BAD","CAD","DDD"} occur. Additionally, include at least one "AB" and one "CD" as motifs. This illustrates how regular languages encode substring avoidance and required patterns.

### Scenario: Short string with avoids and requires

Let x_1..x_12 ∈ Σ. Avoid the forbidden set F; require at least one occurrence of motifs M1="AB" and M2="CD" anywhere in the string.

### Given Information:

**Data/Parameters Section**
- Σ={A,B,C,D}; length T=12
- Forbidden F={BAD,CAD,DDD}
- Required motifs R={AB,CD}

### Constraints:

**Constraint Categories**
1. Regular: DFA that rejects strings containing F and accepts those containing R
2. Reified motif indicators: z_AB, z_CD for existence of motifs; enforce z_* = 1
3. Optional balance: each symbol appears at least twice (soft)

### Task/Objective:

Find any feasible string avoiding F and containing both motifs; optionally optimize symbol balance.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Finite automaton recognizing Σ^T \ F and intersected with motif‑present automata; combine via product automaton or separate reified occurrences.

### Variable space
- x_t ∈ Σ for t=1..12
- z_AB,z_CD ∈ {0,1}

### Constraints
- Regular over product DFA or use sliding-window reification for substrings and motifs
- If not building product DFA, forbid each bad substring at all positions by Table; require at least one AB and one CD occurrence via disjunctions

### Objective(s)
Feasibility; optional balance objective

### Relaxation opptions
- Permit one bad substring with penalty for near‑miss solutions
- Only one of the two motifs required for an easier variant

## 3. Extra

### Learning Connections
This problem integrates:
- **Regular**: substring avoidance via automata
- **Reified**: detect motif occurrences
- **Balance**: simple count controls

### Industry Relevance
Pattern constraints occur in coding, bioinformatics (DNA motifs), and configuration strings.
- **Coding**: forbidden patterns to ensure robustness
- **Bio**: motif constraints in sequences
- **Config**: valid product codes

### Extensions and Variations
- Longer strings; more complex forbidden patterns
- Count bounds on motifs (exactly k occurrences)
- Lexicographic objective for canonical solution

**Advanced Challenges:**
1. Build a minimal DFA for the language with avoids and requires
2. Add run‑length limits and combine into a single Regular
3. Enumerate all strings and compute diversity metrics

**Related Problems:**
- Rhythm and pixel sequences
- Word design for codes
- Regular grammar satisfaction

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: only forbidden substrings
- Intermediate: add required motifs
- Advanced: combine with run‑length and balance

**Implementation Hints:**
- If building the DFA is heavy, use sliding-window Tables to forbid BAD/CAD/DDD at each position.
- Reify motif existence by OR across positions: z_AB=OR_t [x_t=A ∧ x_{t+1}=B].
- For balance, use GCC; optionally penalize deviation from equal counts.

---


