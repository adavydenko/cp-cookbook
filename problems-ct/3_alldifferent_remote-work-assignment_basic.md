### Problem 3: Remote Work Team Assignment for Hybrid Collaboration

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: AllDifferent constraint, assignment problems, global constraint introduction

**🌍 Contemporary Context**: The shift to hybrid work models requires careful coordination to ensure effective team collaboration while maintaining work-life balance. Companies are finding that strategic assignment of employees to different work arrangements can significantly impact productivity, employee satisfaction, and operational costs while meeting diverse employee needs and project requirements.

**🔍 Problem Scenario**: A technology company has 6 employees who need to be assigned to 6 different work arrangements for an upcoming project week: full remote, hybrid 3-days office, hybrid 2-days office, full office, flexible hours, and compressed schedule. Each employee has expressed preferences, but to ensure fair rotation and team coverage, each work arrangement must be assigned to exactly one employee.

**⚙️ Decision Variables**: 
- `assignment[i]` ∈ {1, 2, 3, 4, 5, 6}: work arrangement assigned to employee i (where i = 1..6)
- Domain values: 1=Full Remote, 2=Hybrid 3-day, 3=Hybrid 2-day, 4=Full Office, 5=Flexible Hours, 6=Compressed Schedule
- Each employee gets exactly one work arrangement

**📋 Constraints**: 
- Each work arrangement must be assigned to exactly one employee (one-to-one mapping)
- Employee 1 (project lead) cannot be assigned Full Remote (needs office presence)
- Employee 3 (new hire) must be assigned Full Office or Hybrid 3-day (mentoring requirement)
- Employees 2 and 4 (parents) cannot both be assigned Compressed Schedule (childcare coordination)
- **Key CP Techniques**: Use AllDifferent constraint to ensure each work arrangement is assigned exactly once

**🎯 Objective**: Find any feasible assignment that satisfies all constraints

**📊 Sample Instance**: 
- 6 employees: {E1=Project Lead, E2=Parent, E3=New Hire, E4=Parent, E5=Senior Dev, E6=Designer}
- 6 work arrangements: {1=Full Remote, 2=Hybrid 3-day, 3=Hybrid 2-day, 4=Full Office, 5=Flexible, 6=Compressed}
- E1 ≠ 1 (project lead not full remote)
- E3 ∈ {2, 4} (new hire needs office presence)
- ¬(E2 = 6 ∧ E4 = 6) (both parents can't have compressed schedule)

**🤔 Discussion Questions**:
1. How would you extend this model to handle employee preferences with soft constraints?
2. What if some employees could handle multiple work arrangements?
3. How could you model team collaboration requirements between specific employees?
