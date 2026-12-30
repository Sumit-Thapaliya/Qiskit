# Rainfall Prediction Using Quantum Machine Learning

## 1. Project Overview

This project explores the use of quantum computing for rainfall prediction using Python and Qiskit.

The main goal is to build a simple quantum machine learning model that predicts whether it will rain the next day (`RainTomorrow`) based on weather information.

The project uses a Variational Quantum Circuit (VQC)-style model and Qiskit Aer to simulate the quantum circuits on a classical computer.

This project is part of my learning and research into applying quantum computing to scientific applications.

## 2. Dataset

The project uses the **WeatherAUS dataset**, which contains daily weather observations collected from different locations in Australia.

- Dataset: WeatherAUS
- Target variable: `RainTomorrow`
- Prediction classes: Yes (1) and No (0)
- Selected features:
  - `Humidity3pm`
  - `Rainfall`
  - `MaxTemp`
  - `Pressure3pm`

The dataset is available here:

[WeatherAUS Dataset – Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package)

## 3. Project Structure

```text
Rainfall_Prediction/
│
├── data/
│   └── weatherAUS.csv
│
├── results/
│   ├── cleaned_weather.csv
│   ├── sample_performance.csv
│   └── depth_performance.csv
│
├── 01_data_exploration.ipynb
├── 02_rainfall_prediction.ipynb
├── 03_performance_analysis.ipynb
│
└── README.md
```

The CSV files inside the results folder are generated when the notebooks are executed.

## 4. Notebooks

### Notebook 01: Data Exploration

`01_data_exploration.ipynb`

This notebook prepares the weather data for the quantum model.

Main steps:

- Load and explore the WeatherAUS dataset.
- Select four weather features.
- Remove rows with missing values.
- Convert the `RainTomorrow` values into numerical labels.
- Select a balanced sample of 200 records.
- Convert the selected features into angles between 0 and π.
- Save the prepared data as `cleaned_weather.csv`.

### Notebook 02: Quantum Rainfall Prediction

`02_rainfall_prediction.ipynb`

This notebook builds and trains the quantum prediction model.

Main steps:

- Load the prepared weather data.
- Divide the data into training and testing sets.
- Create a four-qubit quantum circuit.
- Use RY rotation gates to encode weather features.
- Add trainable rotation parameters and CNOT gates.
- Measure the quantum circuit to obtain prediction probabilities.
- Use the COBYLA optimizer from SciPy to train the circuit.
- Evaluate the predictions using test accuracy.

The model is a manually implemented Variational Quantum Circuit (VQC)-style classifier. It does not use the built-in Qiskit Machine Learning VQC class.

### Notebook 03: Performance Analysis

`03_performance_analysis.ipynb`

This notebook studies how the quantum circuit behaves when the amount of data and circuit depth change.

Main steps:

- Load the prepared weather data.
- Create quantum circuits for performance testing.
- Test different sample sizes: 20, 40, 80 and 120.
- Test different circuit repetitions: 1, 2 and 3.
- Measure execution time.
- Measure changes in Python process memory usage.
- Record circuit depth.
- Save the results as CSV files and create graphs.

This notebook uses a separate benchmark circuit for performance testing rather than measuring the trained prediction model directly.

## 5. How the Code Was Developed

The code was developed by combining concepts from the official Qiskit documentation, Python library documentation, and research on quantum machine learning for weather applications.

I used the Qiskit documentation to understand how to create quantum circuits, apply rotation and CNOT gates, use parameters, transpile circuits, and run simulations.

The rainfall prediction model was then implemented by putting these concepts together in a simple four-qubit circuit.

The data preparation and performance analysis parts were developed using Python libraries such as Pandas, NumPy, Matplotlib and psutil.

The research paper listed below was used as a related reference for understanding how quantum machine learning can be applied to weather classification. The implementation in this project is my own and does not reproduce the paper's exact model.

## 6. AI Assistance

AI tools were used during the development process to help understand Qiskit concepts, explore code examples, troubleshoot errors, improve code readability, and understand the experimental results. The code was reviewed and tested during the project development.

## 7. Tools and Libraries

| Tool / Library   | Purpose                                    |
| ---------------- | ------------------------------------------ |
| Python           | Main programming language                  |
| Qiskit           | Creating and working with quantum circuits |
| Qiskit Aer       | Simulating quantum circuits                |
| NumPy            | Numerical calculations                     |
| Pandas           | Loading and preparing weather data         |
| SciPy            | Training circuit parameters using COBYLA   |
| Matplotlib       | Creating graphs                            |
| Jupyter Notebook | Writing and running the experiments        |


## 8. References

### Research Paper

Khemapatapan, C., & Thepsena, T. (2023). *Forecasting the Weather behind Pa Sak Jolasid Dam using Quantum Machine Learning*. Advances in Science, Technology and Engineering Systems Journal, 8(3), 54–62.

[https://www.astesj.com/v08/i03/p07/](https://www.astesj.com/v08/i03/p07/)

This paper explores quantum machine learning classifiers for weather data using Qiskit. It is related to this project because it studies weather classification using quantum models, including a Variational Quantum Classifier.

### Official Documentation

- [Qiskit Documentation](https://qiskit.qotlabs.org/docs)
- [Qiskit Aer Documentation](https://qiskit.github.io/qiskit-aer/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [SciPy Optimization Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.minimize.html)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [psutil Documentation](https://psutil.readthedocs.io/)

## 9. Limitations

- The experiments use a small balanced sample of 200 weather records.
- The model is a basic quantum circuit experiment and is not yet suitable for real-world weather forecasting.
- The performance results are based on quantum simulation using a classical computer, not a real quantum computer.
- Execution time and memory measurements can vary between runs and computers.
- The performance notebook uses a separate benchmark circuit from the trained prediction model.
- The current prediction circuit measures only the first qubit. With its present CNOT direction, the other input qubits do not directly influence that measured qubit.

## 10. Future Work

- Test the model with a larger weather dataset.
- Explore different quantum circuit designs.
- Study how circuit depth and the number of qubits affect performance.
- Compare quantum model results with classical machine learning models.
- Improve the model and evaluate its results more carefully.

---

**Author:** Sumit Thapaliya
