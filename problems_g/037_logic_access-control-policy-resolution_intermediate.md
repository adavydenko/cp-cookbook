# Access-Control Policy Conflict Resolution with Obligations (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-037
- **Difficulty Level**: Intermediate
- **Learning Objective**: Encode role-based access control with obligations, exceptions, and conflict resolution
- **Related Topics**: Reified Constraints, Table/Element, Regular (policy patterns), Soft Constraints
- **Estimated Time**: 65 minutes
- **Taga**: [security, RBAC, logic, policy]

---

## 1. Problem Framing

Organizations often maintain multiple overlapping access-control policies: baseline RBAC (role-based access control), emergency break‑glass rules, data residency limitations, and time‑bounded exceptions for contractors. When these policies are authored by different teams, conflicts arise: a user may be simultaneously permitted and denied, or a permit may require unmet obligations (e.g., MFA enrollment, manager approval). This problem asks you to formulate a consistent, auditable view of effective permissions across a catalog of resources and actions, deciding which requests to authorize, which to deny, and which obligations must be satisfied before access is granted.

### Scenario: RBAC with exceptions and break‑glass

Consider a catalog with 60 resources grouped into domains (finance, HR, engineering), 8 action types (read/write/admin), and 1,000 user‑role assignments across 12 roles. Break‑glass rules allow temporary admin to on‑call engineers during incidents, but only within declared windows and with post‑hoc approvals. Data residency forbids exporting HR data across regions for contractors. Some legacy systems only support coarse permissions requiring per‑resource overrides expressed as deny lists.

### Given Information:

**[Data/Parameters Section]**
- Roles R, Users U, Resources S with domains dom[s], Actions A
- Baseline policy permit_baseline[r,a,s] ∈ {0,1}
- Deny lists deny[u,a,s] for exceptions; obligations obl[u,a,s] (e.g., requires_MFA, manager_approval)
- Break‑glass windows W with validity intervals and eligible roles
- Residency matrix res_ok[u,s] ∈ {0,1}

### Constraints:

**[Constraint Categories]**
1. **Reified Policy Logic**: permit[u,a,s] ⇔ (∃r: role[u,r] ∧ permit_baseline[r,a,s]) ∧ ¬deny[u,a,s] ∧ res_ok[u,s]
2. **Obligations**: If permit[u,a,s] and obl[u,a,s] ≠ ∅ then chosen obligation actions must be scheduled/completed before access
3. **Regular/Pattern**: Break‑glass sessions must follow start→use→approve within time bounds

### Task/Objective:

Maximize the number of authorized requests that satisfy obligations and compliance, while minimizing exceptions and high‑risk authorizations. Produce a list of effective permissions and required obligations per user‑resource‑action.

## 2. Problem design

### Domain
Boolean authorization decisions with temporal obligations modeled as simple schedules.

### Variable space
- permit[u,a,s] ∈ {0,1}
- choose_obl[u,a,s,o] ∈ {0,1} for obligations o
- intervals for obligation tasks (e.g., MFA enrollment, approval) with durations

### Constraints
- Reified equivalences enforce baseline, deny, residency
- Obligation completion precedes access; approvals within window W if break‑glass
- Mutual exclusion for actions that require exclusive sessions

### Objective(s)
Lexicographic: (1) maximize Σ permit[u,a,s] that meet all obligations; (2) minimize Σ high_risk_permits; (3) minimize total number of exceptions used.

### Relaxation opptions
Allow a limited set of conditional approvals with higher penalties; allow grace periods for MFA enrollment during incidents.

## 3. Extra

### Learning Connections
- **Reified** constraints encode policy logic cleanly
- **Table/Element** for residency, baseline matrices
- **Regular** patterns for break‑glass lifecycle

### Industry Relevance
- **Security**: Reduce unintended access
- **Compliance**: Enforce obligations for regulated data
- **Operations**: Auditable break‑glass usage

### Extensions and Variations
- Attribute‑based access control (ABAC) attributes and environment conditions
- Separation of duties and dual control for critical actions
- Periodic recertification workflows

**Advanced Challenges:**
1. Multi‑cloud resource hierarchies
2. Cross‑tenant roles and shadow IT
3. Risk‑aware scoring integrated into the objective

**Related Problems:**
- Policy conflict detection
- Workflow authorization

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc with reified constraints and interval 
obligations
- **Alternative**: OR‑Tools CP‑SAT; SAT encodings for pure logic 
variant
- **Extensions**: Weighted soft constraints for risk

**Implementation Hints:**
- Begin with a pure logical core: reify baseline permit, deny, and residency into a single permit predicate. Validate this core on small instances before layering obligations.
- Model obligations as short interval tasks that must precede access; use optional intervals reified by the decision to authorize. For break‑glass, encode a small state machine (start→use→approve) and ensure time‑window compliance.
- Introduce risk tiers as soft penalties (e.g., break‑glass or cross‑region access) to steer the solver toward safer authorizations when multiple options exist.
- Generate an audit trail by deriving which obligations were activated per authorization; ensure each permit has an explainable chain of satisfied predicates.

**Difficulty Scaling:**
- **Beginner**: 100 users, 20 resources, 6 roles
- **Intermediate**: 1,000 users, 60 resources, 12 roles
- **Advanced**: 5,000 users, 200 resources, 20 roles


