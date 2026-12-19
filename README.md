# Feature-Selection-EA
Feature Selection Using Evolutionary Algorithms

## 1. Project Overview

This project focuses on **Feature Selection using Evolutionary Algorithms (EA)** and **Binary Particle Swarm Optimization (BPSO)**.

The main objective is to identify the most relevant subset of features from a dataset while maintaining high classification performance and reducing the number of selected features.

The project extends an existing Evolutionary Algorithm framework by implementing and comparing different genetic operators, tuning algorithm parameters, and evaluating its performance against a swarm intelligence approach.

## 2. Dataset

**Dataset:** Steel Plates Faults Dataset

**Source:** [UCI Machine Learning Repository – Steel Plates Faults](https://archive.ics.uci.edu/dataset/198/steel+plates+faults)

Dataset characteristics:
- 27 input features.
- 7 fault classes.
- Multiclass classification problem.
- Binary target columns are converted into a single multiclass target variable.
- Categorical features are converted into numerical representations when necessary.

### Preprocessing
The following preprocessing steps are performed:
1. Load the dataset from the UCI Machine Learning Repository.
2. Separate input features and target labels.
3. Convert the seven binary target columns into one multiclass target.
4. Encode target labels into numerical values.
5. Convert categorical features into numerical values.
6. Split the data into training and testing sets using stratified sampling.

The dataset is split into:
- 80% Training Set.
- 20% Testing Set.

The optimization algorithms use only the training set during feature selection. The testing set is reserved for final evaluation.

## 3. Methodology

### 3.1 Fitness Function

A custom fitness function is designed to evaluate each candidate feature subset.

It combines classification accuracy with a feature-count penalty:

\[
Fitness = Accuracy - \alpha \times \frac{SelectedFeatures}{TotalFeatures}
\]

Where:
- Accuracy: Mean cross-validation accuracy.
- α: Feature penalty coefficient (0.01).
- SelectedFeatures: Number of selected features.
- TotalFeatures: Total number of available features.

A 5-fold Stratified Cross-Validation strategy is used, with a K-Nearest Neighbors (KNN) classifier (K=1) and StandardScaler.

The objective is to maximize fitness while minimizing the number of selected features.

### 3.2 Evolutionary Algorithm (EA)

The project implements an extended and modular Evolutionary Algorithm based on the original baseline implementation.

The algorithm uses binary chromosomes, where:
- `1` indicates that a feature is selected.
- `0` indicates that a feature is not selected.

The extended framework supports different operator implementations, reproducible random seeds, convergence tracking, and best-solution preservation.

### 3.3 Mutation Operators

Three mutation strategies are implemented:

- **Bit-Flip Mutation:** Randomly flips binary genes according to the mutation probability.
- **Swap Mutation:** Swaps selected and unselected features.
- **Adaptive Mutation:** Adjusts the mutation probability throughout the generations.

### 3.4 Crossover Operators

Three crossover strategies are implemented:

- **Single-Point Crossover:** Exchanges chromosome segments around a randomly selected crossover point.
- **Uniform Crossover:** Uses a random binary mask to combine genes from both parents.
- **Arithmetic Crossover:** Uses a probability-based binary adaptation to generate offspring.

### 3.5 Parent Selection Operators

Four parent selection strategies are implemented:

- Random Selection.
- Roulette Wheel Selection.
- Tournament Selection.
- Rank-Based Selection.

### 3.6 Survival Selection Operators

Four survival strategies are implemented:

- **Elitist Selection:** Preserves the best parent and fills the remaining population positions with offspring.
- **Elitist Best Offspring:** Preserves the best parent and selects the best offspring.
- **Generational Selection:** Replaces the current population with offspring.
- **Mu Plus Lambda (μ + λ):** Selects the best individuals from the combined parent and offspring populations.

The original elitist strategy is retained as the baseline approach.

## 4. Binary Particle Swarm Optimization (BPSO)

Binary Particle Swarm Optimization is implemented as a swarm intelligence approach for feature selection.

Each particle represents a binary feature-selection solution.

The algorithm updates particle velocities and positions based on:
- Personal Best (PBest).
- Global Best (GBest).
- Inertia Weight.
- Cognitive Coefficient (c1).
- Social Coefficient (c2).

Two transfer functions are supported:

- Sigmoid Transfer Function.
- V-Shaped Transfer Function.

BPSO uses the same fitness function and classification approach as the Evolutionary Algorithm to ensure a fair comparison.

## 5. Experimental Setup

The project follows a controlled experimental protocol.

### Baseline Configuration

| Parameter | Value |
|---|---:|
| Population Size | 10 |
| Number of Generations | 100 |
| Crossover Probability (Pc) | 1.0 |
| Mutation Probability (Pm) | 0.05 |
| Random Seeds | 42, 43, 44, 45, 46 |
| Fitness Evaluation Budget | 1010 |

### Baseline Operators

| Operator | Selected Strategy |
|---|---|
| Mutation | Bit-Flip |
| Crossover | Single-Point |
| Parent Selection | Random |
| Survival Selection | Elitist |

### Controlled Experiments

An One-Factor-at-a-Time (OFAT) experimental strategy is used.

Each operator family is tested independently while the remaining operator families are kept at their baseline configurations.

This allows the effect of each operator to be evaluated separately.

### Hyperparameter Tuning

The following parameters are tuned:

- Population Size.
- Number of Generations.
- Mutation Probability (Pm).
- Crossover Probability (Pc).

The tuning process uses separate random seeds from the final comparison experiments.

### EA vs. BPSO Comparison

The best-performing tuned EA configuration is compared against BPSO using:

- The same fitness function.
- The same classifier.
- The same data partitions.
- The same random seeds.
- The same fitness evaluation budget.

## 6. Evaluation Metrics

The project evaluates the optimization methods using:

- **Best Fitness:** Best fitness value achieved.
- **Classification Accuracy:** Final accuracy on the held-out test set.
- **Number of Selected Features:** Number of features retained by the algorithm.
- **Runtime:** Execution time in seconds.
- **Convergence:** Fitness improvement across generations.
- **Statistical Significance:** Statistical tests to compare algorithm performance.

Mann-Whitney U and Wilcoxon signed-rank tests are used for statistical comparisons.

## 7. Results and Visualization

The project includes several result analysis components:

- Summary tables showing mean and standard deviation of experimental metrics.
- Convergence curves comparing optimization performance.
- Feature selection frequency analysis.
- Statistical significance testing.
- Final comparison between tuned EA and BPSO.

The experiments generate CSV files containing experimental results and summary statistics, as well as PNG figures illustrating convergence and feature selection frequency.

## 8. Project Structure

```text
Feature-Selection-Optimization/
│
├── OptimizationPR.ipynb
│
└── optimization_results/
    │
    ├── results.csv
    ├── tuning_summary.csv
    ├── tuning_pso_summary.csv
    ├── tuning_pso_runs.csv
    ├── final_comparison.csv
    ├── summary_operators.csv
    ├── summary_final.csv
    ├── feature_frequency.csv
    │
    └── convergence/
        ├── Operator convergence plots
        └── Feature frequency plot
```

*Note: The results directory and its files are generated when the corresponding notebook cells are executed successfully.*

## 9. Requirements and Dependencies

The project is implemented using Python and Google Colab.

Required libraries include:

- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- SciPy
- UCI ML Repository (`ucimlrepo`)

Install the required UCI dataset package using:

```bash
pip install ucimlrepo
```

Other required libraries are available in the Google Colab environment or can be installed using pip.

## 10. How to Run the Project

1. Open the `OptimizationPR.ipynb` notebook using Google Colab.
2. Run the installation and import cells.
3. Execute the notebook cells in their original order.
4. Load the Steel Plates Faults dataset from the UCI repository.
5. Execute the preprocessing and train/test splitting steps.
6. Run the fitness function and extended Evolutionary Algorithm.
7. Execute the mutation, crossover, parent selection, and survival selection implementations.
8. Run the controlled experiments and hyperparameter tuning.
9. Execute the Binary Particle Swarm Optimization implementation and comparison.
10. Run the final analysis and visualization cells.

**Important:** Google Drive access is required to save experimental results because the notebook stores its output files in the `optimization_results` directory inside Google Drive.

## 11. Conclusion

This project investigates evolutionary and swarm-based optimization techniques for feature selection.

By implementing multiple genetic operators, experimenting with different selection strategies, tuning hyperparameters, and comparing Evolutionary Algorithms with Binary Particle Swarm Optimization, the project provides an experimental framework for studying the effectiveness of different optimization strategies in reducing feature dimensionality while maintaining classification performance.
