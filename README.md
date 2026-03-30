# COMPAS Assignment 2 – Explainability Analysis

## Purpose of the Analysis

Hi professor, this assignment focuses on explaining the COMPAS replacement model using different explainability techniques. The goal is to understand how the model makes predictions and evaluate fairness and transparency.

## What this project does

This project analyzes model behavior using multiple explanation methods. It applies SHAP for global and local explanations, LIME for local interpretability, and counterfactual explanations (DiCE) to understand how predictions can be changed. The goal is to identify potential biases and assess fairness in the model.

## Python Libraries Used

* pandas
* numpy
* matplotlib
* shap
* lime
* dice-ml

## Key Tasks Completed

* Computed SHAP values (beeswarm + waterfall plots)
* Applied LIME and compared results with SHAP
* Generated counterfactual explanations
* Flagged cases involving immutable features (race, sex)
* Wrote a governance memo

## Key Insights

* Different explanation methods may produce different feature attributions
* Proxy variables can introduce bias even if race is not directly used
* Counterfactual explanations may suggest unrealistic or infeasible changes

## Instructions to Reproduce the Results

1. Open the Jupyter Notebook file (COMPAS_Assignment2_HassanAlshamrani.ipynb)
2. Run all cells from top to bottom
3. Results will be generated automatically

Thanks professor .. Hassan Alshamrani
