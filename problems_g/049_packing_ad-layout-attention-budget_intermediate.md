# 2D Ad Layout with Attention Budgets and Category Conflicts (Intermediate)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-049
- **Difficulty Level**: Intermediate
- **Learning Objective**: Place rectangular ads on a page with attention budgets, visibility rules, and category conflicts
- **Related Topics**: NoOverlap 2D, GCC, atMost/atLeast, Table, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [layout, packing, advertising]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: Publishers must place multiple ads on a digital page (or magazine spread) with fixed dimensions, ensuring brand safety and promised impressions. Ads differ by size, category, and minimum visibility. The goal is to pack ads without overlap, respect visibility/adjacency rules, and satisfy category quotas while maximizing revenue.]

### Scenario: Home page hero + feed layout

[PROBLEM_DETAILED_DESC: A 1200×3000 px scrollable page is divided into folds (top 800 px is above‑the‑fold). There are 22 candidate ads with sizes (w,h), categories, required folds, and revenues. Editorial modules must appear in specific bands and buffer certain categories. At most 3 ads may be above‑the‑fold to preserve UX; per‑fold attention points are capped.]

### Given Information:

**[Data/Parameters Section]**
- Page size (W,H); folds F with ranges Y_f
- Ads i with (w[i],h[i]), category cat[i], required fold req[i]∈{none, top, any}
- Revenue rev[i]; attention cost att[i]; competitor sets Comp(c)
- Editorial bands B with reserved rectangles; quotas per category

### Constraints:

**[Constraint Categories]**
1. **NoOverlap 2D**: Ads must not overlap each other or editorial bands; within page bounds
2. **Visibility/Quotas**: Above‑the‑fold limit; category min/max via GCC; per‑fold attention Σ att ≤ budget
3. **Adjacency Rules**: No adjacency for competitors within margin δ; separation from editorial as required

### Task/Objective:

[PROBLEM_OBJECTIVE: Select and place a subset of ads to maximize revenue while respecting all constraints.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: 2D rectangle placement over a continuous or discretized grid; folds define regional budgets and visibility zones.]

### Variable space
[PROBLEM_VARIABLES: Integer x[i], y[i] positions; binary sel[i] for selection; fold[i] assignment; auxiliary binaries sep[i,j] for competitor separation.]

### Constraints
[PROBLEM_CONSTRAINTS: (i) diffn on selected rectangles; (ii) in‑bounds: 0≤x[i]≤W−w[i], 0≤y[i]≤H−h[i]; (iii) GCC on category counts; (iv) Σ_{i∈fold f} att[i]·sel[i] ≤ budget[f]; (v) If cat[i]∈Comp(cat[j]) then rectangles(i,j) separated by δ margin (via non‑overlapping with expanded boxes).]

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Maximize Σ rev[i]·sel[i] − α·visibility_slacks − β·adjacency_slacks.]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow a small number of adjacency exceptions with high penalties; allow demotions from top fold to lower folds; allow fractional attention overrun softly penalized.]

## 3. Extra

### Learning Connections

This problem integrates:
- **NoOverlap 2D** placement
- **GCC/atMost/atLeast** quotas
- **Soft** adjacency/visibility handling

### Industry Relevance

[Problem domain] problems are important because:
- **Revenue**: Optimal monetization
- **Brand Safety**: Competitor/editorial separation
- **UX**: Capped above‑the‑fold density

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- Multi‑page campaign with frequency caps
- Responsive variants
- Viewability predictions by fold

**Advanced Challenges:**
1. Dynamic shuffling with pacing
2. Probabilistic attention budgets
3. Multi‑objective fairness across advertisers

**Related Problems:**
- Billboard layout
- Newspaper page makeup

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 10 ads, 1 fold
- **Intermediate**: 22 ads, 3 folds
- **Advanced**: 40 ads, 5 folds, responsive sizes

**Implementation Hints:**
- Start with a pure diffn model against editorial bands; then add category GCC and fold budgets.
- Pre‑assign must‑be‑top ads; place largest rectangles first to reduce dead space.
- Enforce competitor separation via expanded boxes (add δ to width/height) for simplicity before exact margins.
- Use soft slacks for attention budgets to avoid infeasibility; penalize heavily above the fold. 