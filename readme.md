# Forecasting Energy Availability from Renewable Sources

This repository contains the code and data for the project "Forecasting energy availability from renewable sources," submitted by [Sumit Mehetre], [2315770].

## Project Overview

This project aims to develop a system for predicting surplus solar energy availability at least 36 hours in advance.  This prediction will allow a company to offer free energy to clients near renewable energy sources during periods of surplus.  The model prioritizes minimizing false positives to prevent unnecessary costs.

## Dataset

The dataset used for this project is provided by [university od essex]. It contains historical data from [2010] to [2023].  The data is preprocessed according to the steps detailed in the notebook `exploration.ipynb`.

## Methodology

1. **Data Exploration and Preprocessing:** The notebook `exploration.ipynb` details the cleaning, preprocessing, and exploration of the dataset.  This includes handling missing values, outlier detection, and feature engineering. A subset of the data was reserved for testing to prevent overfitting.

2. **Threshold Determination:**  The energy surplus threshold was calculated using the formula:  `Th = Npilot * E * K + Ncolchester * E`.  The parameters are defined as follows:

    *   `Npilot`: Number of houses in the pilot program ([9840] houses, representing [98.40]% of Colchester houses).
    

3. **Model Development:** An RNN model was implemented using [Specific RNN architecture, e.g., LSTM] in the notebook `modeling.ipynb`.  The model utilizes the following features: [List features used in your final model].  The model was trained using [Training methodology, e.g., k-fold cross-validation].

4. **Model Evaluation:** The model's performance was evaluated using [Evaluation metrics, e.g., accuracy, precision, recall]



## Code Structure

The code is organized into two Jupyter Notebooks:

*   **`exploration.ipynb`:** Contains data loading, cleaning, preprocessing, and exploratory data analysis.
*   **`modeling.ipynb`:** Contains model building, training, evaluation, and result visualization.


## How to Run

1.  Clone the repository.
2.  Install the required libraries 
3.  Run the notebooks sequentially (`exploration.ipynb` then `Moeling.ipynb`).

