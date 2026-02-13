# Statistical Foundations of Machine Learning (INFO-F422)

This repository contains the solution notebook for the 2024-2025 course project of **INFO-F422: Statistical Foundations of Machine Learning**.

## Course Overview

This course provides a rigorous introduction to the statistical principles underlying machine learning algorithms. It covers the theoretical foundations of learning theory, regularization methods, and statistical inference in the context of predictive modeling.

## Project: Conformal Prediction

The objective of this project is to explore and implement **Conformal Prediction**, a distribution-free framework that provides statistically valid confidence intervals for predictions. Unlike standard point predictions, conformal predictors output a prediction set that is guaranteed to contain the true label with a user-specified probability (e.g., 90%).

### Key Objectives

The project focuses on the following core tasks as outlined in the assignment:

* **Implementation:** Develop algorithms for Split Conformal Prediction (SCP) and Cross-Conformal Prediction (CCP) from scratch.
* **Validity & Efficiency:** Analyze the marginal coverage (validity) and the average length of the prediction intervals (efficiency) of the implemented methods.
* **Comparison:** Compare the performance of conformal predictors against standard regression baselines (e.g., Ridge Regression, Quantile Regression).
* **Data Analysis:** Apply these methods to real-world datasets to evaluate their robustness and practical utility.

## Repository Contents

* `Project Machine Learning Team 7.ipynb`: The main Jupyter Notebook containing the implementation, experiments, and visualization of results.
* `environment.yml`: A Conda environment file listing all dependencies required to reproduce the analysis.

## Requirements

To replicate the results, you will need a Python environment with the necessary statistical and machine learning libraries, including **PyTorch**.
