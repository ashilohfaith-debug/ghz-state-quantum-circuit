<h1 align="center">3-Qubit GHZ State Simulation Using Qiskit</h1>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#objective">Objective</a> •
  <a href="#requirements">Requirements</a> •
  <a href="#circuit-implementation">Circuit Implementation</a> •
  <a href="#simulation-results">Simulation Results</a> •
  <a href="#observations">Observations</a> •
  <a href="#installation">Installation</a> •
  <a href="#conclusion">Conclusion</a>
</p>

## Overview

This project implements and simulates a three-qubit Greenberger–Horne–Zeilinger (GHZ) state using Qiskit. The experiment demonstrates quantum superposition and multipartite entanglement through a simple quantum circuit. 

This project has been done for the Quantum Computing Virtual Internship by 1M1B in collaboration with AICTE and IBM Skillsbuild.

The target GHZ state is:

\[
|\text{GHZ}\rangle = \frac{|000\rangle + |111\rangle}{\sqrt{2}}
\]

## Objective

To construct a three-qubit quantum circuit, prepare a GHZ state, simulate its execution, and analyze the resulting measurement distribution.

## Circuit Implementation

The circuit is constructed using the following sequence of quantum gates:

1. Initialize three qubits in the \(|000\rangle\) state.
2. Apply a Hadamard (H) gate to qubit 0 to create a superposition.
3. Apply a CNOT gate with qubit 0 as the control and qubit 1 as the target.
4. Apply another CNOT gate with qubit 0 as the control and qubit 2 as the target.
5. Measure all three qubits.

## Tools and Technologies

- Python
- Qiskit
- Qiskit Aer
- Matplotlib
- Google Colab

## Simulation

The circuit was executed using the Qiskit Aer simulator with **1,024 shots**.

### Measurement Results

| Measurement State | Number of Shots | Probability |
|:---:|---:|---:|
| `000` | 510 | 49.80% |
| `111` | 514 | 50.20% |
| **Total** | **1,024** | **100%** |

### Observations

- The simulation produced only two measurement outcomes: `000` and `111`.
- Both outcomes occurred with approximately equal probabilities.
- The results demonstrate the correlation between all three qubits in the GHZ state.
- The slight difference in measurement counts is expected due to the probabilistic nature of quantum measurement.

## Project Structure

```text
quantum-ghz-state/
│
├── GHZ_State_Quantum_Circuit.ipynb
├── README.md
└── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/quantum-ghz-state.git
cd quantum-ghz-state
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Execution

Open `GHZ-State-Quantum-Circuit.ipynb` using Google Colab or Jupyter Notebook and execute the cells sequentially to construct the circuit, run the simulation, and visualize the measurement results.

## Conclusion

The experiment successfully demonstrates the preparation and simulation of a three-qubit GHZ state using Qiskit. The measurement distribution is consistent with the theoretical expectation of equal probabilities for the `000` and `111` states.

distribution is consistent with the theoretical expectation of approximately equal probabilities for the `000` and `111` states.

