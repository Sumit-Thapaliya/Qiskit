# Qiskit – Learning Quantum Computing

A practical learning repository documenting my journey into Quantum Computing using Python and Qiskit. This repository contains Jupyter Notebooks covering quantum gates, measurement shots, entanglement, parameterized circuits, simulation, and circuit optimization.

## 🎯 Objectives

- Understand fundamental concepts of quantum computing.
- Learn to create and manipulate quantum circuits using Qiskit.
- Explore single-qubit and multi-qubit quantum gates.
- Simulate quantum circuits and analyze measurement probabilities across different shot counts.
- Understand circuit optimization and transpilation levels.
- Build a clean foundation from beginner to intermediate quantum computing workflows.

## 📚 Topics Covered

| Notebook | Topics |
| :--- | :--- |
| [basics.ipynb](./basics.ipynb) | Quantum circuits, `X`, `H`, and rotation (`rx`, `ry`, `rz`) gates, `StatevectorSampler` |
| [shots.ipynb](./shots.ipynb) | Effect of `100`, `1024`, and `10000` shots on measurement probabilities (`AerSimulator`) |
| [entanglement.ipynb](./entanglement.ipynb) | 2-qubit Bell state and 3-qubit GHZ entanglement (`StatevectorSampler` & `AerSimulator`) |
| [parameters.ipynb](./parameters.ipynb) | Symbolic `ParameterVector`, `assign_parameters`, and circuit sampling |
| [compose.ipynb](./compose.ipynb) | Combining quantum circuits with `compose()`, `inplace=True`, transpiling & simulating |
| [batch_circuits.ipynb](./batch_circuits.ipynb) | Running multiple independent circuits together in one `AerSimulator` job |
| [optimization.ipynb](./optimization.ipynb) | Comparing `transpile` optimization levels `0`–`3`, gate cancellation, simulation & charts |

## 🛠️ Technologies

- **Python**
- **Qiskit**
- **Qiskit Aer**
- **Jupyter Notebook**
- **Matplotlib**

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/Sumit-Thapaliya/Qiskit.git
cd Qiskit
```

2. Install the required packages:

```bash
pip install qiskit qiskit-aer matplotlib jupyter
```

*(Or install the pinned environment from [`requirements.txt`](./requirements.txt): `pip install -r requirements.txt`)*

3. Start Jupyter Notebook:

```bash
jupyter notebook
```

Open any `.ipynb` file and run its cells.

## 📈 Learning Progress

This repository is an ongoing learning project. New notebooks, experiments, and concepts will be added as I progress from beginner to more advanced quantum computing topics.

## 👨‍💻 Author

**Sumit Thapaliya**  
GitHub: [Sumit-Thapaliya](https://github.com/Sumit-Thapaliya)  
*Learning quantum computing one circuit at a time.*
