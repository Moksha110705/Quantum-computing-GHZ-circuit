# First Quantum Circuit & GHZ State

## Project Overview

This project focuses on designing and simulating a three-qubit Greenberger-Horne-Zeilinger (GHZ) state using Python and Qiskit.

The implementation demonstrates fundamental quantum computing concepts, including quantum superposition, entanglement, quantum gates, and measurement through circuit construction and simulation.

## Objectives

- Understand the fundamentals of quantum circuits and qubits.
- Implement superposition using the Hadamard (H) gate.
- Create quantum entanglement using Controlled-NOT (CNOT) gates.
- Prepare a three-qubit GHZ state.
- Simulate the circuit using Qiskit Aer.
- Analyze measurement outcomes using a histogram.

## Theoretical Background

The GHZ state prepared in this project is:

$$
|\text{GHZ}\rangle = \frac{|000\rangle + |111\rangle}{\sqrt{2}}
$$

A Hadamard gate creates an equal superposition in the first qubit. Two CNOT gates then establish entanglement between the three qubits.

As a result, measuring the circuit produces correlated outcomes of either `000` or `111` in an ideal simulation.

## Technologies Used

- Python 3.10+
- Qiskit
- Qiskit Aer
- Matplotlib
- Google Colab

## Circuit Implementation

The project follows these steps:

1. Create a quantum circuit with three qubits and three classical bits.
2. Apply a Hadamard gate to qubit 0.
3. Apply a CNOT gate from qubit 0 to qubit 1.
4. Apply another CNOT gate from qubit 0 to qubit 2.
5. Verify the resulting GHZ state using a statevector.
6. Measure all three qubits.
7. Execute the circuit using a quantum simulator with 1,024 shots.
8. Analyze the measurement counts and visualize the results.

## Quantum Circuit Diagram

The circuit contains one Hadamard gate, two CNOT gates, and three measurement operations.

![GHZ Quantum Circuit](ghz_circuit.png)

## Simulation Results

The circuit is simulated for 1,024 shots.

Expected measurement outcomes:

| Measurement | Expected Probability |
|---|---:|
| `000` | 50% |
| `111` | 50% |

The ideal simulator produces only these two correlated outcomes.

### Measurement Histogram

![GHZ State Histogram](ghz_histogram.png)

The histogram illustrates the distribution of measurement outcomes and demonstrates the expected correlation between the three qubits.

## How to Run the Project

1. Clone or download this repository.
2. Open `GHZ CIRCUIT.ipynb` using Google Colab or Jupyter Notebook.
3. Install the required dependencies:

```bash
pip install qiskit qiskit-aer matplotlib pylatexenc
