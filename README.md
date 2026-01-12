# Route and Truck-Loading Optimization for Waste Collection (Chandigarh)

This repository contains the code, data, and results for a minor project completed as part of the **Operations Research** course in **Production & Industrial Engineering**.

The project applies **GIS, clustering, and routing optimization** to improve municipal solid waste collection efficiency in Sector 11, Chandigarh.

---

## 📌 Problem Statement
Manual waste collection routes are often:
- Experience-based rather than data-driven
- Characterized by overlapping paths and backtracking
- Uneven in workload distribution across trucks

This leads to higher fuel consumption, longer collection cycles, and inefficient fleet utilization.

---

## 🧠 Methodology Overview

### 1️⃣ GIS-Based Data Collection
- Door-to-door waste collection points (POIs) mapped in **QGIS**
- Latitude–longitude coordinates exported for analysis

### 2️⃣ Smart Zoning (Clustering)
- **K-Means clustering (K = 4)** used to divide POIs into balanced, compact zones
- Each cluster corresponds to one waste collection truck

### 3️⃣ Real Road Network Modeling
- Road network extracted using **OpenStreetMap (OSMnx)**
- Distances computed using **NetworkX shortest paths**
- One-way streets and real driving constraints respected

### 4️⃣ Route Optimization
- Each zone solved as a **Traveling Salesman Problem (TSP)**
- Optimization performed using **Google OR-Tools (Guided Local Search)**

### 5️⃣ Visualization & Comparison
- Optimized routes visualized and compared with existing manual routes
- Overlaps, zig-zags, and inefficient detours eliminated

---

## 📊 Key Results
- Optimized total fleet distance: **~18.35 km**
- Estimated distance reduction: **~34.5%**
- Improved workload balance and route clarity

📍 **Final optimized routes are visualized in:**  
`results/optimized_routes/final_routes_sector11.png`

---

## 🛠️ Tech Stack
- Python
- QGIS
- OSMnx
- NetworkX
- Scikit-learn
- Google OR-Tools
- Folium / Matplotlib

---

## 🚧 Limitations & Future Scope
- Current model solves **Multi-TSP** (capacity ignored)
- Future improvements:
  - Capacitated VRP (CVRP)
  - Time-dependent routing
  - City-scale deployment

This project is an analytical study and recommendation, not a final municipal implementation.

---

## 👥 Contributors
- **Shikhar Sharma**
- **Yugen**
- **Jai Dureja**

**Guidance:** Prof. R. S. Walia, Mr. Mohit Tyagi  
**Special Thanks:** Mr. Angrej Singh (SDO, Chandigarh)

---

## 📜 License
This project is licensed under the MIT License.
