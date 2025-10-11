# Constraint Satisfaction Algorithms

This document provides a comprehensive treatment of classic constraint satisfaction algorithms, their properties, complexity analysis, and implementation details.

## 📋 Table of Contents

1. [Classic CSP Algorithms](#classic-csp-algorithms)
2. [Consistency Algorithms](#consistency-algorithms)
3. [Search Algorithms](#search-algorithms)
4. [Hybrid Algorithms](#hybrid-algorithms)
5. [Optimization Algorithms](#optimization-algorithms)
6. [Parallel Algorithms](#parallel-algorithms)
7. [Advanced Algorithms](#advanced-algorithms)

## Classic CSP Algorithms

### **Backtracking Algorithm**

**Algorithm 1 (Basic Backtracking):**

This is the fundamental backtracking algorithm that systematically explores the search space by assigning values to variables and backtracking when constraints are violated. It uses a recursive approach to build complete assignments one variable at a time.

```
function Backtrack(assignment, CSP):
    if assignment is complete:
        return assignment
    
    var = SelectUnassignedVariable(assignment, CSP)
    for each value in OrderDomainValues(var, assignment, CSP):
        if value is consistent with assignment:
            assignment.add(var = value)
            result = Backtrack(assignment, CSP)
            if result ≠ failure:
                return result
            assignment.remove(var)
    return failure
```

**Properties:**
- **Completeness:** Yes (if solution exists, will find it)
- **Time Complexity:** O(dⁿ) where d is domain size, n is variables
- **Space Complexity:** O(n) for recursion depth
- **Optimality:** Finds first solution (not necessarily best)

**Theorem 1 (Backtracking Correctness):**
Backtracking is sound and complete for finite CSPs.

### **Backtracking with Forward Checking**

**Algorithm 2 (Forward Checking):**

This enhanced backtracking algorithm incorporates forward checking to immediately remove values from unassigned variables that become inconsistent after each assignment. The ForwardCheck function validates that all unassigned variables still have valid values.

```
function BacktrackFC(assignment, CSP):
    if assignment is complete:
        return assignment
    
    var = SelectUnassignedVariable(assignment, CSP)
    for each value in OrderDomainValues(var, assignment, CSP):
        assignment.add(var = value)
        
        // Forward check
        if ForwardCheck(assignment, CSP):
            result = BacktrackFC(assignment, CSP)
            if result ≠ failure:
                return result
        
        assignment.remove(var)
        // Restore domains
        RestoreDomains(CSP)
    return failure

function ForwardCheck(assignment, CSP):
    for each unassigned variable xⱼ:
        for each value b in Dⱼ:
            if not consistent(assignment ∪ {xⱼ = b}):
                Dⱼ.remove(b)
                if Dⱼ is empty:
                    return False
    return True
```

**Properties:**
- **Completeness:** Yes
- **Time Complexity:** O(dⁿ) worst case, often much better
- **Space Complexity:** O(n) + space for domain storage
- **Advantage:** Early detection of dead ends

### **Backtracking with Arc Consistency**

**Algorithm 3 (AC Backtracking):**

This algorithm applies arc consistency checking before each recursive call using AC3. It filters out inconsistent values from domains, potentially reducing the search space and improving efficiency compared to basic backtracking.

```
function BacktrackAC(assignment, CSP):
    if assignment is complete:
        return assignment
    
    // Apply arc consistency
    if not AC3(CSP):
        return failure
    
    var = SelectUnassignedVariable(assignment, CSP)
    for each value in OrderDomainValues(var, assignment, CSP):
        assignment.add(var = value)
        result = BacktrackAC(assignment, CSP)
        if result ≠ failure:
            return result
        assignment.remove(var)
    return failure
```

**Properties:**
- **Completeness:** Yes
- **Time Complexity:** O(ed³ + dⁿ) where e is number of edges
- **Advantage:** Stronger pruning than forward checking

## Consistency Algorithms

### **AC-3 Algorithm**

**Algorithm 4 (AC-3):**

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

**Properties:**
- **Time Complexity:** O(ed³) where e is edges, d is domain size
- **Space Complexity:** O(e) for queue
- **Correctness:** Achieves arc consistency

**Theorem 2 (AC-3 Correctness):**
AC-3 correctly establishes arc consistency and terminates.

### **AC-4 Algorithm**

**Algorithm 5 (AC-4):**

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

**Properties:**
- **Time Complexity:** O(ed²) where e is edges, d is domain size
- **Space Complexity:** O(ed) for support sets
- **Advantage:** Optimal time complexity for arc consistency

### **AC-6 Algorithm**

**Algorithm 6 (AC-6):**

This algorithm improves upon AC-4 by using a more efficient data structure for tracking supports. It maintains a list of supports for each value and only processes arcs when supports are actually lost, reducing computational overhead.

```
function AC6(CSP):
    // Initialize support sets (one support per value)
    for each constraint c(xᵢ, xⱼ):
        for each a in Dᵢ:
            S[(xᵢ, a)] = find_first_support(a, xⱼ, c)
            if S[(xᵢ, a)] ≠ null:
                counter[(xⱼ, S[(xᵢ, a)])]++
            else:
                queue.enqueue((xᵢ, a))
    
    // Propagate deletions
    while queue is not empty:
        (xⱼ, b) = queue.dequeue()
        for each (xᵢ, a) such that S[(xᵢ, a)] = b:
            if find_next_support(a, xⱼ, c, b) ≠ null:
                S[(xᵢ, a)] = new_support
                counter[(xⱼ, new_support)]++
            else:
                queue.enqueue((xᵢ, a))
    
    return True
```

**Properties:**
- **Time Complexity:** O(ed²) worst case, often better
- **Space Complexity:** O(ed) for support sets
- **Advantage:** Lazy support computation

## Search Algorithms

### **Maintaining Arc Consistency (MAC)**

**Algorithm 7 (MAC):**

This algorithm combines backtracking with maintaining arc consistency (MAC). It applies arc consistency at each node and restores domains when backtracking, ensuring that the search space remains arc consistent throughout the search process.

```
function MAC(assignment, CSP):
    if assignment is complete:
        return assignment
    
    // Apply arc consistency
    if not AC3(CSP):
        return failure
    
    var = SelectUnassignedVariable(assignment, CSP)
    for each value in OrderDomainValues(var, assignment, CSP):
        assignment.add(var = value)
        result = MAC(assignment, CSP)
        if result ≠ failure:
            return result
        assignment.remove(var)
        // Restore domains
        RestoreDomains(CSP)
    return failure
```

**Properties:**
- **Completeness:** Yes
- **Time Complexity:** O(ed³ + dⁿ) worst case
- **Advantage:** Strongest consistency maintenance during search

### **Conflict-Directed Backjumping**

**Algorithm 8 (Conflict-Directed Backjumping):**

This intelligent backtracking algorithm jumps back to the source of conflicts instead of chronologically backtracking. It maintains a conflict set for each variable to identify which previous assignments caused the current failure.

```
function CBJ(assignment, CSP):
    if assignment is complete:
        return assignment
    
    var = SelectUnassignedVariable(assignment, CSP)
    conflict_set = {}
    
    for each value in OrderDomainValues(var, assignment, CSP):
        assignment.add(var = value)
        
        if consistent(assignment):
            result = CBJ(assignment, CSP)
            if result ≠ failure:
                return result
        else:
            conflict_set = conflict_set ∪ {var}
        
        assignment.remove(var)
    
    // Backjump to most recent variable in conflict set
    if conflict_set is not empty:
        backjump_to = max(conflict_set)
        return backjump_to
    else:
        return failure
```

**Properties:**
- **Completeness:** Yes
- **Time Complexity:** O(dⁿ) worst case, often much better
- **Advantage:** Avoids redundant search in failed subtrees

### **Dynamic Backtracking**

**Algorithm 9 (Dynamic Backtracking):**

This advanced backtracking algorithm maintains nogood sets to avoid repeating the same mistakes. It learns from failures by recording incompatible value combinations and uses this information to guide future search decisions.

```
function DynamicBacktrack(assignment, CSP):
    if assignment is complete:
        return assignment
    
    var = SelectUnassignedVariable(assignment, CSP)
    for each value in OrderDomainValues(var, assignment, CSP):
        assignment.add(var = value)
        
        if consistent(assignment):
            result = DynamicBacktrack(assignment, CSP)
            if result ≠ failure:
                return result
        else:
            // Record nogood
            nogood = extract_nogood(assignment)
            add_nogood(nogood)
        
        assignment.remove(var)
    
    return failure
```

**Properties:**
- **Completeness:** Yes
- **Time Complexity:** O(dⁿ) worst case
- **Advantage:** Learns from failures to avoid repeating them

## Hybrid Algorithms

### **Local Search for CSP**

**Algorithm 10 (Min-Conflicts):**

This local search algorithm starts with a complete assignment and iteratively improves it by selecting variables that violate constraints and assigning them values that minimize the number of conflicts. It's particularly effective for constraint satisfaction problems.

```
function MinConflicts(CSP, max_steps):
    assignment = generate_random_assignment(CSP)
    
    for step = 1 to max_steps:
        if assignment is solution:
            return assignment
        
        // Select conflicted variable
        conflicted_vars = {x | x has constraint violations}
        if conflicted_vars is empty:
            return assignment
        
        var = random.choice(conflicted_vars)
        
        // Choose value that minimizes conflicts
        best_value = argmin_{v ∈ D_var} count_conflicts(assignment ∪ {var = v})
        assignment[var] = best_value
    
    return failure
```

**Properties:**
- **Completeness:** No (may not find solution)
- **Time Complexity:** O(max_steps × n × d)
- **Advantage:** Very fast for many problems

### **Hybrid Search**

**Algorithm 11 (Hybrid Search):**

This algorithm combines local search with systematic search. It first uses local search to find a good initial assignment, then switches to systematic backtracking to find an exact solution or prove unsatisfiability.

```
function HybridSearch(CSP):
    // Phase 1: Local search
    assignment = MinConflicts(CSP, max_steps)
    if assignment is solution:
        return assignment
    
    // Phase 2: Systematic search
    return BacktrackAC(assignment, CSP)
```

**Properties:**
- **Completeness:** Yes
- **Time Complexity:** O(max_steps × n × d + dⁿ)
- **Advantage:** Combines speed of local search with completeness of systematic search

## Optimization Algorithms

### **Branch and Bound for COP**

**Algorithm 12 (Branch and Bound):**

This optimization algorithm maintains the best solution found so far and prunes branches that cannot improve upon it. It uses lower bounds to determine when a branch should be abandoned, making it efficient for optimization problems.

```
function BranchAndBound(assignment, CSP, objective, best_solution):
    if assignment is complete:
        if objective(assignment) < objective(best_solution):
            return assignment
        return best_solution
    
    // Prune if bound is worse than best
    if LowerBound(assignment, CSP, objective) ≥ objective(best_solution):
        return best_solution
    
    var = SelectVariable(assignment, CSP)
    for each value in OrderValues(var, assignment, CSP):
        assignment.add(var = value)
        if consistent(assignment):
            best_solution = BranchAndBound(assignment, CSP, objective, best_solution)
        assignment.remove(var)
    return best_solution
```

**Properties:**
- **Completeness:** Yes (finds optimal solution)
- **Time Complexity:** O(dⁿ) worst case
- **Advantage:** Guarantees optimal solution

### **Iterative Improvement**

**Algorithm 13 (Iterative Improvement):**

This local search algorithm starts with an initial assignment and iteratively improves it by making small changes that reduce the objective function. It continues until no improving move can be found, potentially reaching a local optimum.

```
function IterativeImprovement(CSP, initial_assignment):
    current = initial_assignment
    improved = True
    
    while improved:
        improved = False
        for each variable x:
            for each value v in D_x:
                new_assignment = current.copy()
                new_assignment[x] = v
                if objective(new_assignment) < objective(current):
                    current = new_assignment
                    improved = True
                    break
            if improved:
                break
    
    return current
```

**Properties:**
- **Completeness:** No (may get stuck in local optimum)
- **Time Complexity:** O(n × d × iterations)
- **Advantage:** Fast improvement from good starting point

## Parallel Algorithms

### **Parallel Backtracking**

**Algorithm 14 (Parallel Backtracking):**

This algorithm distributes the search across multiple processors by dividing the search space into branches. Each processor works on a different branch independently, and the first processor to find a solution returns it.

```
function ParallelBacktrack(CSP, num_processors):
    // Divide search space
    branches = DivideSearchSpace(CSP, num_processors)
    
    // Assign branches to processors
    for i = 1 to num_processors:
        spawn Backtrack(branches[i], CSP)
    
    // Collect results
    for each processor:
        result = wait_for_result()
        if result ≠ failure:
            return result
    return failure
```

**Properties:**
- **Completeness:** Yes
- **Time Complexity:** O(dⁿ / num_processors) ideal case
- **Advantage:** Linear speedup with number of processors

### **Work Stealing**

**Algorithm 15 (Work Stealing):**

This work-stealing algorithm allows idle processors to steal work from busy processors. Each processor maintains its own work queue, and when empty, it attempts to steal work from other processors to maintain load balance.

```
function WorkStealing(CSP):
    // Each processor maintains a work queue
    while not all_processors_done:
        if my_queue is empty:
            // Steal work from another processor
            work = steal_work()
            if work ≠ null:
                process(work)
        else:
            work = my_queue.dequeue()
            process(work)
```

**Properties:**
- **Completeness:** Yes
- **Time Complexity:** O(dⁿ / num_processors) with good load balancing
- **Advantage:** Dynamic load balancing

## Advanced Algorithms

### **Constraint Programming with Learning**

**Algorithm 16 (CP with Learning):**

This algorithm incorporates learning mechanisms to avoid repeating the same mistakes. It maintains nogood sets and uses them to guide the search, potentially learning new constraints that help prune the search space more effectively.

```
function CPLearning(assignment, CSP):
    if assignment is complete:
        return assignment
    
    var = SelectUnassignedVariable(assignment, CSP)
    for each value in OrderDomainValues(var, assignment, CSP):
        assignment.add(var = value)
        
        if consistent(assignment):
            result = CPLearning(assignment, CSP)
            if result ≠ failure:
                return result
        else:
            // Learn nogood
            nogood = extract_nogood(assignment)
            add_nogood(nogood)
            // Apply nogood propagation
            if not propagate_nogood(nogood):
                return failure
        
        assignment.remove(var)
    return failure
```

**Properties:**
- **Completeness:** Yes
- **Time Complexity:** O(dⁿ) worst case, often much better
- **Advantage:** Learns from failures to improve future search

### **Stochastic Local Search**

**Algorithm 17 (Stochastic Local Search):**

This metaheuristic algorithm uses randomization to escape local optima. It occasionally accepts worse solutions to explore different regions of the search space, helping to find better solutions than pure local search.

```
function StochasticLocalSearch(CSP, max_iterations):
    assignment = generate_random_assignment(CSP)
    
    for iteration = 1 to max_iterations:
        if assignment is solution:
            return assignment
        
        // Select variable to modify
        var = select_variable(assignment, CSP)
        
        // Select value (with some randomness)
        value = select_value(var, assignment, CSP)
        assignment[var] = value
        
        // Optional: Apply local optimization
        assignment = local_optimize(assignment, CSP)
    
    return failure
```

**Properties:**
- **Completeness:** No (probabilistic)
- **Time Complexity:** O(max_iterations × n × d)
- **Advantage:** Can escape local optima through randomness

### **Genetic Algorithm for CSP**

**Algorithm 18 (Genetic Algorithm):**

This evolutionary algorithm maintains a population of solutions and evolves them through selection, crossover, and mutation operations. It uses principles from natural evolution to explore the search space and find good solutions.

```
function GeneticAlgorithm(CSP, population_size, generations):
    population = generate_random_population(population_size)
    
    for generation = 1 to generations:
        // Selection
        parents = select_parents(population)
        
        // Crossover
        offspring = crossover(parents)
        
        // Mutation
        offspring = mutate(offspring)
        
        // Evaluation
        for each individual in offspring:
            fitness = evaluate(individual, CSP)
        
        // Replacement
        population = replace(population, offspring)
    
    return best_individual(population)
```

**Properties:**
- **Completeness:** No (probabilistic)
- **Time Complexity:** O(generations × population_size × n × d)
- **Advantage:** Can handle complex fitness landscapes

---

**These algorithms form the foundation of constraint programming, providing different trade-offs between completeness, efficiency, and optimality.**
