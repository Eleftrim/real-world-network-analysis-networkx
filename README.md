# Network Analysis and Web Mining – Assignment 1

Analysis of four real-world directed networks using Python and NetworkX,
covering structural properties, centrality measures, homophily, and
weighted PageRank variants. Submitted for the Network Analysis and Web
Mining course (MSc in AI & Data Analytics, University of Macedonia, 2024–2025).

Supervisor: Koloniari Georgia

## 📁 Repository Structure

| File | Description |
|------|-------------|
| `hw1diktiatrimpoueleftheria.ipynb` | Part A: Networks A (Citation) & B (P2P) |
| `hw-partb-trimpoueleftheria.ipynb` | Part B: Networks C (Polblogs) & D (Email EU Core) |
| `hw1trimpoueleftheriareport.pdf` | Full written report with analysis and figures |

## 🗂️ Datasets (from SNAP)

| Network | Type | Nodes | Edges | Source |
|---------|------|-------|-------|--------|
| A – Citation (cit-HepTh) | Directed | 27,770 | 352,807 | SNAP |
| B – P2P (p2p-Gnutella08) | Directed | 6,301 | 20,777 | SNAP |
| C – Political Blogs | Directed | 1,222 | 16,717 (LWCC) | SNAP |
| D – Email EU Core | Directed | 986 | 16,687 (LWCC) | SNAP |

## 🔬 Part A – Networks A & B

- Basic metrics (nodes, edges, density, diameter, reciprocity, sources/sinks)
- Degree distribution: linear histograms and log-log scatter plots
- Clustering coefficient distribution
- Strongly/Weakly Connected Components (SCC/WCC) analysis
- Centrality measures: Betweenness, Closeness, Eigenvector, PageRank

**Key findings:** Both networks show scale-free degree distributions (power-law).
Network A exhibits strong community structure (avg clustering ≈ 0.31) and
hierarchical topology. Network B is optimized for efficient information
propagation (higher closeness within SCC, near-zero clustering).

## 🔬 Part B – Networks C & D

### I. Edge Betweenness & Strong/Weak Ties
- Edge betweenness computed on undirected LWCC
- Strong ties (betweenness > mean) vs weak ties classified per network
- Local bridges and almost-local bridges identified
- Network C: 685 local bridges | Network D: 288 local bridges

### II. Homophily (Assortativity)
- Network C (political leaning): r ≈ **0.823** — strong polarization, echo chambers
- Network D (department): r ≈ **0.331** — moderate, cross-department communication present

### III. Weighted PageRank Variants
Three edge-weighting schemes compared against baseline PageRank:
- **(a) Homophily-based:** same-label edges weighted 2×
- **(b) Reciprocity-based:** mutual edges weighted 2×
- **(c) Betweenness-based:** strong-tie edges weighted 2×

Spearman rank correlations with baseline: **0.99–1.00** for both networks.
Network topology dominates; edge weights have minimal impact on node rankings.

### IV. Group-Level Centrality – Network D
- Baseline: mean node PageRank/centrality per department (42 departments)
- Department graph PageRank: weighted directed graph of inter-department email flow
- Group Degree Centrality: outward connections per department
- Department 36 ranks highest across most individual metrics; Department 4
  leads in department-graph PageRank and group degree (high inter-dept flow)

## ⚙️ Requirements
networkx
pandas
matplotlib
seaborn
scipy
jupyter
