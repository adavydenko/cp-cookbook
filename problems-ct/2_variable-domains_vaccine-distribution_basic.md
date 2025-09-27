### Problem 2: Vaccine Distribution Center Capacity Planning

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: Variable domains, integer constraints, feasibility checking

**🌍 Contemporary Context**: Effective vaccine distribution requires careful capacity planning to ensure equitable access across communities. With new vaccines and boosters being developed for emerging variants, health systems must optimize distribution center capacities to handle varying demand while maintaining cold chain requirements and staffing constraints.

**🔍 Problem Scenario**: A regional health authority operates 4 vaccine distribution centers and needs to determine daily vaccination capacity for each center. Each center has minimum and maximum capacity limits based on staffing, cold storage, and facility constraints. The total daily capacity must meet the region's vaccination target while balancing workload across centers.

**⚙️ Decision Variables**: 
- `capacity[i]` ∈ [min_cap[i], max_cap[i]]: daily vaccination capacity for center i (where i = 1..4)
- Integer variables representing number of vaccinations per day
- Domains are intervals: Center 1: [100, 500], Center 2: [80, 400], Center 3: [120, 600], Center 4: [90, 450]

**📋 Constraints**: 
- Each center must operate within its capacity range (domain constraints)
- Total daily capacity must be at least 1000 vaccinations
- Total daily capacity must not exceed 1800 vaccinations (staff availability)
- No single center should handle more than 40% of total capacity (load balancing)
- **Key CP Techniques**: Use integer variable domains and linear arithmetic constraints

**🎯 Objective**: Find any feasible capacity allocation that meets regional vaccination targets

**📊 Sample Instance**: 
- Center 1: capacity ∈ [100, 500] vaccinations/day
- Center 2: capacity ∈ [80, 400] vaccinations/day  
- Center 3: capacity ∈ [120, 600] vaccinations/day
- Center 4: capacity ∈ [90, 450] vaccinations/day
- Regional target: 1000 ≤ total capacity ≤ 1800
- Balance constraint: no center > 40% of total

**🤔 Discussion Questions**:
1. How would you model seasonal demand variations in the capacity constraints?
2. What happens to the feasible space if the regional target increases to 2000 daily vaccinations?
3. How could you incorporate different vaccine types with varying storage requirements?
