# Stable Marriage with Ties, Couples, and Diversity Quotas (Intermediate)

## Question Metadata
- **Problem Category**: Assignment
- **Question Number**: ASM-094
- **Difficulty Level**: Intermediate
- **Learning Objective**: Compute stable matchings under ties, couples, and soft diversity quotas
- **Related Topics**: Stable Matching, GCC, Reified Constraints, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [stable-marriage, matching, quotas, couples]

---

## 1. Problem Framing

Classic stable marriage assumes strict preferences between two sets (applicants and programs). Real applications (residency match) include ties, couples (paired applicants wanting joint assignments), and diversity or capacity quotas across categories. The task is to find a matching that is stable (no blocking pairs/couples) while respecting capacities and soft diversity goals.

### Scenario: Residency matching with couples and tied ranks

Programs have capacities and rank lists with ties. Applicants may form couples with joint preference lists over program pairs. Diversity targets by category (e.g., research track proportion) are desired but not strictly enforced. The objective is to find a stable matching minimizing violations of diversity targets and unmatched applicants.

### Given Information:

**Data/Parameters Section**
- Applicants A, Programs P with capacities cap[p]
- Individual preference lists pref[a] over P (with ties)
- Couples C⊆A×A with joint preferences over P×P (with ties)
- Diversity categories cat[a] and program targets τ[p,cat]

### Constraints:

**Constraint Categories**
1. Capacity: Σ_{a assigned to p} ≤ cap[p]
2. Stability (reified): no applicant–program blocking pair given ties; no couple blocking pair given joint lists
3. Couples: members assigned to a pair (p1,p2) or both unmatched
4. Diversity (soft/GCC): distribution of cat across programs near τ with slack

### Task/Objective:

Minimize unmatched applicants and diversity deviation while maintaining stability; tie-break between multiple stable solutions via fairness (egalitarian or applicant-optimal).

## 2. Problem design

### Domain
Bipartite matching with additional joint constraints for couples and soft quotas.

### Variable space
- x[a,p]∈{0,1} assignment
- For couples (a,b): y[a,b,p1,p2]∈{0,1} joint assignment
- dev[p,cat]≥0 diversity deviations

### Constraints
- Σ_p x[a,p] ≤ 1; Σ_a x[a,p] ≤ cap[p]
- Couple linking: for (a,b) in couples, Σ_{p1,p2} y[a,b,p1,p2] ≤ 1 and x[a,p1]=Σ_{p2} y[…], x[b,p2]=Σ_{p1} y[…]
- Stability: forbid x that allows a blocking individual or couple (reified comparisons using rank positions and ties)
- Diversity GCC with soft deviations

### Objective(s)
Minimize Σ unmatched[a] + α·Σ dev[p,cat] + β·blocking_slacks (target 0) with applicant-optimal tie-break.

### Relaxation opptions
Allow limited stability violations with huge penalty during search to explore; then cut to enforce stability strictly.

## 3. Extra

### Learning Connections
- Stable matching with couples is NP-hard; CP excels with reified stability
- GCC for quotas with soft penalties
- Lexicographic fairness criteria

### Industry Relevance
- Residency and school choice with complex preferences
- Balancing fairness and policy goals
- Robust to ties and joint preferences

### Extensions and Variations
- Regional caps across sets of programs
- Affirmative action with lower/upper bounds
- Multi-round deferred acceptance hybrids

**Advanced Challenges:**
1. Enumerate stable matchings and select by fairness metric
2. Strategy-proofness considerations for ties
3. Couples with flexible distance constraints

**Related Problems:**
- College admissions with quotas
- Hospital–resident matching with couples

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: small sets, no couples, ties only
- Intermediate: couples and soft diversity
- Advanced: regional caps, multiple quota layers

**Implementation Hints:**
- Precompute rank positions (with ties) to implement blocking conditions as reified inequalities.
- Model couples with joint variables and consistent marginals; prune dominated pairs early.
- If multiple stable matchings exist, add fairness objective (egalitarian sum of ranks) to select among them.
