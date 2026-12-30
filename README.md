# Qiskit – Learning Quantum Computing

A practical learning repository documenting my journey into Quantum Computing using Python and Qiskit. This repository contains Jupyter Notebooks covering quantum gates, measurement shots, entanglement, parameterized circuits, simulation, and circuit optimization.

## 🎯 Objectives

- Understand fundamental concepts of quantum computing.
- Learn to create and manipulate quantum circuits using Qiskit.
- Explore single-qubit and multi-qubit quantum gates.
- Simulate quantum circuits and analyze measurement probabilities across different shot counts.
- Understand circuit optimization and transpilation levels.
- Build a clean foundation from beginner to intermediate quantum computing workflows.

## 📂 Project Structure

```text
QuantumProject/
├── .gitignore
├── README.md
├── requirements.txt
├── Practice_Basics/
│   ├── Qiskit_Basics/
│   │   ├── basics.ipynb
│   │   ├── shots.ipynb
│   │   ├── entanglement.ipynb
│   │   └── parameters.ipynb
│   └── Circuit_Workflows/
│       ├── compose.ipynb
│       ├── batch_circuits.ipynb
│       └── optimization.ipynb
└── Qiskit-Research/
    ├── Performance_Analysis/
    │   ├── 01_circuit_scaling.ipynb
    │   ├── 02_shots_analysis.ipynb
    │   ├── 03_optimization_analysis.ipynb
    │   ├── 04_memory_analysis.ipynb
    │   ├── 05_performance_modelling.ipynb
    │   └── results/
    │       └── experimental_results.csv
    └── HPC_Scientific_Applications/
        └── Rainfall_Prediction/
            ├── data/
            │   └── weatherAUS.csv
            ├── 01_data_exploration.ipynb
            ├── 02_rainfall_prediction.ipynb
            ├── 03_performance_analysis.ipynb
            ├── 04_results_visualization.ipynb
            └── results/
```

## 📚 Topics Covered

### 1. Practice Basics (`Practice_Basics/`)

#### Qiskit Basics (`Practice_Basics/Qiskit_Basics/`)

| Notebook | Topics |
| :--- | :--- |
| [basics.ipynb](./Practice_Basics/Qiskit_Basics/basics.ipynb) | Quantum circuits, `X`, `H`, and rotation (`rx`, `ry`, `rz`) gates, `StatevectorSampler` |
| [shots.ipynb](./Practice_Basics/Qiskit_Basics/shots.ipynb) | Effect of `100`, `1024`, and `10000` shots on measurement probabilities (`AerSimulator`) |
| [entanglement.ipynb](./Practice_Basics/Qiskit_Basics/entanglement.ipynb) | 2-qubit Bell state and 3-qubit GHZ entanglement (`StatevectorSampler` & `AerSimulator`) |
| [parameters.ipynb](./Practice_Basics/Qiskit_Basics/parameters.ipynb) | Symbolic `ParameterVector`, `assign_parameters`, and circuit sampling |

#### Circuit Workflows (`Practice_Basics/Circuit_Workflows/`)

| Notebook | Topics |
| :--- | :--- |
| [compose.ipynb](./Practice_Basics/Circuit_Workflows/compose.ipynb) | Combining quantum circuits with `compose()`, `inplace=True`, transpiling & simulating |
| [batch_circuits.ipynb](./Practice_Basics/Circuit_Workflows/batch_circuits.ipynb) | Running multiple independent circuits together in one `AerSimulator` job |
| [optimization.ipynb](./Practice_Basics/Circuit_Workflows/optimization.ipynb) | Comparing `transpile` optimization levels `0`–`3`, gate cancellation, simulation & charts |

### 2. Performance Analysis & Modelling (`Qiskit-Research/Performance_Analysis/`)

> Project Title: **Performance Analysis and Modelling of Quantum Circuits Using Qiskit**

| Notebook | Experiment & Focus |
| :--- | :--- |
| [01_circuit_scaling.ipynb](./Qiskit-Research/Performance_Analysis/01_circuit_scaling.ipynb) | Qubit (`2–14`) & depth (`1–12` layers) scaling; separated construction, transpilation & simulation timings |
| [02_shots_analysis.ipynb](./Qiskit-Research/Performance_Analysis/02_shots_analysis.ipynb) | Runtime & sampling error (TVD) across `100`, `1024`, `5000`, `10000` shots |
| [03_optimization_analysis.ipynb](./Qiskit-Research/Performance_Analysis/03_optimization_analysis.ipynb) | Optimization levels `0–3` comparing gate count, depth, transpile time & simulation time |
| [04_memory_analysis.ipynb](./Qiskit-Research/Performance_Analysis/04_memory_analysis.ipynb) | Theoretical $2^n \times 16\text{ B}$ statevector vs actual process RSS (`psutil`) |
| [05_performance_modelling.ipynb](./Qiskit-Research/Performance_Analysis/05_performance_modelling.ipynb) | Pandas analysis, Matplotlib plots, and linear regression fits on `results/experimental_results.csv` |

### 3. HPC Scientific Applications (`Qiskit-Research/HPC_Scientific_Applications/`)

#### Quantum Rainfall Prediction (`Rainfall_Prediction/`)

| Notebook | Topics |
| :--- | :--- |
| [01_data_exploration.ipynb](./Qiskit-Research/HPC_Scientific_Applications/Rainfall_Prediction/01_data_exploration.ipynb) | Explore `data/weatherAUS.csv`, balance `RainTomorrow` classes, scale features to `[0, pi]` |
| [02_rainfall_prediction.ipynb](./Qiskit-Research/HPC_Scientific_Applications/Rainfall_Prediction/02_rainfall_prediction.ipynb) | 4-qubit Variational Quantum Classifier vs classical linear baseline |
| [03_performance_analysis.ipynb](./Qiskit-Research/HPC_Scientific_Applications/Rainfall_Prediction/03_performance_analysis.ipynb) | Batch size (`20–120`) and ansatz layer (`reps=1..3`) timing & memory benchmarks |
| [04_results_visualization.ipynb](./Qiskit-Research/HPC_Scientific_Applications/Rainfall_Prediction/04_results_visualization.ipynb) | Accuracy comparison and batch/depth runtime charts |

> **Methodology & Limitations:** All experiments use fixed random seeds (`42`), repeated runs (`mean ± std`), and separated construction/transpilation/simulation timings on `AerSimulator(method="statevector")`. Small-qubit simulations (`2–10` qubits) include Python/Aer startup overhead, while larger qubit simulations scale exponentially in memory ($2^n \times 16\text{ B}$).

## 🛠️ Technologies

- **Python**
- **Qiskit** & **Qiskit Aer**
- **NumPy**, **Pandas**, & **SciPy**
- **Matplotlib** & **psutil**
- **Jupyter Notebook**

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/Sumit-Thapaliya/Qiskit.git
cd Qiskit
```

2. Install the required packages:

```bash
pip install -r requirements.txt
```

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
