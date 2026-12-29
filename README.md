# Classical-Quantum Hybrid Classifier

[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Qiskit](https://img.shields.io/badge/Framework-Qiskit-6929C4.svg)](https://www.ibm.com/quantum/qiskit)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Anvesha 2025](https://img.shields.io/badge/Anvesha-2025_Science_Expo-orange.svg)]()

> **Anvesha 2025 Science Expo** | IISER Thiruvananthapuram
> **Authors:** Debashis Saikia & Avinash Chauhan

A small experiment that combines classical dimensionality reduction with a quantum circuit that measures how similar two data points are. It runs on a simulator.

---

## Overview

1. **Classical step:** PCA and K-Means turn the data into a few numbers per sample and two cluster centres.
2. **Quantum step:** a circuit `U` loads a sample, and the inverse circuit `U†` loads a cluster centre. The more often all qubits return to 0, the closer the two are.

The data is a set of medical transcriptions (`mtsamples.csv`, not included here), split by whether the text mentions diabetes.

---

## Methodology

### Step 1 — Classical Preprocessing
- **PCA** reduces input data to a lower-dimensional representation.
- **K-Means Clustering** gives two centroids.

### Step 2 — Quantum State Encoding
The PCA values are used as rotation angles in the circuit (**angle encoding**).

### Step 3 — UU† Circuit & Fidelity Measurement
The circuit `U` encodes the sample and `U†` then encodes the centroid in reverse. The probability of measuring all zeros estimates the **fidelity** (state overlap):

$$F(|\psi\rangle, |\phi\rangle) = |\langle \phi | \psi \rangle|^2$$

High fidelity means the two states are similar.

### Step 4 — Classification
The sample is assigned to the centroid with the higher score.

---

## Tech Stack

| Component | Tool |
|-----------|------|
| Quantum Circuits | [Qiskit](https://www.ibm.com/quantum/qiskit) and Qiskit Aer (simulator) |
| Classical ML | [Scikit-learn](https://scikit-learn.org/) |
| Numerical Computing | [NumPy](https://numpy.org/) |
| Visualisation | [Matplotlib](https://matplotlib.org/) |

---

## Results

This is an early experiment, and its results do not show an advantage over classical models.

- The notebook reports 98% agreement with the **K-Means cluster labels** on 50 samples. In that sample one cluster has only a single member, so always choosing the larger cluster would also give 98%.
- The classical models in the notebook (47% to 81% accuracy) are tested on a different task, the actual diabetes labels, so the two sets of numbers cannot be compared.

A fair test would train and score both approaches on the same labels with balanced classes.

---

## Repository Structure

```
Anvesha-2025-Science-Expo-Project/
├── Classical_Quantum_Hybrid_Classifier.ipynb   # Full implementation & experiments
├── LICENSE
└── README.md
```

---

## Authors

- **Avinash Chauhan** — BS-MS Mathematics, IISER Thiruvananthapuram
- **Debashis Saikia** — IISER Thiruvananthapuram

---

*Presented at Anvesha 2025, the annual Science Expo of IISER Thiruvananthapuram.*
