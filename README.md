

## 🧠 Graph Theory – Minimum Spanning Forest using Kruskal’s Algorithm

### 📄 **Project Overview**

This project implements **Kruskal’s Algorithm** to compute the **Minimum Spanning Tree (MST)** and **Minimum Spanning Forest** of weighted graphs.
It supports multiple disconnected graph components, reads input from a dataset file, calculates total and minimum costs, and visualizes the graphs using **NetworkX** and **Matplotlib**.

---

### ⚙️ **Features**

✅ Reads graph data (with multiple components) from a text file
✅ Implements **Kruskal’s Algorithm** using Union–Find (Disjoint Set Union)
✅ Computes total edge cost and minimum spanning cost
✅ Supports multiple disconnected components (forests)
✅ Visualizes graphs and MSTs using **NetworkX**
✅ Measures execution time for performance analysis


### 🧩 **Input File Format (`input2.txt`)**

Each input file consists of **two graph components**, separated by a line containing `---`.

#### Example:

```
4
0 1 10
0 2 6
0 3 5
1 3 15
2 3 4
---
3
0 1 2
1 2 3
0 2 5
```

#### Explanation:

* The first line `4` → number of vertices in **Component 1**
* Next few lines → edges in the format:
  `source destination weight`
* Line containing `---` → separator between components
* Line after separator → number of vertices in **Component 2**
* Remaining lines → edges for **Component 2**

---

### 🧮 **Algorithm Used**

**Kruskal’s Algorithm**

* Sort all edges by weight
* Pick the smallest edge that doesn’t form a cycle
* Repeat until all vertices are connected (or forest is formed)
* Uses **Disjoint Set Union (Union–Find)** for cycle detection

---

### 🧰 **Technologies & Libraries**

* **Python 3.x**
* **NetworkX** – Graph visualization and layout
* **Matplotlib** – Plotting graphs and MSTs
* **Time** – Execution time measurement

---

### 🚀 **How to Run**

1. Install dependencies:

   ```bash
   pip install networkx matplotlib
   ```

2. Place your input file (`input2.txt`) in the same directory.

3. Run the program:

   ```bash
   python graph_mst.py
   ```

4. The program will:

   * Display each component’s graph
   * Display each component’s MST
   * Display the combined Minimum Spanning Forest
   * Print total and minimum costs
   * Print execution time

---

### 📊 **Sample Output**

```
Total Cost of Graph 1 :  40
Total Cost of Graph 2 :  10
Minimum Cost of MST 1 :  19
Minimum Cost of MST 2 :  5
Total Forest Cost :  24
Execution Time: 0.0005126000 seconds
```

Visuals of the graphs and MSTs will pop up using **Matplotlib**.

---

### 🧠 **Concepts Covered**

* Minimum Spanning Tree (MST)
* Minimum Spanning Forest
* Union–Find Data Structure
* Kruskal’s Algorithm
* Graph Visualization
* Performance Evaluation

---

### 👨‍💻 **Developed By**

**Muhammad Hamza Haroon**
