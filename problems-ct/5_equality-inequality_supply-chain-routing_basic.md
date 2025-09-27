### Problem 5: Essential Goods Supply Chain Route Selection

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: Equality and inequality constraints, constraint relationships, logical combinations

**🌍 Contemporary Context**: Supply chain disruptions from global events have highlighted the critical importance of resilient logistics networks. Companies are redesigning their supply chains to ensure essential goods can reach consumers even during disruptions, requiring careful balance between cost efficiency and reliability across multiple distribution routes.

**🔍 Problem Scenario**: A pharmaceutical company needs to select distribution routes from 3 regional warehouses to supply essential medications to 4 urban centers. Each route has different costs, delivery times, and reliability ratings. The company must ensure all urban centers receive supplies while balancing cost constraints and delivery time requirements.

**⚙️ Decision Variables**: 
- `route[i][j]` ∈ {0, 1}: whether to use route from warehouse i to urban center j
- Binary variables where 1 = route selected, 0 = route not selected
- i ∈ {1, 2, 3} (warehouses), j ∈ {1, 2, 3, 4} (urban centers)

**📋 Constraints**: 
- Each urban center must be supplied by exactly one warehouse: ∑(route[i][j]) = 1 for each j
- No warehouse can supply more than 2 urban centers: ∑(route[i][j]) ≤ 2 for each i
- At least one warehouse must be used: ∑∑(route[i][j]) ≥ 1
- High-priority urban center 1 must be supplied by warehouse 1 or 2 (not 3): route[3][1] = 0
- If warehouse 3 supplies any center, it must supply at least 2: ∑(route[3][j]) ≠ 1
- **Key CP Techniques**: Use equality constraints for coverage, inequality constraints for capacity, logical constraints for conditional requirements

**🎯 Objective**: Find any feasible route selection that ensures complete coverage

**📊 Sample Instance**: 
- 3 warehouses × 4 urban centers = 12 possible routes
- Each urban center covered exactly once: ∑(route[i][j]) = 1 for j = 1,2,3,4
- Warehouse capacity: ∑(route[i][j]) ≤ 2 for i = 1,2,3
- Priority constraint: route[3][1] = 0
- Warehouse 3 all-or-nothing: ∑(route[3][j]) ∈ {0, 2, 3, 4}

**🤔 Discussion Questions**:
1. How would you model backup route requirements for critical supplies?
2. What constraints would be needed to handle time-sensitive deliveries?
3. How could you extend this to include inventory level constraints at warehouses?
