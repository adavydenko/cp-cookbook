# Palindromic String with Hamming and Alphabet Constraints (Hard)

## Question Metadata
- **Problem Category**: Sequences/Regular
- **Question Number**: SEQ-125
- **Difficulty Level**: Hard
- **Learning Objective**: Enforce palindromic structure with Hamming distance to a template and symbol budgets
- **Related Topics**: Regular, Symmetry, GlobalCardinality, Hamming Distance, Soft Constraints
- **Estimated Time**: 100 minutes
- **Taga**: [string, palindrome, hamming]

---

## 1. Problem Framing

Construct a length‑30 string over Σ={A,B,C} that is a palindrome, differs from a given template t[1..30] in at most H=6 positions (Hamming distance), and meets symbol quotas (at most 14 of any single symbol, at least 4 of each). This combines global structure (palindrome) with distance and count constraints and illustrates intersecting Regular/Sequence with global cardinality and reified differences.

### Scenario: Palindromic near‑match

Given template t, choose x_1..x_30 ∈ Σ such that x_i = x_{31−i} for all i (palindrome). Count deviations d_i = [x_i≠t_i]; ensure Σ d_i ≤ 6 (note symmetry counts both halves; model carefully). Enforce count bounds for A,B,C.

### Given Information:

**Data/Parameters Section**
- Σ={A,B,C}; length T=30
- Template t[1..30]
- Hamming limit H=6
- Quotas: minEach=4, maxAny=14

### Constraints:

**Constraint Categories**
1. Palindrome symmetry: x_i = x_{T+1−i}
2. Hamming distance: z_i ↔ (x_i≠t_i); Σ_{i=1..T} z_i ≤ H
3. GCC: count(A), count(B), count(C) within [4,14]

### Task/Objective:

Find any feasible x; optionally optimize closeness (minimize Σ z_i) or balance counts.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Palindrome constraint couples symmetric positions; Hamming distance via reified inequalities; GCC controls symbol budgets.

### Variable space
- x_i ∈ Σ for i=1..30
- z_i ∈ {0,1} for mismatch to template
- cntA,cntB,cntC

### Constraints
- x_i = x_{T+1−i}; only need enforce for i≤T/2
- z_i accounts for both i and mirror; or constrain only i≤T/2 and double‑count carefully
- GCC bounds on counts

### Objective(s)
Feasibility or minimize Σ z_i subject to quotas.

### Relaxation opptions
- Increase H by 1–2 if infeasible
- Soften quotas with small penalties

## 3. Extra

### Learning Connections
This problem integrates:
- **Regular/Symmetry**: palindrome structure
- **Hamming distance**: reified mismatch indicators
- **GCC**: symbol quotas

### Industry Relevance
Template‑constrained strings appear in coding, DNA design, and anonymized identifiers.
- **Bio**: enforce motifs and distances
- **IDs**: checksum or pattern constraints
- **Compression**: palindromic patterns

### Extensions and Variations
- Add required substrings or run‑length limits
- Odd length with central free symbol
- Multi‑template closeness (min over distances)

**Advanced Challenges:**
1. Build a product DFA encoding palindrome and forbidden substrings simultaneously
2. Add weighted distance (position‑dependent mismatch costs)
3. Enumerate k‑best solutions by distance

**Related Problems:**
- Forbidden substring design
- Regular with run‑length and motif constraints
- Near‑matching code sequences

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: palindrome only
- Intermediate: add quotas
- Advanced: add Hamming distance and optional forbidden substrings

**Implementation Hints:**
- Enforce palindrome via equality; reduce variables by modeling only half and mirroring.
- Count z_i only for i≤T/2 and multiply by 2 unless t_i==t_{T+1−i}.
- GCC can be on the full vector x; quotas are simple bounds.

---


