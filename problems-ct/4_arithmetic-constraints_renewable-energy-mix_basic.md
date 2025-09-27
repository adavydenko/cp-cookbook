### Problem 4: Renewable Energy Portfolio Mix Planning

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: Arithmetic constraints, linear inequalities, resource allocation basics

**🌍 Contemporary Context**: Achieving carbon neutrality goals requires strategic planning of renewable energy portfolios. With increasing climate commitments, utilities must balance solar, wind, and hydroelectric sources to meet reliability requirements while optimizing costs and environmental impact. Recent grid stability challenges highlight the importance of diversified renewable energy planning.

**🔍 Problem Scenario**: A municipal utility company is planning its renewable energy portfolio for the next year. They need to determine the percentage allocation across solar, wind, and hydroelectric sources to meet their total energy needs. The allocation must satisfy regulatory requirements, technical constraints, and reliability standards while staying within budget.

**⚙️ Decision Variables**: 
- `solar_pct` ∈ [0, 100]: percentage of energy from solar sources
- `wind_pct` ∈ [0, 100]: percentage of energy from wind sources  
- `hydro_pct` ∈ [0, 100]: percentage of energy from hydroelectric sources
- All variables are integer percentages

**📋 Constraints**: 
- Total allocation must equal 100%: solar_pct + wind_pct + hydro_pct = 100
- Solar must be at least 25% for state renewable requirements
- Wind cannot exceed 45% due to intermittency concerns
- Hydroelectric must be at least 15% for baseline reliability
- Solar and wind combined cannot exceed 70% (grid stability)
- **Key CP Techniques**: Use linear arithmetic constraints and inequality constraints

**🎯 Objective**: Find any feasible allocation that meets all regulatory and technical requirements

**📊 Sample Instance**: 
- Variables: solar_pct ∈ [0, 100], wind_pct ∈ [0, 100], hydro_pct ∈ [0, 100]
- solar_pct + wind_pct + hydro_pct = 100
- solar_pct ≥ 25
- wind_pct ≤ 45
- hydro_pct ≥ 15
- solar_pct + wind_pct ≤ 70

**🤔 Discussion Questions**:
1. How would you modify constraints if energy storage systems were added to the mix?
2. What additional constraints would be needed to model seasonal variation?
3. How could you incorporate cost minimization while maintaining these requirements?
