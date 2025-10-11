# Consistency and Propagation in Constraint Programming

This document provides a comprehensive treatment of consistency concepts and propagation algorithms in constraint programming, covering local consistency, global consistency, and advanced propagation techniques.

## 📋 Table of Contents

1. [Local Consistency Concepts](#local-consistency-concepts)
2. [Arc Consistency](#arc-consistency)
3. [Path Consistency](#path-consistency)
4. [k-Consistency](#k-consistency)
5. [Global Consistency](#global-consistency)
6. [Propagation Algorithms](#propagation-algorithms)
7. [Consistency Maintenance](#consistency-maintenance)

## Local Consistency Concepts

### **Basic Definitions**

**Definition 1 (Node Consistency):**
A CSP is node consistent (1-consistent) if for every variable xᵢ and every value a ∈ Dᵢ, all unary constraints on xᵢ are satisfied by a.

**Formally:**
∀xᵢ ∈ X, ∀a ∈ Dᵢ, ∀c ∈ C with var(c) = {xᵢ}: (a) ∈ rel(c)

**Definition 2 (Arc Consistency):**
A CSP is arc consistent (2-consistent) if for every constraint c(xᵢ, xⱼ) and every value a ∈ Dᵢ, there exists a value b ∈ Dⱼ such that (a, b) ∈ rel(c).

**Formally:**
∀c ∈ C with var(c) = {xᵢ, xⱼ}, ∀a ∈ Dᵢ: ∃b ∈ Dⱼ such that (a, b) ∈ rel(c)

**Definition 3 (Path Consistency):**
A CSP is path consistent (3-consistent) if for every three variables xᵢ, xⱼ, xₖ and every consistent pair (a, b) for constraint c(xᵢ, xⱼ), there exists a value c ∈ Dₖ such that (a, c) is consistent with c(xᵢ, xₖ) and (b, c) is consistent with c(xⱼ, xₖ).

**Formally:**
∀xᵢ, xⱼ, xₖ ∈ X, ∀(a, b) ∈ rel(c(xᵢ, xⱼ)): ∃c ∈ Dₖ such that (a, c) ∈ rel(c(xᵢ, xₖ)) and (b, c) ∈ rel(c(xⱼ, xₖ))

### **Consistency Hierarchy**

**Definition 4 (k-Consistency):**
A CSP is k-consistent if any consistent instantiation of k-1 variables can be extended to any kth variable.

**Definition 5 (Strong k-Consistency):**
A CSP is strong k-consistent if it is j-consistent for all j ≤ k.

**Theorem 1 (Consistency Hierarchy):**
Strong k-consistency ⊆ Strong (k-1)-consistency ⊆ ... ⊆ Strong 2-consistency ⊆ Strong 1-consistency

**Definition 6 (Global Consistency):**
A CSP is globally consistent if it is strong n-consistent where n is the number of variables.

## Arc Consistency

### **AC-3 Algorithm**

**Algorithm 1 (AC-3):**

This is the classic arc consistency algorithm that maintains a queue of arcs to be revised. It repeatedly removes inconsistent values from domains until no more revisions are possible, ensuring arc consistency across all constraints.

```
function AC3(CSP):
    queue = {(xᵢ, xⱼ) | constraint exists between xᵢ and xⱼ}
    while queue is not empty:
        (xᵢ, xⱼ) = queue.dequeue()
        if Revise(xᵢ, xⱼ):
            if Dᵢ is empty:
                return False
            for each xₖ where constraint(xₖ, xᵢ) exists:
                queue.enqueue((xₖ, xᵢ))
    return True

function Revise(xᵢ, xⱼ):
    revised = False
    for each a in Dᵢ:
        if no value b in Dⱼ satisfies constraint(xᵢ, xⱼ):
            Dᵢ.remove(a)
            revised = True
    return revised
```

**Theorem 2 (AC-3 Complexity):**
AC-3 runs in O(ed³) time where e is the number of edges and d is the maximum domain size.

**Proof:**
- Each edge is processed at most d times
- Each Revise operation takes O(d²) time
- Total: O(ed³)

### **AC-4 Algorithm**

**Algorithm 2 (AC-4):**

This is an optimal arc consistency algorithm that uses support counting to avoid redundant work. It maintains counters for each value-support pair and only revises arcs when supports are lost, making it more efficient than AC-3.

```
function AC4(CSP):
    // Initialize support sets
    for each constraint c(xᵢ, xⱼ):
        for each a in Dᵢ:
            S[(xᵢ, a)] = {b ∈ Dⱼ | (a, b) ∈ rel(c)}
            for each b in S[(xᵢ, a)]:
                counter[(xⱼ, b)]++
    
    // Initialize queue
    queue = {(xᵢ, a) | |S[(xᵢ, a)]| = 0}
    
    // Propagate deletions
    while queue is not empty:
        (xⱼ, b) = queue.dequeue()
        for each (xᵢ, a) such that b ∈ S[(xᵢ, a)]:
            S[(xᵢ, a)].remove(b)
            counter[(xⱼ, b)]--
            if counter[(xⱼ, b)] = 0 and (xⱼ, b) not in queue:
                queue.enqueue((xⱼ, b))
    
    return True
```

**Theorem 3 (AC-4 Complexity):**
AC-4 runs in O(ed²) time.

### **AC-6 and AC-7**

**Algorithm 3 (AC-6):**
AC-6 improves AC-4 by maintaining only one support per value.

**Algorithm 4 (AC-7):**
AC-7 adds bidirectional support checking and lazy evaluation.

**Theorem 4 (AC-6/AC-7 Complexity):**
Both AC-6 and AC-7 run in O(ed²) time with better constants than AC-4.

## Path Consistency

### **PC-1 Algorithm**

**Algorithm 5 (PC-1):**

This algorithm establishes path consistency by iteratively applying the path consistency rule until no more changes occur. It's a simple but potentially inefficient approach that may perform redundant operations.

```
function PC1(CSP):
    repeat:
        for each xᵢ, xⱼ, xₖ in X:
            for each (a, b) in rel(c(xᵢ, xⱼ)):
                if no c in Dₖ satisfies (a, c) ∈ rel(c(xᵢ, xₖ)) and (b, c) ∈ rel(c(xⱼ, xₖ)):
                    rel(c(xᵢ, xⱼ)).remove((a, b))
                    if rel(c(xᵢ, xⱼ)) is empty:
                        return False
    until no changes
    return True
```

**Theorem 5 (PC-1 Complexity):**
PC-1 runs in O(n³d⁶) time.

### **PC-2 Algorithm**

**Algorithm 6 (PC-2):**

This improved path consistency algorithm uses a queue-based approach similar to AC-3. It only processes paths when changes occur, making it more efficient than PC-1 by avoiding redundant operations.

```
function PC2(CSP):
    queue = {(xᵢ, xⱼ, xₖ) | xᵢ, xⱼ, xₖ are distinct}
    while queue is not empty:
        (xᵢ, xⱼ, xₖ) = queue.dequeue()
        if RevisePath(xᵢ, xⱼ, xₖ):
            if rel(c(xᵢ, xⱼ)) is empty:
                return False
            for each xₗ ≠ xₖ:
                queue.enqueue((xᵢ, xⱼ, xₗ))
                queue.enqueue((xₖ, xₗ, xᵢ))
    return True

function RevisePath(xᵢ, xⱼ, xₖ):
    revised = False
    for each (a, b) in rel(c(xᵢ, xⱼ)):
        if no c in Dₖ satisfies (a, c) ∈ rel(c(xᵢ, xₖ)) and (b, c) ∈ rel(c(xⱼ, xₖ)):
            rel(c(xᵢ, xⱼ)).remove((a, b))
            revised = True
    return revised
```

**Theorem 6 (PC-2 Complexity):**
PC-2 runs in O(n³d⁴) time.

## k-Consistency

### **General k-Consistency Algorithm**

**Algorithm 7 (k-Consistency):**

This algorithm establishes k-consistency by ensuring that any consistent instantiation of k-1 variables can be extended to any kth variable. It's a generalization of arc consistency (k=2) and path consistency (k=3).

```
function kConsistency(CSP, k):
    for i = 1 to k:
        for each subset S of i-1 variables:
            for each consistent instantiation A of S:
                for each variable x not in S:
                    if no value for x extends A consistently:
                        return False
    return True
```

**Theorem 7 (k-Consistency Complexity):**
k-consistency can be achieved in O(nᵏdᵏ) time.

### **Strong k-Consistency**

**Definition 7 (Strong k-Consistency Algorithm):**

This algorithm establishes strong k-consistency by ensuring the CSP is j-consistent for all j ≤ k. It applies consistency algorithms in increasing order of j, building up to the desired level of consistency.

```
function StrongKConsistency(CSP, k):
    for i = 1 to k:
        if not iConsistency(CSP, i):
            return False
    return True

function iConsistency(CSP, i):
    for each subset S of i-1 variables:
        for each consistent instantiation A of S:
            for each variable x not in S:
                if no value for x extends A consistently:
                    return False
    return True
```

## Global Consistency

### **Generalized Arc Consistency (GAC)**

**Definition 8 (GAC):**
A constraint c is generalized arc consistent if for every variable xᵢ in var(c) and every value a ∈ Dᵢ, there exists a tuple in rel(c) that includes a.

**Algorithm 8 (GAC for Table Constraint):**

This algorithm establishes generalized arc consistency for table constraints by checking if each value in each domain has at least one support in the constraint's relation. It's essential for handling complex constraints defined by explicit tables.

```
function GACTable(constraint c, domains D):
    for each variable xᵢ in var(c):
        for each value a in Dᵢ:
            if no tuple in rel(c) has a in position of xᵢ:
                Dᵢ.remove(a)
                if Dᵢ is empty:
                    return False
    return True
```

### **Bound Consistency**

**Definition 9 (Bound Consistency):**
A constraint c is bound consistent if for every variable xᵢ and its bounds [minᵢ, maxᵢ], there exist values for other variables within their bounds that satisfy c.

**Algorithm 9 (Bound Consistency for Linear Constraints):**

This algorithm establishes bound consistency for linear constraints by tightening the bounds of variables based on the constraint. It's more efficient than domain consistency for continuous variables and provides good pruning for linear constraints.

```
function BoundConsistency(constraint Σaᵢxᵢ ≤ b, domains [minᵢ, maxᵢ]):
    for each variable xᵢ:
        // Check if xᵢ can be at its minimum
        if Σ_{j≠i} aⱼmaxⱼ + aᵢminᵢ > b:
            return False
        // Check if xᵢ can be at its maximum  
        if Σ_{j≠i} aⱼminⱼ + aᵢmaxᵢ > b:
            return False
    return True
```

## Propagation Algorithms

### **Constraint Propagation Framework**

**Algorithm 10 (Generic Propagation):**

This generic propagation algorithm applies all constraint propagators in a queue-based manner. It processes constraints that have been affected by domain changes, ensuring that all constraints remain consistent with the current domains.

```
function Propagate(CSP):
    queue = all constraints
    while queue is not empty:
        c = queue.dequeue()
        if c.propagate():
            if any domain becomes empty:
                return False
            queue.enqueue(affected_constraints)
    return True
```

### **Event-Driven Propagation**

**Definition 10 (Domain Events):**
- **Value removal:** A value is removed from a domain
- **Domain wipeout:** A domain becomes empty
- **Domain change:** Any change to a domain

**Algorithm 11 (Event-Driven Propagation):**

This event-driven propagation algorithm only processes constraints when specific domain events occur (like domain reductions or assignments). It's more efficient than generic propagation by avoiding unnecessary constraint processing.

```
function EventDrivenPropagate(CSP):
    event_queue = initial_events
    while event_queue is not empty:
        event = event_queue.dequeue()
        for each constraint c affected by event:
            new_events = c.handle(event)
            event_queue.enqueue(new_events)
            if domain_wipeout in new_events:
                return False
    return True
```

### **Lazy Propagation**

**Definition 11 (Lazy Propagation):**
Constraints are only propagated when their variables are accessed or modified.

**Algorithm 12 (Lazy Propagation):**

This lazy propagation algorithm only propagates constraints when they are actually needed during search. It defers expensive propagation operations until the search algorithm requires the information, potentially saving computational effort.

```
function LazyPropagate(variable x):
    for each constraint c involving x:
        if c.is_dirty():
            c.propagate()
            if any domain becomes empty:
                return False
    return True
```

## Consistency Maintenance

### **Incremental Consistency**

**Definition 12 (Incremental Consistency):**
Maintain consistency after domain changes without recomputing from scratch.

**Algorithm 13 (Incremental AC):**

This incremental arc consistency algorithm only processes arcs that are affected by domain changes. It maintains the current state of arc consistency and only updates the necessary parts when domains change, making it more efficient than full AC re-computation.

```
function IncrementalAC(domain_changes):
    for each (xᵢ, removed_values) in domain_changes:
        for each constraint c involving xᵢ:
            for each variable xⱼ in var(c) \ {xᵢ}:
                for each value b in Dⱼ:
                    if b was supported by removed values:
                        if no other support exists for b:
                            Dⱼ.remove(b)
                            if Dⱼ is empty:
                                return False
    return True
```

### **Consistency Checking**

**Definition 13 (Consistency Check):**
Verify that a CSP is consistent without modifying domains.

**Algorithm 14 (Consistency Check):**

This algorithm checks whether a CSP is consistent by verifying that all constraints are satisfied and no domain is empty. It's used to validate the current state of the CSP before or after propagation operations.

```
function ConsistencyCheck(CSP):
    for each constraint c:
        if not c.is_satisfiable():
            return False
    return True
```

### **Consistency Restoration**

**Definition 14 (Consistency Restoration):**
Restore consistency after constraint additions or modifications.

**Algorithm 15 (Consistency Restoration):**

This algorithm restores consistency after adding new constraints to a CSP. It applies appropriate propagation algorithms to ensure the CSP remains consistent with the new constraints, potentially reducing domains.

```
function RestoreConsistency(CSP, new_constraints):
    for each new constraint c:
        if not c.is_satisfiable():
            return False
        // Propagate c
        if not c.propagate():
            return False
    return True
```

## Advanced Propagation Techniques

### **Singleton Arc Consistency**

**Definition 15 (Singleton Arc Consistency):**
A CSP is singleton arc consistent if for every variable xᵢ and every value a ∈ Dᵢ, the CSP with xᵢ = {a} is arc consistent.

**Algorithm 16 (Singleton AC):**

This algorithm establishes singleton arc consistency by temporarily assigning each value to each variable and checking if the resulting CSP is arc consistent. It's a stronger form of consistency that can detect more dead ends.

```
function SingletonAC(CSP):
    for each variable xᵢ:
        for each value a in Dᵢ:
            temp_domain = Dᵢ.copy()
            Dᵢ = {a}
            if not AC3(CSP):
                temp_domain.remove(a)
            Dᵢ = temp_domain
    return True
```

### **Relational Arc Consistency**

**Definition 16 (Relational Arc Consistency):**
A constraint c is relationally arc consistent if for every variable xᵢ in var(c) and every value a ∈ Dᵢ, there exists a tuple in rel(c) that includes a and is consistent with all other constraints.

**Algorithm 17 (Relational AC):**

This algorithm establishes relational arc consistency for complex constraints by ensuring that each value in each variable's domain has at least one support in the constraint's relation. It's particularly useful for table constraints and other complex constraint types.

```
function RelationalAC(constraint c):
    for each variable xᵢ in var(c):
        for each value a in Dᵢ:
            if no tuple in rel(c) with a in position of xᵢ is consistent:
                Dᵢ.remove(a)
                if Dᵢ is empty:
                    return False
    return True
```

### **Consistency in Soft Constraints**

**Definition 17 (Soft Arc Consistency):**
For soft constraints with weights, maintain consistency while minimizing total weight of violated constraints.

**Algorithm 18 (Soft AC):**

This algorithm establishes soft arc consistency for constraint satisfaction problems with soft constraints. It considers the cost of constraint violations and maintains consistency while minimizing the total cost of violations.

```
function SoftAC(soft_CSP):
    for each constraint c with weight w(c):
        for each variable xᵢ in var(c):
            for each value a in Dᵢ:
                if cost of extending a exceeds threshold:
                    Dᵢ.remove(a)
                    if Dᵢ is empty:
                        return False
    return True
```

---

**Consistency and propagation form the foundation of efficient constraint programming, enabling powerful inference and search space reduction.**
