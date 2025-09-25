# Ricochet Robots: Minimum-Move Goal Reachability (Hard)

## Question Metadata
- **Problem Category**: Graph/Path & Routing
- **Question Number**: GRP-118
- **Difficulty Level**: Hard
- **Learning Objective**: Plan minimum moves in a sliding-robot puzzle with wall/robot reflections
- **Related Topics**: Shortest Path with Macro-Actions, NoOverlap, BFS-on-State-Space, Soft Constraints
- **Estimated Time**: 90 minutes
- **Taga**: [ricochet-robots, puzzle, path, search]

---

## 1. Problem Framing

Ricochet Robots is a board game played on a grid with walls and multiple colored robots. A robot moves in one of four directions and continues sliding until it hits a wall or another robot; the move count increments by one regardless of distance traveled. Given a target color and goal cell, the aim is to reach the goal with that robot in as few moves as possible. You are asked to model and solve a small instance with 2–3 robots and a compact 8×8 board.

### Scenario: 8×8 board, 3 robots, edge and internal walls

Robots R={Red, Blue, Green} at positions start[r]. Walls block passage according to a given set W of blocked edges between cells. The target is (robot=Red, cell=(6,6)). Moves are sequences of (robot, direction), where the robot slides to the last free cell before an obstacle.

### Given Information:

**Data/Parameters Section**
- Board cells V={(i,j)|1≤i,j≤8}
- Walls W as blocked adjacencies
- Robots R with initial positions start[r]
- Target (r*, v*)
- Horizon H (upper bound on moves)

### Constraints:

**Constraint Categories**
1. State transitions: position[r,t+1] = slide(position[.,t], action_t) where action_t=(robot,dir)
2. NoOverlap: robots cannot occupy the same cell at the same time
3. Legality: action_t selects exactly one robot and one direction from {N,E,S,W}
4. Terminal: position[r*,T] = v* for some T≤H

### Task/Objective:

Minimize T, the number of moves until the target robot reaches the goal (first‑hit objective). Alternatively, maximize a score with −T and small penalties for unnecessary robot moves.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Implicit graph over composite states (positions of all robots). Actions are macro‑moves defined by slide mechanics. CP model uses time‑expanded states up to horizon H with transition constraints.

### Variable space
- position[r,t] ∈ V for r∈R, t=0..H
- action[t] = (robot,dir) with robot∈R, dir∈{N,E,S,W}
- hit[t] ∈ {0,1} indicates goal reached at t

### Constraints
- Initial conditions: position[r,0]=start[r]
- Transition: position[*,t+1] is position[*,t] except selected robot which slides to final cell per dir considering walls and other robot positions at t
- NoOverlap at each t
- Terminal: some t has position[r*,t]=v* and then positions may stay (no‑op) via null moves

### Objective(s)
Minimize first t with hit[t]=1. Encode with Σ t·hit[t] and enforce exactly one hit, or use a cumulative atMost to ensure first‑hit semantics.

### Relaxation opptions
- Allow one illegal slide with heavy penalty to reveal near‑misses (debugging only)
- Increase horizon H progressively; use iterative deepening if required

## 3. Extra

### Learning Connections
This problem integrates:
- **Time‑expanded planning**: discrete actions over horizons
- **NoOverlap**: multi‑robot non‑collision
- **Macro‑actions**: slide mechanics as Element/Table lookup

### Industry Relevance
Sliding and reflection dynamics appear in warehouse AMR planning and puzzle‑like motion planning under kinematic constraints.
- **AMR routing**: long straight‑line movements between waypoints
- **Game AI**: search in discrete, constrained state spaces
- **Verification**: prove unreachable goals

### Extensions and Variations
- Add one‑way doors or teleporters to alter transitions
- Increase robots to 4–5 and test scalability
- Multi‑goal sequences (reach A, then B, etc.)

**Advanced Challenges:**
1. Encode sliding with precomputed next‑stop Element tables per (cell,dir,state mask)
2. Branch‑and‑bound on horizon, or BFS‑like layer expansion in CP
3. Symmetry breaking on robot colors and equivalent action sequences

**Related Problems:**
- Sokoban (pushing blocks)
- Ice sliding puzzles in RPGs
- Macro‑move path planning

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 1 robot, no internal walls
- Intermediate: 2 robots with simple walls
- Advanced: 3+ robots with internal walls and minimal‑move optimality

**Implementation Hints:**
- Precompute slide(cell,dir,occupancy) using local ray casts; store in tables.
- Model first‑hit by forcing hit[t]=1 at the first time the target cell is occupied and 0 before.
- Use horizon tightening: start small and increase; keep solutions from previous horizon as warm starts.

---


