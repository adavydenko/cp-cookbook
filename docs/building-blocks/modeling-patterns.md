# Modeling Patterns in Constraint Programming

Modeling patterns are reusable approaches for structuring constraint programming problems. These patterns provide templates for common problem types and help students recognize problem structures and apply appropriate modeling techniques.

## 🏗️ Assignment Patterns

### **1. One-to-One Assignment**
One-to-one assignment patterns match entities to resources where each entity is assigned to exactly one resource and each resource is assigned to at most one entity. This pattern is fundamental for matching problems like job assignment or team formation.

This function implements a one-to-one assignment pattern where each entity is assigned to exactly one resource and each resource is assigned to at most one entity. It creates binary assignment variables and enforces the assignment constraints using sum constraints.

```python
def one_to_one_assignment(model, entities, resources):
    """Model one-to-one assignment between entities and resources"""
    
    # Create assignment variables: entity -> resource
    assignments = {}
    for entity in entities:
        for resource in resources:
            assignments[(entity, resource)] = model.NewBoolVar(f'assign_{entity}_to_{resource}')
    
    # Each entity assigned to exactly one resource
    for entity in entities:
        entity_assignments = [assignments[(entity, resource)] for resource in resources]
        model.Add(sum(entity_assignments) == 1)
    
    # Each resource assigned to at most one entity
    for resource in resources:
        resource_assignments = [assignments[(entity, resource)] for entity in entities]
        model.Add(sum(resource_assignments) <= 1)
    
    return assignments
```

### **2. Many-to-One Assignment**
Many-to-one assignment patterns allow multiple entities to be assigned to the same resource while maintaining capacity constraints. This pattern is common in resource allocation problems where resources have limited capacity.

This function implements a many-to-one assignment pattern where multiple entities can be assigned to the same resource while respecting capacity constraints. It extends the one-to-one pattern to handle resource capacity limitations.

```python
def many_to_one_assignment(model, entities, resources, capacities):
    """Model many-to-one assignment with capacity constraints"""
    
    # Create assignment variables
    assignments = {}
    for entity in entities:
        for resource in resources:
            assignments[(entity, resource)] = model.NewBoolVar(f'assign_{entity}_to_{resource}')
    
    # Each entity assigned to exactly one resource
    for entity in entities:
        entity_assignments = [assignments[(entity, resource)] for resource in resources]
        model.Add(sum(entity_assignments) == 1)
    
    # Resource capacity constraints
    for resource in resources:
        resource_assignments = [assignments[(entity, resource)] for entity in entities]
        model.Add(sum(resource_assignments) <= capacities[resource])
    
    return assignments
```

### **3. Preference-Based Assignment**
Preference-based assignment patterns incorporate preferences or costs into assignment decisions. This pattern allows modeling of assignment problems where different assignments have different values or costs.

This function implements a preference-based assignment pattern that incorporates preferences or costs into assignment decisions. It creates an objective function based on preferences to optimize the assignment quality.

```python
def preference_based_assignment(model, entities, resources, preferences):
    """Model assignment with preferences and costs"""
    
    # Create assignment variables
    assignments = {}
    for entity in entities:
        for resource in resources:
            assignments[(entity, resource)] = model.NewBoolVar(f'assign_{entity}_to_{resource}')
    
    # Assignment constraints
    for entity in entities:
        entity_assignments = [assignments[(entity, resource)] for resource in resources]
        model.Add(sum(entity_assignments) == 1)
    
    # Create objective function based on preferences
    objective_terms = []
    for entity in entities:
        for resource in resources:
            if (entity, resource) in preferences:
                objective_terms.append(preferences[(entity, resource)] * assignments[(entity, resource)])
    
    model.Maximize(sum(objective_terms))
    
    return assignments
```

## 📅 Scheduling Patterns

### **1. Task Scheduling**
Task scheduling patterns model problems where tasks must be scheduled with resource constraints and precedence relationships. This pattern is fundamental for project scheduling and resource allocation problems.

This function implements a task scheduling pattern that models problems where tasks must be scheduled with resource constraints and precedence relationships. It creates task variables and enforces scheduling constraints for project management and resource allocation.

```python
def task_scheduling_pattern(model, tasks, resources, precedences):
    """Model task scheduling with resource and precedence constraints"""
    
    # Create task variables
    task_vars = {}
    for task in tasks:
        task_vars[task] = {
            'start': model.NewIntVar(0, 1000, f'start_{task}'),
            'end': model.NewIntVar(0, 1000, f'end_{task}'),
            'assigned': model.NewBoolVar(f'assigned_{task}')
        }
    
    # Task duration constraints
    for task in tasks:
        model.Add(task_vars[task]['end'] == task_vars[task]['start'] + task.duration)
    
    # Precedence constraints
    for pred, succ in precedences:
        model.Add(task_vars[succ]['start'] >= task_vars[pred]['end'])
    
    # Resource capacity constraints
    task_intervals = []
    resource_requirements = []
    
    for task in tasks:
        interval = model.NewOptionalIntervalVar(
            task_vars[task]['start'],
            task.duration,
            task_vars[task]['end'],
            task_vars[task]['assigned'],
            f'interval_{task}'
        )
        task_intervals.append(interval)
        resource_requirements.append(task.resource_need)
    
    model.AddCumulative(task_intervals, resource_requirements, resources['capacity'])
    
    return task_vars
```

### **2. Shift Scheduling**
Shift scheduling patterns model workforce scheduling problems where employees must be assigned to shifts with various constraints. This pattern handles complex scheduling requirements like minimum rest periods and skill requirements.

```python
def shift_scheduling_pattern(model, employees, shifts, requirements):
    """Model shift scheduling with employee and shift constraints"""
    
    # Create assignment variables
    assignments = {}
    for employee in employees:
        for shift in shifts:
            assignments[(employee, shift)] = model.NewBoolVar(f'assign_{employee}_to_{shift}')
    
    # Each shift must be covered
    for shift in shifts:
        shift_assignments = [assignments[(employee, shift)] for employee in employees]
        model.Add(sum(shift_assignments) >= requirements[shift]['min_employees'])
        model.Add(sum(shift_assignments) <= requirements[shift]['max_employees'])
    
    # Employee constraints
    for employee in employees:
        # Maximum shifts per employee
        employee_assignments = [assignments[(employee, shift)] for shift in shifts]
        model.Add(sum(employee_assignments) <= employee.max_shifts)
        
        # Minimum rest between shifts
        for i, shift1 in enumerate(shifts):
            for j, shift2 in enumerate(shifts):
                if j > i and shift2.start_time - shift1.end_time < employee.min_rest:
                    model.Add(assignments[(employee, shift1)] + assignments[(employee, shift2)] <= 1)
    
    return assignments
```

### **3. Resource-Constrained Scheduling**
Resource-constrained scheduling patterns handle problems where tasks compete for limited resources. This pattern is essential for project management and manufacturing scheduling.

```python
def resource_constrained_scheduling(model, tasks, resources, resource_requirements):
    """Model resource-constrained scheduling"""
    
    # Create task variables
    task_vars = {}
    for task in tasks:
        task_vars[task] = {
            'start': model.NewIntVar(0, 1000, f'start_{task}'),
            'end': model.NewIntVar(0, 1000, f'end_{task}'),
            'assigned': model.NewBoolVar(f'assigned_{task}')
        }
    
    # Task duration constraints
    for task in tasks:
        model.Add(task_vars[task]['end'] == task_vars[task]['start'] + task.duration)
    
    # Resource constraints for each resource type
    for resource_type in resources:
        task_intervals = []
        resource_requirements_list = []
        
        for task in tasks:
            if resource_type in resource_requirements[task]:
                interval = model.NewOptionalIntervalVar(
                    task_vars[task]['start'],
                    task.duration,
                    task_vars[task]['end'],
                    task_vars[task]['assigned'],
                    f'interval_{task}_{resource_type}'
                )
                task_intervals.append(interval)
                resource_requirements_list.append(resource_requirements[task][resource_type])
        
        model.AddCumulative(task_intervals, resource_requirements_list, resources[resource_type]['capacity'])
    
    return task_vars
```

## 🚚 Routing Patterns

### **1. Traveling Salesman Problem**
TSP patterns model problems where a salesman must visit all cities exactly once and return to the starting city. This pattern is fundamental for routing and sequencing problems.

```python
def tsp_pattern(model, cities, distances):
    """Model Traveling Salesman Problem with Circuit constraint"""
    
    # Create circuit variables
    circuit_vars = {}
    for i, city1 in enumerate(cities):
        for j, city2 in enumerate(cities):
            if i != j:
                circuit_vars[(i, j)] = model.NewBoolVar(f'arc_{i}_{j}')
    
    # Circuit constraint
    model.AddCircuit(circuit_vars)
    
    # Create objective function
    objective_terms = []
    for i, city1 in enumerate(cities):
        for j, city2 in enumerate(cities):
            if i != j and (i, j) in circuit_vars:
                objective_terms.append(distances[i][j] * circuit_vars[(i, j)])
    
    model.Minimize(sum(objective_terms))
    
    return circuit_vars
```

### **2. Vehicle Routing Problem**
VRP patterns model problems where multiple vehicles must visit customers with capacity and time constraints. This pattern extends TSP to handle multiple vehicles and complex constraints.

```python
def vrp_pattern(model, vehicles, customers, capacity, time_windows):
    """Model Vehicle Routing Problem with capacity and time constraints"""
    
    # Create routing variables
    routing_vars = {}
    for vehicle in vehicles:
        for customer in customers:
            routing_vars[(vehicle, customer)] = model.NewBoolVar(f'route_{vehicle}_{customer}')
    
    # Each customer visited by exactly one vehicle
    for customer in customers:
        customer_assignments = [routing_vars[(vehicle, customer)] for vehicle in vehicles]
        model.Add(sum(customer_assignments) == 1)
    
    # Vehicle capacity constraints
    for vehicle in vehicles:
        vehicle_assignments = [routing_vars[(vehicle, customer)] for customer in customers]
        total_demand = sum(customer.demand * routing_vars[(vehicle, customer)] for customer in customers)
        model.Add(total_demand <= capacity[vehicle])
    
    # Time window constraints
    for vehicle in vehicles:
        for customer in customers:
            if customer in time_windows:
                start_time = model.NewIntVar(0, 1000, f'start_{vehicle}_{customer}')
                model.Add(start_time >= time_windows[customer]['earliest'])
                model.Add(start_time <= time_windows[customer]['latest'])
    
    return routing_vars
```

### **3. Pickup and Delivery**
Pickup and delivery patterns model problems where items must be picked up and delivered with precedence constraints. This pattern is common in logistics and transportation problems.

```python
def pickup_delivery_pattern(model, vehicles, requests, capacity):
    """Model pickup and delivery with precedence constraints"""
    
    # Create assignment variables
    assignments = {}
    for vehicle in vehicles:
        for request in requests:
            assignments[(vehicle, request)] = model.NewBoolVar(f'assign_{vehicle}_{request}')
    
    # Each request assigned to exactly one vehicle
    for request in requests:
        request_assignments = [assignments[(vehicle, request)] for vehicle in vehicles]
        model.Add(sum(request_assignments) == 1)
    
    # Precedence constraints: pickup before delivery
    for vehicle in vehicles:
        for request in requests:
            pickup_time = model.NewIntVar(0, 1000, f'pickup_{vehicle}_{request}')
            delivery_time = model.NewIntVar(0, 1000, f'delivery_{vehicle}_{request}')
            
            # Pickup must be before delivery
            model.Add(delivery_time >= pickup_time + request.service_time)
    
    # Vehicle capacity constraints
    for vehicle in vehicles:
        vehicle_assignments = [assignments[(vehicle, request)] for request in requests]
        total_demand = sum(request.demand * assignments[(vehicle, request)] for request in requests)
        model.Add(total_demand <= capacity[vehicle])
    
    return assignments
```

## 📦 Packing Patterns

### **1. Bin Packing**
Bin packing patterns model problems where items must be packed into bins with capacity constraints. This pattern is fundamental for resource allocation and container loading problems.

```python
def bin_packing_pattern(model, items, bins, capacities):
    """Model bin packing with capacity constraints"""
    
    # Create assignment variables
    assignments = {}
    for item in items:
        for bin in bins:
            assignments[(item, bin)] = model.NewBoolVar(f'pack_{item}_in_{bin}')
    
    # Each item packed in exactly one bin
    for item in items:
        item_assignments = [assignments[(item, bin)] for bin in bins]
        model.Add(sum(item_assignments) == 1)
    
    # Bin capacity constraints
    for bin in bins:
        bin_assignments = [assignments[(item, bin)] for item in items]
        total_size = sum(item.size * assignments[(item, bin)] for item in items)
        model.Add(total_size <= capacities[bin])
    
    return assignments
```

### **2. Knapsack Problem**
Knapsack patterns model problems where items with values and weights must be selected to maximize value within weight constraints. This pattern is common in resource allocation and portfolio optimization.

```python
def knapsack_pattern(model, items, capacity):
    """Model knapsack problem with value maximization"""
    
    # Create selection variables
    selections = {}
    for item in items:
        selections[item] = model.NewBoolVar(f'select_{item}')
    
    # Capacity constraint
    total_weight = sum(item.weight * selections[item] for item in items)
    model.Add(total_weight <= capacity)
    
    # Objective: maximize value
    total_value = sum(item.value * selections[item] for item in items)
    model.Maximize(total_value)
    
    return selections
```

### **3. 3D Packing**
3D packing patterns model problems where items must be packed in 3D containers with spatial constraints. This pattern handles complex packing problems with geometric constraints.

```python
def 3d_packing_pattern(model, items, container, dimensions):
    """Model 3D packing with spatial constraints"""
    
    # Create position variables
    positions = {}
    for item in items:
        positions[item] = {
            'x': model.NewIntVar(0, dimensions['width'], f'x_{item}'),
            'y': model.NewIntVar(0, dimensions['height'], f'y_{item}'),
            'z': model.NewIntVar(0, dimensions['depth'], f'z_{item}')
        }
    
    # Spatial constraints
    for item1 in items:
        for item2 in items:
            if item1 != item2:
                # No overlap constraint
                model.Add(
                    positions[item1]['x'] + item1.width <= positions[item2]['x'] or
                    positions[item2]['x'] + item2.width <= positions[item1]['x'] or
                    positions[item1]['y'] + item1.height <= positions[item2]['y'] or
                    positions[item2]['y'] + item2.height <= positions[item1]['y'] or
                    positions[item1]['z'] + item1.depth <= positions[item2]['z'] or
                    positions[item2]['z'] + item2.depth <= positions[item1]['z']
                )
    
    return positions
```

## 🎓 Best Practices

### **1. Pattern Selection**
- **Assignment Patterns**: Best for matching and allocation problems
- **Scheduling Patterns**: Effective for time-based resource allocation
- **Routing Patterns**: Suitable for transportation and sequencing problems
- **Packing Patterns**: Optimal for resource allocation and container problems

### **2. Implementation Guidelines**
- **Start Simple**: Begin with basic patterns before adding complexity
- **Test Incrementally**: Validate patterns on small instances first
- **Combine Patterns**: Use multiple patterns together for complex problems
- **Document Assumptions**: Clearly state pattern assumptions and limitations

### **3. Common Pitfalls**
- **Pattern Mismatch**: Using inappropriate patterns for problem type
- **Over-Complexity**: Adding unnecessary complexity to simple problems
- **Poor Constraints**: Inadequate constraint modeling
- **Performance Issues**: Ignoring computational complexity of patterns

---

**Modeling patterns provide the foundation for effective constraint programming - they enable students to recognize problem structures and apply appropriate modeling techniques efficiently!**
