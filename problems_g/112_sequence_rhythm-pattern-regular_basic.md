# Rhythm Pattern Design with Regular and Sequence Constraints (Basic)

## Question Metadata
- **Problem Category**: Sequences/Regular
- **Question Number**: SEQ-112
- **Difficulty Level**: Basic
- **Learning Objective**: Model rhythmic patterns with run-length, meter, and adjacency rules using Regular/Sequence
- **Related Topics**: Regular, Sequence, Stretch, GlobalCardinality, Soft Constraints
- **Estimated Time**: 45 minutes
- **Taga**: [music, rhythm, pattern, regular]

---

## 1. Problem Framing

You are composing a simple 16-beat rhythm for a drum machine with three sounds: Kick (K), Snare (S), and Hi-hat (H). Musical taste rules specify balanced use of instruments, spacing of kicks, and avoidance of long repetitive runs. The task is to find a beat pattern that obeys meter and variety constraints while optionally matching a target “groove profile.” This puzzle-style formulation demonstrates how sequence constraints encode qualitative design preferences.

### Scenario: 4/4 bar with stylistic rules

We represent the bar as beats t=1..16, each beat holds one symbol in {K,S,H}. Desired properties:
- K on downbeats (t∈{1,5,9,13}) at least twice
- No more than two identical symbols consecutively
- At least three S overall; at least six H overall
- No K immediately followed by S more than twice in the whole bar
- Optional target: place accents at t∈{4,12} with S or K

### Given Information:

**Data/Parameters Section**
- Alphabet Σ={K,S,H}; length T=16
- Meter marks D={1,5,9,13}, accents A={4,12}
- Count targets: minS=3, minH=6; Kdown≥2

### Constraints:

**Constraint Categories**
1. Regular/Stretch: forbid runs longer than 2 for any symbol
2. atLeast counts: Σ_t [x_t=S] ≥ 3; Σ_t [x_t=H] ≥ 6
3. Downbeat kicks: Σ_{t∈D} [x_t=K] ≥ 2
4. Transition cap: number of (K→S) transitions ≤ 2 across t
5. Accents: soft preference that x_4, x_12 ∈ {S,K}

### Task/Objective:

Find a feasible sequence x_1..x_16 meeting the rules; optionally maximize a score for accents and pattern diversity.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Finite sequences over Σ with global constraints; transitions tracked by auxiliary indicators; run limits via Regular or Stretch; counts via GCC/atLeast.

### Variable space
- x_t ∈ Σ for t=1..16 (encode as {1:K,2:S,3:H})
- r_t ∈ {0,1} indicates (x_t=K and x_{t+1}=S)
- Count variables cntK,cntS,cntH

### Constraints
- Regular automaton that disallows length‑3 runs of same symbol
- r_t ↔ (x_t=K ∧ x_{t+1}=S); Σ_t r_t ≤ 2
- Counts via GCC over x: cnt·
- Σ_{t∈D} [x_t=K] ≥ 2; Σ [x_t=S] ≥ 3; Σ [x_t=H] ≥ 6
- Soft: bonuses if x_4∈{S,K} and x_12∈{S,K}

### Objective(s)
Feasibility, then maximize accent satisfaction + entropy proxy (penalize dominance of one symbol).

### Relaxation opptions
- Permit one 3‑run with small penalty
- Relax transition cap by +1 with penalty to explore variants

## 3. Extra

### Learning Connections
This problem integrates:
- **Regular/Stretch**: run‑length control
- **atLeast/GCC**: count constraints
- **Reified transitions**: control specific adjacency patterns

### Industry Relevance
Constraint‑based pattern generation appears in music tech, procedural content generation, and test sequence design.
- **PCG**: generate varied yet structured content
- **QA**: sequence construction with forbidden patterns
- **UI**: haptic feedback patterns with constraints

### Extensions and Variations
- Add rests and syncopation; multi-voice coupling with NoOverlap on shared accents
- Multi-bar motifs with periodicity constraints
- Learnable groove profiles via soft penalties

**Advanced Challenges:**
1. Enforce palindromic or cyclic motifs (circular Regular)
2. Lexicographic: first maximize accent hits, then diversity
3. Add dynamic programming filter to speed propagation

**Related Problems:**
- Run-length quality control sequences
- Word pattern design under regex rules
- Melody contour constraints

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: forbid only runs ≥3 and set minimal counts
- Intermediate: add transition caps and accents
- Advanced: multi-voice coupling and periodicity

**Implementation Hints:**
- Build a small DFA with states (last symbol, run length) and apply Regular.
- Track (K→S) transitions with reified pairwise constraints r_t; sum them.
- Use GCC to count symbols; add soft bonuses via additional terms in the objective.

---


