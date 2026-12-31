<img width="359" height="202" alt="image" src="https://github.com/user-attachments/assets/c3376e5e-71d6-43e5-bf2c-8062ccf7edf0" /># Colombo Delivery Route Optimization (VRP)

A Pure Python implementation of the **Vehicle Routing Problem (VRP)** using the **Nearest Neighbor Heuristic** to optimize last-mile delivery routes across Colombo, Sri Lanka.

## Overview
- **Locations:** 15 delivery stops + 1 central depot (`Main Warehouse`)
- **Fleet:** 3 vehicles, each with a capacity of **85 kg**
- **Distance Metric:** Haversine distance matrix calculated from real coordinates
- **Algorithm:** Greedy Nearest Neighbor Heuristic with capacity constraints

## Results
- **Vehicle 1:** 27.33 km | Load: 81 kg / 85 kg
- **Vehicle 2:** 20.28 km | Load: 77 kg / 85 kg
- **Vehicle 3:** 38.83 km | Load: 71 kg / 85 kg
- **Total Distance:** **86.44 km** (All 15 delivery locations covered)

## Visualization
![VRP Routes](vrp_routes.png)

## Files
- `colombo_deliveries.csv` — Location coordinates and demand dataset
- - `colombo_vrp_optimization.ipynb` — Jupyter Notebook with the VRP algorithm and Matplotlib visualization — Jupyter Notebook with the VRP algorithm and Matplotlib visualization
- `vrp_routes.png` — Final route map

## How to Run
1. Install dependencies: `pip install pandas numpy matplotlib`
2. Open the Jupyter Notebook and run all cells.
