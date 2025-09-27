### Problem 7: Smart City Waste Collection Route Scheduling

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: Basic scheduling constraints, sequencing, time window constraints

**🌍 Contemporary Context**: Smart cities are implementing IoT-enabled waste management systems to optimize collection efficiency and reduce environmental impact. Real-time monitoring of waste levels allows for dynamic routing that can reduce fuel consumption by up to 30% while improving service quality and reducing urban congestion during peak hours.

**🔍 Problem Scenario**: A city's smart waste management system needs to schedule collection routes for 5 smart waste bins located across different neighborhoods. Each bin has a different fill level and priority, and collection trucks must visit bins in a sequence that respects time windows while minimizing total collection time.

**⚙️ Decision Variables**: 
- `visit_order[i]` ∈ {1, 2, 3, 4, 5}: the order position in which bin i is visited
- `start_time[i]` ∈ [6, 18]: the hour when collection starts at bin i
- Integer variables representing sequence and timing decisions

**📋 Constraints**: 
- Each bin must be visited exactly once: AllDifferent(visit_order)
- Collection must start between 6 AM and 6 PM: start_time[i] ∈ [6, 18]
- Time between consecutive visits must allow for travel: start_time[next] ≥ start_time[current] + travel_time
- High-priority bins (1 and 3) must be collected before 12 PM: start_time[1] ≤ 12, start_time[3] ≤ 12
- Bin 5 (residential area) cannot be collected during rush hour (7-9 AM): start_time[5] ∉ [7, 9]
- **Key CP Techniques**: Use AllDifferent for sequencing, arithmetic constraints for time windows, precedence constraints for ordering

**🎯 Objective**: Find any feasible schedule that respects all time and sequence constraints

**📊 Sample Instance**: 
- 5 bins with travel times between consecutive stops: 1 hour average
- Priority bins 1,3 must start by 12 PM
- Bin 5 cannot start during 7-9 AM
- Valid collection window: 6 AM to 6 PM
- Must visit all bins in some order with proper time spacing

**🤔 Discussion Questions**:
1. How would you extend this model to handle multiple collection trucks?
2. What constraints would be needed for different types of waste requiring different handling?
3. How could you incorporate dynamic rerouting based on real-time traffic data?
