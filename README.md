# 🏫 Simulated Annealed Classroom Scheduler

## 🎯 Overview

This is a desktop application developed in Python using **PyQt5** that solves the classic **Classroom Scheduling Problem** (a well-known NP-hard optimization challenge) using the **Simulated Annealing (SA)** metaheuristic algorithm.

The core goal is to generate an optimal, conflict-free timetable for five sections across five classrooms and five courses. The scheduler prioritizes **fairness** and **resource utilization balance**.

---

## ✨ Features and Constraints

### Soft Constraints (Optimized via Simulated Annealing)

The Energy Function penalizes the schedule based on the following non-critical issues, aiming to minimize the total energy:

1. **Classroom Rotation:** Penalizes sections that do not utilize all available classrooms across the week (promoting variety and robustness).

2. **Utilization Balance:** Penalizes uneven total usage among the five classrooms (C101-C105). A perfectly balanced schedule has an energy penalty of zero for this constraint.

### Hard Constraints (Guaranteed by the Greedy Initial Solution)

1. No single classroom is double-booked at the same time slot.

2. No single section is double-booked at the same time slot.

### GUI & Visualization

* **Interactive Table:** Displays the schedule in a color-coded, day-vs-time matrix.

* **Charts (PyQtChart):** Dynamically generated bar charts show **Classroom Utilization** and **Section Allocation** for quick visual assessment of optimization success. 

## 💻 Project Structure (Single File: `classroom_scheduler.py`)

| Element | Role | Description |
| :--- | :--- | :--- |
| **Constants** | Data Setup | Defines `DAYS`, `TIME_SLOTS`, `CLASSROOMS`, `SECTIONS`, and `COURSES`. |
| `generate_schedule()` | Initial State | Creates a random but **valid** schedule (satisfying hard constraints) using a greedy heuristic. |
| `calculate_schedule_energy()` | Cost Function | Calculates the total penalty (energy) based on soft constraints. **Lower energy = Better schedule.** |
| `simulated_annealing()` | Optimizer Core | Applies the SA technique to transition the current schedule to a lower-energy state. |
| `SchedulerGUI` | Interface | The PyQt5 main window, table, button, and chart management. |

---

## ⚙️ Prerequisites and Installation

### 1. Install Dependencies

This project requires the core PyQt5 library for the GUI and the `PyQtChart` module for the visualizations.

Open your terminal or command prompt and run:

```bash
pip install PyQt5 PyQtChart
````

### 2\. Execution

1.  Save the provided code as `classroom_scheduler.py`.

2.  Navigate to the directory in your terminal.

3.  Run the application:

<!-- end list -->

```bash
python classroom_scheduler.py
```

Click the **"Generate New Schedule"** button to start the optimization process.

-----

## 📊 Results and Analysis

This section is for documenting the performance of the Simulated Annealing algorithm. Each click of the "Generate" button represents one optimization run.

| Metric | Initial Value (Greedy) | Final Value (Simulated Annealing) | Improvement (%) |
| :--- | :--- | :--- | :--- |
| **Energy Score** | `[Record Initial Energy here]` | `[Record Final Energy here]` | `[Calculate Percentage Drop]` |
| **Iterations Run** | N/A | `[Record Total Iterations (1000)]` | N/A |
| **Cooling Schedule** | N/A | `Temperature=1000`, `Cooling Rate=0.995` | N/A |

### Visual Proof
<img width="1196" height="827" alt="image" src="https://github.com/user-attachments/assets/e2542cc3-21c7-48ac-8c8d-3639c0ff7cbd" />

```
