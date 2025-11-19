# ✈️ Airline Crew Scheduling – NP-Hard Problem Solving

This project implements a **Backtracking Algorithm** to solve a constrained version of the **Airline Crew Scheduling Problem (ACSP)**, which is known to be **NP-hard**. The goal is to assign a given set of flights to a limited number of crew members while respecting constraints on overlapping times and minimum rest periods.

The solution demonstrates the feasibility of solving small-scale instances and profiles the exponential time complexity that makes real-world scheduling a significant challenge.

-----

## 🔑 Key Features and Constraints

| Feature | Description | Constraint/Value |
| :--- | :--- | :--- |
| **Problem Type** | Modeled as a constraint satisfaction problem (CSP) where variables are flights and domains are crew members. | NP-hard (related to Set Covering). |
| **Non-Overlap** | A single crew member cannot be assigned two flights that overlap in time. | $\max(\text{Start}_1, \text{Start}_2) < \min(\text{End}_1, \text{End}_2)$. |
| **Minimum Rest Time** | A required rest period between any two consecutive flights for the same crew. | $\text{Rest} \ge 1$ hour. |
| **Solution Method** | **Backtracking** with pruning based on the validity checks. | Finds one feasible solution, not necessarily the minimum crew/cost solution. |

### Sample Data Solution

A valid schedule was found for the 8 sample flights using 3 crew members:

| Crew Member | Assigned Flights |
| :--- | :--- |
| **C1** | F1 (9-11), F7 (12-14), F4 (16-17), F5 (18-20) |
| **C2** | F2 (10-12), F3 (13-15) |
| **C3** | F6 (11-13), F8 (15-16) |

-----

## 📈 Complexity Analysis and Insights

### NP-Hard Nature

The ACSP is inherently **NP-hard** because in its real-world form, it requires minimizing the total number of crews or the total operating cost, which maps to the **Set Partitioning** or **Set Covering** problem.

### Time Complexity

  * **Worst-Case:** The simple backtracking approach has a theoretical worst-case time complexity that is exponential, often noted as $\mathbf{O(k^n)}$, where $n$ is the number of flights and $k$ is the number of crew members.
  * **Profiling Result:** The performance profiling (plotting execution time vs. number of flights) confirmed this exponential growth. The time steeply rises as the number of flights ($n$) increases, demonstrating that this simple approach is **infeasible for large-scale real-world operations** (hundreds of flights).

### Real-World Optimization

To solve the ACSP at the scale required by major airlines, industry professionals rely on advanced mathematical optimization techniques:

1.  **Integer Programming (IP):** Formulating the problem as a set of linear equations and solving it with commercial solvers like CPLEX or Gurobi.
2.  **Column Generation:** A specialized technique for solving large Set Partitioning problems by generating only the most cost-effective crew *pairings* (columns) iteratively.
3.  **Heuristics/Metaheuristics:** Using techniques like **Genetic Algorithms** or **Simulated Annealing** to find high-quality, near-optimal solutions much faster than an exact exponential solver.

-----

## 🖼️ Code & Visualization

### Gantt Chart Code

The following code was used to generate the Gantt chart visualization of the found solution:

```python
# --- Gantt Chart Visualization ---

# List of flights used for coloring
flights = [
    ('F1', 9, 11),
    ('F2', 10, 12),
    ('F3', 13, 15),
    ('F4', 16, 17),
    ('F5', 18, 20),
    ('F6', 11, 13),
    ('F7', 12, 14),
    ('F8', 15, 16),
]

# The final solution found by the solver (as output in the notebook)
current_assignment = {
    'C1': [('F1', 9, 11), ('F7', 12, 14), ('F4', 16, 17), ('F5', 18, 20)],
    'C2': [('F2', 10, 12), ('F3', 13, 15)],
    'C3': [('F6', 11, 13), ('F8', 15, 16)],
}

# Map crew members to Y-axis positions for plotting
crew_ids = list(current_assignment.keys())
crew_y_map = {crew_id: i * 10 for i, crew_id in enumerate(crew_ids)}
bar_height = 8
MIN_REST_TIME = 1

# List of distinct colors for the flights (using built-in tab colors)
colors = plt.cm.get_cmap('tab10', len(flights))
flight_color_map = {flight[0]: colors(i) for i, flight in enumerate(flights)}

fig, ax = plt.subplots(figsize=(12, 6))

# Iterate through the final assignment and plot bars for each crew
for i, crew_id in enumerate(crew_ids):
    schedule = current_assignment[crew_id]
    y_pos = crew_y_map[crew_id]

    # Prepare data for broken_barh: (start_time, duration)
    for flight_id, start, end in schedule:
        duration = end - start
        color = flight_color_map[flight_id]

        # broken_barh expects: [ (start, duration) ], (y_min, height)
        ax.broken_barh([(start, duration)], (y_pos, bar_height),
                       facecolors=(color,), edgecolors='black')

        # Add flight ID text label in the middle of the bar
        ax.text(start + duration / 2, y_pos + bar_height / 2, flight_id,
                ha='center', va='center', color='white', fontweight='bold')

# --- the Plot ---

# Set Y-axis ticks and labels (Crew members)
ax.set_yticks([y + bar_height / 2 for y in crew_y_map.values()])
ax.set_yticklabels(crew_ids)
ax.set_ylabel('Crew Member')

# Set X-axis limits, label, and title (Time)
min_time = min(f[1] for f in flights) - 1
max_time = max(f[2] for f in flights) + 1
ax.set_xlim(min_time, max_time)
ax.set_xlabel('Time (Hours of Day)')
ax.set_title(f'Airline Crew Schedule - Backtracking Solution (Rest Time: {MIN_REST_TIME}h)')
ax.grid(axis='x', linestyle='--', alpha=0.7)

# Show the plot
plt.show()
```

### Generated Gantt Chart

## The visualization clearly shows how the flights are partitioned among the three crew members while maintaining the minimum 1-hour rest time between sequential flights for each crew.

## 🛠️ Requirements

To run the notebook, you only need the standard Python libraries, primarily:

```
numpy
matplotlib
```
