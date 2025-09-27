### Problem 1: COVID-19 Testing Center Location Assignment

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: Basic CSP modeling, variable domains, constraint satisfaction vs optimization

**🌍 Contemporary Context**: With ongoing COVID-19 variants and the need for rapid testing infrastructure, public health agencies must strategically place testing centers to serve communities effectively. Recent data shows that testing demand can surge 300% during variant waves, making efficient center placement critical for pandemic preparedness and community health outcomes.

**🔍 Problem Scenario**: A county health department needs to assign 5 available testing centers to serve 8 distinct neighborhoods. Each testing center has a maximum capacity and each neighborhood has a minimum service requirement. The goal is to ensure all neighborhoods receive adequate testing services while respecting capacity constraints.

**⚙️ Decision Variables**: 
- `assignment[i]` ∈ {1, 2, 3, 4, 5}: which testing center serves neighborhood i (where i = 1..8)
- Domain represents the 5 available testing centers
- Each variable represents the assignment decision for one neighborhood

**📋 Constraints**: 
- Each neighborhood must be assigned to exactly one testing center
- No testing center can serve more than 3 neighborhoods (capacity constraint)
- Neighborhoods 1 and 2 (urban core) must be served by different centers (load balancing)
- **Key CP Techniques**: Use basic domain constraints and cardinality constraints to model capacity limits

**🎯 Objective**: Find any feasible assignment that satisfies all constraints

**📊 Sample Instance**: 
- 8 neighborhoods: {N1, N2, N3, N4, N5, N6, N7, N8}
- 5 testing centers: {C1, C2, C3, C4, C5}
- Maximum 3 neighborhoods per center
- Special constraint: N1 ≠ N2 (different centers)

**🤔 Discussion Questions**:
1. How would you modify this model if testing centers had different capacities?
2. What additional constraints would be needed for geographic proximity requirements?
3. How could you extend this to handle time-varying demand patterns?
