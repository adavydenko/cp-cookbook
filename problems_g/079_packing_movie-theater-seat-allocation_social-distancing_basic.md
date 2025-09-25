# Movie Theater Seat Allocation with Social Distancing and Preferences (Basic)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-079
- **Difficulty Level**: Basic
- **Learning Objective**: Assign parties to seats with spacing and preference zones
- **Related Topics**: NoOverlap 2D (grid), GCC, Soft Constraints
- **Estimated Time**: 40 minutes
- **Taga**: [theater, seating, distancing, preferences]

---

## 1. Problem Framing

A theater wants to assign seats to parties for a show. Parties differ in size (1–6). Seats are in a grid with aisles. To improve comfort and safety, a spacing buffer of one seat left/right and one row front/back is desired between unrelated parties. Customers have preferences (center, front, back). The goal is to assign parties to contiguous seat blocks that respect spacing and maximize preference satisfaction while not exceeding capacity.

### Scenario: Weekend evening show

There are 220 seats in 20 rows with aisles. Forty parties arrive with sizes drawn from 1–6. Center zone is most preferred; some parties prefer front/back. Wheelchair spaces exist on row 1 and 10 and must remain open unless requested.

### Given Information:

**Data/Parameters Section**
- Seat grid positions S=(row,col); aisles A; wheelchair spaces W
- Parties P with size sz[p], preference pref[p]∈{front,center,back}
- Buffer distance: seats adjacent horizontally/vertically (and optionally diagonally) cannot be occupied by different parties

### Constraints:

**Constraint Categories**
1. Contiguity: assign each party to a contiguous block of sz[p] seats in the same row
2. NoOverlap/Buffer: blocks for different parties must not overlap and must leave a buffer of one seat/row
3. Accessibility: do not assign W unless party requests it (or leave open)

### Task/Objective:

Maximize preference satisfaction (zone matching and centrality) minus penalties for splitting parties (disallowed unless soft) and buffer violations (soft if needed).

## 2. Problem design

### Domain
Grid packing of horizontal seat blocks with spacing buffers and zone preferences.

### Variable space
- x[p,s]∈{0,1}: party p uses seat s; y[p]∈{front,center,back} chosen zone block start
- block start position b[p] (row, col)

### Constraints
- For each p, seats assigned form sz[p] consecutive columns on a single row
- For s assigned to different parties p≠q, seat buffers around s must be empty for q
- Accessibility seats W blocked unless requested

### Objective(s)
Maximize Σ_p pref_score[p,block(p)] − α·split_penalties − β·buffer_slacks.

### Relaxation opptions
Allow small buffer exceptions at aisles; allow splitting only when impossible otherwise; allow reassigning preferences at small cost.

## 3. Extra

### Learning Connections
- 2D grid packing with contiguity
- Soft constraints for comfort preferences
- Accessibility constraints

### Industry Relevance
- Better experience and safety
- Efficient use of theater capacity
- Simple extension to stadiums or events

### Extensions and Variations
- S-shaped aisles and premium rows
- Group adjacency requests (multi‑party seating)
- Dynamic arrivals (online assignment)

**Advanced Challenges:**
1. Diagonal buffer enforcement
2. Multi‑show sequencing with cleaning buffers
3. Variable seat widths and recliners

**Related Problems:**
- Conference seating
- Classroom layout

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 80 seats, 15 parties
- Intermediate: 220 seats, 40 parties
- Advanced: 500 seats, 100 parties, multiple zones

**Implementation Hints:**
- Precompute contiguous blocks per row; pick one per party; enforce mutual exclusion and buffers via conflict edges.
- Score blocks by distance to center and zone preference; use CP or maximum weighted independent set over block candidates.
- Treat aisles as natural buffers; allow soft violations near aisles to improve fit.
