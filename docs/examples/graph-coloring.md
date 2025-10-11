# Graph Coloring: Basic Graph Constraints

## Problem Description

Graph coloring is the problem of assigning colors to vertices of a graph such that no two adjacent vertices have the same color. The minimum number of colors needed is called the chromatic number of the graph.

**Applications:**
- Register allocation in compilers
- Scheduling problems
- Map coloring
- Frequency assignment in wireless networks

## Mathematical Formulation

### **Variables**
- `color[v]` ∈ {1, 2, ..., k}: Color assigned to vertex v
- `k`: Number of colors (can be fixed or optimized)

### **Constraints**
1. **Adjacency Constraint**: Adjacent vertices must have different colors
2. **Domain Constraint**: Each vertex gets exactly one color

### **Mathematical Expression**

This mathematical formulation defines the core constraints for graph coloring problems. It specifies that each vertex must be assigned a color from the available set and that adjacent vertices must have different colors.

**Mathematical Constraints**: This code block shows the formal mathematical representation of graph coloring constraints. The first constraint ensures each vertex gets exactly one color from the available set {1, 2, ..., k}, while the second constraint guarantees that adjacent vertices (connected by edges) must have different colors.

```
∀v ∈ V: color[v] ∈ {1, 2, ..., k}
∀(u,v) ∈ E: color[u] ≠ color[v]
```

## Complete Implementation

This comprehensive implementation provides a complete graph coloring solver with graph analysis, constraint handling, and solution visualization. It demonstrates the full workflow from graph setup to solution extraction and chromatic number calculation.

**Complete Graph Coloring Solver**: This comprehensive Python implementation provides a full-featured graph coloring solver using Google OR-Tools CP-SAT. It includes multiple solving strategies (basic coloring, minimum coloring, weighted coloring), graph analysis tools, benchmarking capabilities, and visualization features. The code demonstrates constraint programming techniques for graph coloring with extensions for color preferences and edge coloring.

```python
"""
Graph Coloring: Complete Implementation with Analysis
"""

from ortools.sat.python import cp_model
import networkx as nx
import matplotlib.pyplot as plt
import numpy as np
from typing import List, Dict, Tuple, Optional
import random

class GraphColoringSolver:
    def __init__(self, graph: nx.Graph, max_colors: int = None):
        self.graph = graph
        self.n_vertices = len(graph.nodes())
        self.n_edges = len(graph.edges())
        self.max_colors = max_colors or self.n_vertices
        self.model = cp_model.CpModel()
        self.solver = cp_model.CpSolver()
        self.colors = {}
        
    def create_variables(self):
        """Create decision variables for vertex colors"""
        self.colors = {}
        for vertex in self.graph.nodes():
            self.colors[vertex] = self.model.NewIntVar(
                1, self.max_colors, f'color_{vertex}'
            )
    
    def add_constraints(self):
        """Add all constraints for graph coloring"""
        # Adjacency constraints: adjacent vertices must have different colors
        for edge in self.graph.edges():
            u, v = edge
            self.model.Add(self.colors[u] != self.colors[v])
    
    def solve_coloring(self) -> Optional[Dict[int, int]]:
        """Find a valid coloring"""
        self.create_variables()
        self.add_constraints()
        
        status = self.solver.Solve(self.model)
        
        if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
            solution = {}
            for vertex in self.graph.nodes():
                solution[vertex] = self.solver.Value(self.colors[vertex])
            return solution
        return None
    
    def solve_minimum_coloring(self) -> Tuple[Optional[Dict[int, int]], int]:
        """Find coloring with minimum number of colors"""
        for k in range(1, self.max_colors + 1):
            self.model = cp_model.CpModel()
            self.solver = cp_model.CpSolver()
            
            # Create variables with k colors
            self.colors = {}
            for vertex in self.graph.nodes():
                self.colors[vertex] = self.model.NewIntVar(1, k, f'color_{vertex}')
            
            # Add constraints
            for edge in self.graph.edges():
                u, v = edge
                self.model.Add(self.colors[u] != self.colors[v])
            
            status = self.solver.Solve(self.model)
            
            if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
                solution = {}
                for vertex in self.graph.nodes():
                    solution[vertex] = self.solver.Value(self.colors[vertex])
                return solution, k
        
        return None, -1
    
    def solve_with_color_preferences(self, color_preferences: Dict[int, List[int]]) -> Optional[Dict[int, int]]:
        """Solve with color preferences for each vertex"""
        self.create_variables()
        self.add_constraints()
        
        # Add preference constraints
        for vertex, preferred_colors in color_preferences.items():
            if vertex in self.colors:
                # Vertex must use one of its preferred colors
                color_vars = [self.colors[vertex] == color for color in preferred_colors]
                self.model.Add(sum(color_vars) >= 1)
        
        status = self.solver.Solve(self.model)
        
        if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
            solution = {}
            for vertex in self.graph.nodes():
                solution[vertex] = self.solver.Value(self.colors[vertex])
            return solution
        return None
    
    def solve_weighted_coloring(self, color_weights: Dict[int, int]) -> Tuple[Optional[Dict[int, int]], int]:
        """Solve weighted coloring problem"""
        self.create_variables()
        self.add_constraints()
        
        # Add objective: minimize total weight
        total_weight = sum(color_weights.get(self.colors[vertex], 1) 
                          for vertex in self.graph.nodes())
        self.model.Minimize(total_weight)
        
        status = self.solver.Solve(self.model)
        
        if status == cp_model.OPTIMAL:
            solution = {}
            for vertex in self.graph.nodes():
                solution[vertex] = self.solver.Value(self.colors[vertex])
            return solution, self.solver.ObjectiveValue()
        return None, -1
    
    def verify_coloring(self, coloring: Dict[int, int]) -> bool:
        """Verify that a coloring is valid"""
        if not coloring:
            return False
        
        # Check adjacency constraints
        for edge in self.graph.edges():
            u, v = edge
            if coloring.get(u) == coloring.get(v):
                return False
        
        return True
    
    def get_coloring_statistics(self, coloring: Dict[int, int]) -> Dict:
        """Get statistics about a coloring"""
        if not coloring:
            return {}
        
        color_usage = {}
        for vertex, color in coloring.items():
            color_usage[color] = color_usage.get(color, 0) + 1
        
        return {
            'total_colors_used': len(set(coloring.values())),
            'color_distribution': color_usage,
            'max_color_frequency': max(color_usage.values()) if color_usage else 0,
            'min_color_frequency': min(color_usage.values()) if color_usage else 0
        }
    
    def visualize_coloring(self, coloring: Dict[int, int], title: str = "Graph Coloring"):
        """Visualize the graph with coloring"""
        if not coloring:
            print("No coloring to visualize")
            return
        
        plt.figure(figsize=(10, 8))
        
        # Create layout
        pos = nx.spring_layout(self.graph, seed=42)
        
        # Draw graph
        nx.draw(self.graph, pos, 
                node_color=[coloring.get(node, 0) for node in self.graph.nodes()],
                with_labels=True, 
                node_size=1000,
                font_size=12,
                font_weight='bold',
                cmap=plt.cm.Set3)
        
        plt.title(title)
        plt.show()


class GraphColoringAnalyzer:
    """Advanced analysis tools for graph coloring"""
    
    @staticmethod
    def analyze_graph_properties(graph: nx.Graph) -> Dict:
        """Analyze graph properties relevant to coloring"""
        return {
            'n_vertices': len(graph.nodes()),
            'n_edges': len(graph.edges()),
            'density': nx.density(graph),
            'max_degree': max(dict(graph.degree()).values()) if graph.nodes() else 0,
            'average_degree': sum(dict(graph.degree()).values()) / len(graph.nodes()) if graph.nodes() else 0,
            'is_connected': nx.is_connected(graph),
            'n_components': nx.number_connected_components(graph),
            'is_bipartite': nx.is_bipartite(graph),
            'chromatic_number_upper_bound': max(dict(graph.degree()).values()) + 1 if graph.nodes() else 0
        }
    
    @staticmethod
    def benchmark_coloring_algorithms(graph: nx.Graph) -> Dict:
        """Benchmark different coloring approaches"""
        results = {}
        
        # Greedy coloring
        import time
        start_time = time.time()
        greedy_coloring = nx.greedy_color(graph, strategy='largest_first')
        greedy_time = time.time() - start_time
        
        # Constraint programming
        solver = GraphColoringSolver(graph)
        start_time = time.time()
        cp_coloring = solver.solve_coloring()
        cp_time = time.time() - start_time
        
        # Minimum coloring
        start_time = time.time()
        min_coloring, min_colors = solver.solve_minimum_coloring()
        min_time = time.time() - start_time
        
        results = {
            'greedy': {
                'coloring': greedy_coloring,
                'time': greedy_time,
                'colors_used': len(set(greedy_coloring.values()))
            },
            'constraint_programming': {
                'coloring': cp_coloring,
                'time': cp_time,
                'colors_used': len(set(cp_coloring.values())) if cp_coloring else 0
            },
            'minimum_coloring': {
                'coloring': min_coloring,
                'time': min_time,
                'colors_used': min_colors
            }
        }
        
        return results
    
    @staticmethod
    def generate_test_graphs() -> Dict[str, nx.Graph]:
        """Generate various test graphs for coloring"""
        graphs = {}
        
        # Complete graph
        graphs['complete_5'] = nx.complete_graph(5)
        
        # Cycle graph
        graphs['cycle_6'] = nx.cycle_graph(6)
        
        # Path graph
        graphs['path_8'] = nx.path_graph(8)
        
        # Star graph
        graphs['star_7'] = nx.star_graph(6)
        
        # Random graph
        graphs['random_10'] = nx.erdos_renyi_graph(10, 0.3, seed=42)
        
        # Bipartite graph
        graphs['bipartite'] = nx.complete_bipartite_graph(4, 4)
        
        # Tree
        graphs['tree_10'] = nx.random_tree(10, seed=42)
        
        return graphs


def demonstrate_graph_coloring():
    """Comprehensive demonstration of graph coloring"""
    
    print("=== Graph Coloring Complete Example ===")
    
    # Create test graphs
    analyzer = GraphColoringAnalyzer()
    test_graphs = analyzer.generate_test_graphs()
    
    # Test on different graph types
    for graph_name, graph in test_graphs.items():
        print(f"\n1. Testing {graph_name}")
        
        # Analyze graph properties
        properties = analyzer.analyze_graph_properties(graph)
        print(f"Graph properties: {properties}")
        
        # Solve coloring
        solver = GraphColoringSolver(graph)
        coloring = solver.solve_coloring()
        
        if coloring:
            print(f"Coloring found: {coloring}")
            stats = solver.get_coloring_statistics(coloring)
            print(f"Statistics: {stats}")
            
            # Verify coloring
            if solver.verify_coloring(coloring):
                print("✓ Coloring verified as valid")
            else:
                print("✗ Coloring verification failed")
        else:
            print("No coloring found")
    
    # Benchmark different algorithms
    print("\n2. Algorithm Benchmarking")
    test_graph = test_graphs['random_10']
    benchmark_results = analyzer.benchmark_coloring_algorithms(test_graph)
    
    for algorithm, results in benchmark_results.items():
        print(f"{algorithm}: {results['colors_used']} colors in {results['time']:.4f}s")
    
    # Minimum coloring
    print("\n3. Minimum Coloring")
    solver = GraphColoringSolver(test_graph)
    min_coloring, min_colors = solver.solve_minimum_coloring()
    
    if min_coloring:
        print(f"Minimum coloring uses {min_colors} colors")
        print(f"Coloring: {min_coloring}")
        
        # Visualize
        solver.visualize_coloring(min_coloring, f"Minimum Coloring ({min_colors} colors)")
    
    # Weighted coloring
    print("\n4. Weighted Coloring")
    color_weights = {1: 1, 2: 2, 3: 3, 4: 4, 5: 5}  # Higher colors cost more
    weighted_coloring, total_weight = solver.solve_weighted_coloring(color_weights)
    
    if weighted_coloring:
        print(f"Weighted coloring: {weighted_coloring}")
        print(f"Total weight: {total_weight}")


# Extension Examples

def graph_coloring_extensions():
    """Demonstrate extensions to graph coloring"""
    
    print("\n=== Graph Coloring Extensions ===")
    
    # Create a test graph
    graph = nx.erdos_renyi_graph(8, 0.4, seed=42)
    
    # Extension 1: Color preferences
    print("\n1. Color Preferences")
    color_preferences = {
        0: [1, 2],  # Vertex 0 prefers colors 1 or 2
        1: [2, 3],  # Vertex 1 prefers colors 2 or 3
        2: [1, 4]   # Vertex 2 prefers colors 1 or 4
    }
    
    solver = GraphColoringSolver(graph)
    preferred_coloring = solver.solve_with_color_preferences(color_preferences)
    
    if preferred_coloring:
        print(f"Preferred coloring: {preferred_coloring}")
    else:
        print("No coloring found with preferences")
    
    # Extension 2: Edge coloring
    print("\n2. Edge Coloring")
    edge_coloring_solver = EdgeColoringSolver(graph)
    edge_coloring = edge_coloring_solver.solve_edge_coloring()
    
    if edge_coloring:
        print(f"Edge coloring: {edge_coloring}")
    
    # Extension 3: List coloring
    print("\n3. List Coloring")
    color_lists = {
        0: [1, 2, 3],
        1: [2, 3, 4],
        2: [1, 3, 4],
        3: [1, 2, 4]
    }
    
    list_coloring = solver.solve_list_coloring(color_lists)
    if list_coloring:
        print(f"List coloring: {list_coloring}")


class EdgeColoringSolver:
    """Solver for edge coloring problems"""
    
    def __init__(self, graph: nx.Graph):
        self.graph = graph
        self.model = cp_model.CpModel()
        self.solver = cp_model.CpSolver()
        self.edge_colors = {}
    
    def solve_edge_coloring(self) -> Optional[Dict[Tuple, int]]:
        """Find edge coloring"""
        # Create variables for edge colors
        for edge in self.graph.edges():
            self.edge_colors[edge] = self.model.NewIntVar(1, len(self.graph.edges()), f'edge_color_{edge}')
        
        # Adjacent edges must have different colors
        for vertex in self.graph.nodes():
            incident_edges = list(self.graph.edges(vertex))
            for i in range(len(incident_edges)):
                for j in range(i + 1, len(incident_edges)):
                    edge1, edge2 = incident_edges[i], incident_edges[j]
                    self.model.Add(self.edge_colors[edge1] != self.edge_colors[edge2])
        
        status = self.solver.Solve(self.model)
        
        if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
            solution = {}
            for edge in self.graph.edges():
                solution[edge] = self.solver.Value(self.edge_colors[edge])
            return solution
        return None


if __name__ == "__main__":
    demonstrate_graph_coloring()
    graph_coloring_extensions()
```

## Key Learning Points

### **1. Adjacency Constraints**
- **Purpose**: Ensure adjacent vertices have different colors
- **Implementation**: `model.Add(color[u] != color[v])` for each edge (u,v)
- **Complexity**: O(|E|) constraints for |E| edges

### **2. Domain Constraints**
- **Purpose**: Limit color choices for each vertex
- **Implementation**: `NewIntVar(1, max_colors, name)`
- **Optimization**: Can minimize number of colors used

### **3. Graph Properties**
- **Chromatic Number**: Minimum colors needed
- **Upper Bound**: Maximum degree + 1
- **Lower Bound**: Size of largest clique

### **4. Constraint Propagation**
- **Arc Consistency**: Propagates color restrictions
- **Domain Reduction**: Eliminates impossible colors
- **Early Detection**: Identifies infeasible subproblems

## Extensions and Variations

### **Extension 1: List Coloring**

**List Coloring Implementation**: This code implements list coloring, a variant where each vertex can only use colors from a predefined list. The function adds constraints to ensure each vertex uses exactly one color from its allowed list, then solves the coloring problem with these additional restrictions.

```python
def solve_list_coloring(self, color_lists: Dict[int, List[int]]) -> Optional[Dict[int, int]]:
    """Solve list coloring where each vertex has a restricted color list"""
    self.create_variables()
    self.add_constraints()
    
    # Add list constraints
    for vertex, allowed_colors in color_lists.items():
        if vertex in self.colors:
            color_vars = [self.colors[vertex] == color for color in allowed_colors]
            self.model.Add(sum(color_vars) >= 1)
    
    # Solve and return result
    status = self.solver.Solve(self.model)
    if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
        return {v: self.solver.Value(self.colors[v]) for v in self.graph.nodes()}
    return None
```

### **Extension 2: Weighted Coloring**

**Weighted Coloring Implementation**: This code implements weighted graph coloring where different colors have associated costs. The solver minimizes the total weight of the coloring by adding an objective function that sums the weights of all assigned colors, finding the most cost-effective valid coloring.

```python
def solve_weighted_coloring(self, color_weights: Dict[int, int]) -> Tuple[Optional[Dict[int, int]], int]:
    """Solve weighted coloring minimizing total weight"""
    self.create_variables()
    self.add_constraints()
    
    # Add objective
    total_weight = sum(color_weights.get(self.colors[v], 1) for v in self.graph.nodes())
    self.model.Minimize(total_weight)
    
    status = self.solver.Solve(self.model)
    if status == cp_model.OPTIMAL:
        solution = {v: self.solver.Value(self.colors[v]) for v in self.graph.nodes()}
        return solution, self.solver.ObjectiveValue()
    return None, -1
```

### **Extension 3: Edge Coloring**

**Edge Coloring Implementation**: This code implements edge coloring, where colors are assigned to edges instead of vertices. The constraint ensures that edges sharing a common vertex must have different colors. This is useful for scheduling problems where adjacent tasks cannot overlap in time.

```python
def solve_edge_coloring(self) -> Optional[Dict[Tuple, int]]:
    """Solve edge coloring problem"""
    # Create edge color variables
    edge_colors = {}
    for edge in self.graph.edges():
        edge_colors[edge] = self.model.NewIntVar(1, self.max_colors, f'edge_{edge}')
    
    # Adjacent edges must have different colors
    for vertex in self.graph.nodes():
        incident_edges = list(self.graph.edges(vertex))
        for i in range(len(incident_edges)):
            for j in range(i + 1, len(incident_edges)):
                self.model.Add(edge_colors[incident_edges[i]] != edge_colors[incident_edges[j]])
    
    # Solve and return
    status = self.solver.Solve(self.model)
    if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
        return {edge: self.solver.Value(edge_colors[edge]) for edge in self.graph.edges()}
    return None
```

## Common Challenges and Solutions

### **Challenge 1: Large Graphs**
- **Problem**: Exponential search space for large graphs
- **Solution**: Use graph decomposition, symmetry breaking
- **Example**: Color connected components independently

### **Challenge 2: Dense Graphs**
- **Problem**: Many adjacency constraints slow down solving
- **Solution**: Use global constraints, redundant constraint elimination
- **Example**: Add clique constraints for dense subgraphs

### **Challenge 3: Color Optimization**
- **Problem**: Finding minimum number of colors
- **Solution**: Binary search on number of colors, use upper bounds
- **Example**: Start with chromatic number upper bound

---

**This example demonstrates the fundamental graph coloring problem and shows how constraint programming can handle various extensions and optimizations.**
