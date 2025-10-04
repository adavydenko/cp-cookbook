# Search Theory in Constraint Programming

This document explores the theoretical foundations of search algorithms in constraint programming, covering backtracking, search spaces, heuristics, and optimization techniques.

## 📋 Table of Contents

1. [Search Space Theory](#search-space-theory)
2. [Backtracking Algorithms](#backtracking-algorithms)
3. [Search Heuristics](#search-heuristics)
4. [Search Strategies](#search-strategies)
5. [Optimization Search](#optimization-search)
6. [Parallel Search](#parallel-search)
7. [Advanced Search Techniques](#advanced-search-techniques)

## Search Space Theory

### **Search Tree Structure**

**Definition 1 (Search Tree):**
For a CSP P = (X, D, C), the search tree T = (V, E) is defined as:
- **Nodes:** V = {partial assignments}
- **Edges:** E = {(A, A') | A' extends A by assigning one more variable}
- **Root:** Empty assignment ∅
- **Leaves:** Complete assignments (solutions or failures)

**Definition 2 (Search Tree Properties):**
- **Depth:** Maximum depth = |X| (number of variables)
- **Branching Factor:** Average number of children per node
- **Size:** Upper bound = ∏|Dᵢ| (Cartesian product of domains)

**Theorem 1 (Search Space Size):**
The search space size is at most ∏ᵢ₌₁ⁿ |Dᵢ| where n is the number of variables.

### **Search Space Analysis**

**Definition 3 (Search Space Density):**
The density of a search space is the ratio of solutions to total possible assignments.

**Definition 4 (Search Space Connectivity):**
The connectivity measures how many paths exist between any two nodes in the search tree.

**Definition 5 (Search Space Symmetry):**
Symmetries in the search space are bijections that preserve the structure of the problem.

### **Pruning and Filtering**

**Definition 6 (Pruning):**
Pruning removes branches from the search tree that cannot lead to solutions.

**Definition 7 (Filtering):**
Filtering removes values from domains that cannot participate in any solution.

**Theorem 2 (Pruning Effectiveness):**
Effective pruning can reduce search space from O(dⁿ) to O(d^k) where k < n.

## Backtracking Algorithms

### **Basic Backtracking**

**Algorithm 1 (Basic Backtracking):**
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

**Theorem 3 (Backtracking Complexity):**
Basic backtracking has time complexity O(dⁿ) in the worst case.

### **Backtracking with Consistency**

**Algorithm 2 (Backtracking with AC):**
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

**Theorem 4 (AC Backtracking Complexity):**
Backtracking with arc consistency often reduces search time significantly, though worst-case complexity remains O(dⁿ).

### **Backtracking with Forward Checking**

**Algorithm 3 (Forward Checking):**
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

### **Backtracking with Constraint Propagation**

**Algorithm 4 (Backtracking with Propagation):**
```
function BacktrackProp(assignment, CSP):
    if assignment is complete:
        return assignment
    
    // Apply constraint propagation
    if not Propagate(CSP):
        return failure
    
    var = SelectUnassignedVariable(assignment, CSP)
    for each value in OrderDomainValues(var, assignment, CSP):
        assignment.add(var = value)
        result = BacktrackProp(assignment, CSP)
        if result ≠ failure:
            return result
        assignment.remove(var)
        // Restore domains
        RestoreDomains(CSP)
    return failure
```

## Search Heuristics

### **Variable Ordering Heuristics**

**Definition 8 (Most Constrained Variable - MCV):**
Choose the variable with the smallest domain size.

**Algorithm 5 (MCV Selection):**
```
function SelectMCV(assignment, CSP):
    unassigned = {x | x not in assignment}
    return argmin_{x ∈ unassigned} |D_x|
```

**Theorem 5 (MCV Effectiveness):**
MCV reduces the branching factor, potentially reducing search time exponentially.

**Definition 9 (Most Constraining Variable):**
Choose the variable involved in the most constraints with unassigned variables.

**Algorithm 6 (Most Constraining Selection):**
```
function SelectMostConstraining(assignment, CSP):
    unassigned = {x | x not in assignment}
    return argmax_{x ∈ unassigned} |{c | x ∈ var(c) and var(c) ∩ unassigned ≠ {x}}|
```

**Definition 10 (Degree Heuristic):**
Choose the variable connected to the most unassigned variables.

**Algorithm 7 (Degree Selection):**
```
function SelectDegree(assignment, CSP):
    unassigned = {x | x not in assignment}
    return argmax_{x ∈ unassigned} |{y ∈ unassigned | constraint exists between x and y}|
```

### **Value Ordering Heuristics**

**Definition 11 (Least Constraining Value - LCV):**
Choose the value that eliminates the fewest choices for neighboring variables.

**Algorithm 8 (LCV Selection):**
```
function OrderLCV(var, assignment, CSP):
    values = D_var
    for each value v in values:
        count[v] = 0
        for each constraint c involving var:
            for each other variable x in var(c):
                if x not in assignment:
                    for each value u in D_x:
                        if not consistent({var = v, x = u}):
                            count[v]++
    return sort(values, key=lambda v: count[v])
```

**Definition 12 (Random Value Selection):**
Choose values randomly to avoid systematic bias.

**Algorithm 9 (Random Selection):**
```
function OrderRandom(var, assignment, CSP):
    values = D_var
    shuffle(values)
    return values
```

### **Combined Heuristics**

**Definition 13 (Tie-Breaking):**
When multiple variables have the same constraint count, use a secondary heuristic.

**Algorithm 10 (Combined Selection):**
```
function SelectCombined(assignment, CSP):
    unassigned = {x | x not in assignment}
    
    // Primary: Most constrained
    min_domain = min(|D_x| for x in unassigned)
    candidates = {x | |D_x| = min_domain}
    
    if |candidates| = 1:
        return candidates[0]
    
    // Secondary: Most constraining
    max_constraints = max(|constraints(x)| for x in candidates)
    candidates = {x | |constraints(x)| = max_constraints}
    
    if |candidates| = 1:
        return candidates[0]
    
    // Tertiary: Random
    return random.choice(candidates)
```

## Search Strategies

### **Depth-First Search**

**Definition 14 (DFS):**
Explore the search tree by going as deep as possible before backtracking.

**Algorithm 11 (DFS):**
```
function DFS(assignment, CSP):
    if assignment is complete:
        return assignment
    
    var = SelectVariable(assignment, CSP)
    for each value in OrderValues(var, assignment, CSP):
        assignment.add(var = value)
        if consistent(assignment):
            result = DFS(assignment, CSP)
            if result ≠ failure:
                return result
        assignment.remove(var)
    return failure
```

### **Breadth-First Search**

**Definition 15 (BFS):**
Explore all nodes at the current level before moving to the next level.

**Algorithm 12 (BFS):**
```
function BFS(CSP):
    queue = [empty_assignment]
    while queue is not empty:
        assignment = queue.dequeue()
        if assignment is complete:
            return assignment
        
        var = SelectVariable(assignment, CSP)
        for each value in OrderValues(var, assignment, CSP):
            new_assignment = assignment.copy()
            new_assignment.add(var = value)
            if consistent(new_assignment):
                queue.enqueue(new_assignment)
    return failure
```

### **Iterative Deepening**

**Definition 16 (Iterative Deepening):**
Combine the space efficiency of DFS with the completeness of BFS.

**Algorithm 13 (Iterative Deepening):**
```
function IterativeDeepening(CSP):
    for depth = 1 to |X|:
        result = LimitedDFS(empty_assignment, CSP, depth)
        if result ≠ failure:
            return result
    return failure

function LimitedDFS(assignment, CSP, limit):
    if assignment is complete:
        return assignment
    if |assignment| = limit:
        return failure
    
    var = SelectVariable(assignment, CSP)
    for each value in OrderValues(var, assignment, CSP):
        assignment.add(var = value)
        if consistent(assignment):
            result = LimitedDFS(assignment, CSP, limit)
            if result ≠ failure:
                return result
        assignment.remove(var)
    return failure
```

## Optimization Search

### **Branch and Bound**

**Definition 17 (Branch and Bound):**
For optimization problems, maintain the best solution found and prune branches that cannot improve it.

**Algorithm 14 (Branch and Bound):**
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

### **Best-First Search**

**Definition 18 (Best-First Search):**
Always expand the node with the best heuristic value.

**Algorithm 15 (Best-First Search):**
```
function BestFirst(CSP, heuristic):
    queue = PriorityQueue()
    queue.enqueue(empty_assignment, heuristic(empty_assignment))
    
    while queue is not empty:
        assignment = queue.dequeue()
        if assignment is complete:
            return assignment
        
        var = SelectVariable(assignment, CSP)
        for each value in OrderValues(var, assignment, CSP):
            new_assignment = assignment.copy()
            new_assignment.add(var = value)
            if consistent(new_assignment):
                queue.enqueue(new_assignment, heuristic(new_assignment))
    return failure
```

### **A* Search**

**Definition 19 (A* Search):**
Use f(n) = g(n) + h(n) where g(n) is the cost so far and h(n) is the heuristic estimate.

**Algorithm 16 (A* Search):**
```
function AStar(CSP, heuristic):
    queue = PriorityQueue()
    queue.enqueue(empty_assignment, heuristic(empty_assignment))
    
    while queue is not empty:
        assignment = queue.dequeue()
        if assignment is complete:
            return assignment
        
        var = SelectVariable(assignment, CSP)
        for each value in OrderValues(var, assignment, CSP):
            new_assignment = assignment.copy()
            new_assignment.add(var = value)
            if consistent(new_assignment):
                g = cost(new_assignment)
                h = heuristic(new_assignment)
                queue.enqueue(new_assignment, g + h)
    return failure
```

## Parallel Search

### **Parallel Backtracking**

**Definition 20 (Parallel Backtracking):**
Distribute search across multiple processors by assigning different branches to different processors.

**Algorithm 17 (Parallel Backtracking):**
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

### **Work Stealing**

**Definition 21 (Work Stealing):**
Idle processors steal work from busy processors.

**Algorithm 18 (Work Stealing):**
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

## Advanced Search Techniques

### **Local Search**

**Definition 22 (Local Search):**
Start with a complete assignment and iteratively improve it.

**Algorithm 19 (Local Search):**
```
function LocalSearch(CSP, initial_assignment):
    current = initial_assignment
    while not local_optimum(current):
        neighbors = generate_neighbors(current)
        best_neighbor = argmin(neighbors, key=objective)
        if objective(best_neighbor) < objective(current):
            current = best_neighbor
        else:
            break
    return current
```

### **Simulated Annealing**

**Definition 23 (Simulated Annealing):**
Accept worse solutions with decreasing probability to escape local optima.

**Algorithm 20 (Simulated Annealing):**
```
function SimulatedAnnealing(CSP, initial_assignment, temperature):
    current = initial_assignment
    while temperature > 0:
        neighbor = random_neighbor(current)
        delta = objective(neighbor) - objective(current)
        
        if delta < 0 or random() < exp(-delta/temperature):
            current = neighbor
        
        temperature *= cooling_rate
    return current
```

### **Genetic Algorithms**

**Definition 24 (Genetic Algorithm):**
Use evolutionary principles to evolve better solutions.

**Algorithm 21 (Genetic Algorithm):**
```
function GeneticAlgorithm(CSP, population_size):
    population = generate_random_population(population_size)
    
    while not termination_condition:
        // Selection
        parents = select_parents(population)
        
        // Crossover
        offspring = crossover(parents)
        
        // Mutation
        offspring = mutate(offspring)
        
        // Replacement
        population = replace(population, offspring)
    
    return best_individual(population)
```

### **Tabu Search**

**Definition 25 (Tabu Search):**
Maintain a list of recently visited solutions to avoid cycling.

**Algorithm 22 (Tabu Search):**
```
function TabuSearch(CSP, initial_assignment, tabu_size):
    current = initial_assignment
    tabu_list = []
    best = current
    
    while not termination_condition:
        neighbors = generate_neighbors(current)
        non_tabu = {n | n not in tabu_list}
        
        if non_tabu is not empty:
            next = argmin(non_tabu, key=objective)
        else:
            next = argmin(neighbors, key=objective)
        
        current = next
        tabu_list.append(current)
        if len(tabu_list) > tabu_size:
            tabu_list.pop(0)
        
        if objective(current) < objective(best):
            best = current
    
    return best
```

---

**Search theory provides the foundation for understanding and improving constraint programming algorithms, enabling the development of more efficient and effective solving techniques.**
