### Problem 6: Telemedicine Appointment Scheduling Optimization

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: Introduction to optimization, objective functions, constraint satisfaction vs optimization

**🌍 Contemporary Context**: Telemedicine adoption has increased by over 3000% since the pandemic, creating new challenges in healthcare scheduling. Efficient appointment scheduling across time zones and provider availability is crucial for maintaining healthcare access, especially for rural and underserved communities who rely heavily on remote medical consultations.

**🔍 Problem Scenario**: A telemedicine platform needs to schedule 6 patient appointments with 3 available doctors across different time zones. Each appointment has a preferred time slot, and doctors have availability windows. The goal is to minimize the total scheduling inconvenience while ensuring all patients receive appointments within their acceptable time ranges.

**⚙️ Decision Variables**: 
- `appointment_time[i]` ∈ [8, 18]: scheduled hour for patient i's appointment (where i = 1..6)
- Integer variables representing appointment times in 24-hour format
- `doctor_assigned[i]` ∈ {1, 2, 3}: which doctor is assigned to patient i

**📋 Constraints**: 
- Each doctor can handle at most 2 appointments: count(doctor_assigned, d) ≤ 2 for d ∈ {1,2,3}
- Doctor 1 available 9-15, Doctor 2 available 8-14, Doctor 3 available 12-18
- No two appointments with same doctor at same time
- Patient time preferences: |appointment_time[i] - preferred_time[i]| ≤ 3 hours
- **Key CP Techniques**: Use cardinality constraints for doctor capacity, arithmetic constraints for time windows

**🎯 Objective**: Minimize total scheduling inconvenience = ∑|appointment_time[i] - preferred_time[i]|

**📊 Sample Instance**: 
- 6 patients with preferred times: [10, 11, 13, 14, 15, 16]
- Doctor availability: D1:[9-15], D2:[8-14], D3:[12-18]
- Maximum 2 appointments per doctor
- Patient flexibility: ±3 hours from preferred time
- Goal: minimize sum of deviations from preferred times

**🤔 Discussion Questions**:
1. How would you modify this model to handle different appointment durations?
2. What constraints would be needed for urgent vs routine appointment prioritization?
3. How could you incorporate patient-doctor specialty matching requirements?
