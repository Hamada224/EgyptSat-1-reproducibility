# EgyptSat-1-reproducibility
# Exploring The Relationship between Space Weather Conditions and Power Performance of EgyptSat-1 Using Machine Learning

## Overview
This repository contains reproducibility artifacts for the study:
**"Exploring The Relationship between Space Weather Conditions and Power Performance of EgyptSat-1 Using Machine Learning"**

### Abstract
The growing reliance on satellites highlights the need to understand how space weather quantitatively impacts the reliability and efficiency of power subsystems. While it is well established that space weather disturbances can trigger anomalies in satellite operations, most existing studies lack integrated, data-driven approaches capable of capturing the complex, nonlinear interactions between space weather parameters and satellite health telemetry. This study addresses this gap by introducing a novel four-stage data-driven workflow to examine the relationship between key space weather indicators (proton flux, AL index, galactic cosmic rays (GCR), and solar wind density) and the bus voltage and solar panels current and temperature of the EgyptSat-1 satellite power subsystem. 

The workflow includes:
1. **Data preprocessing**
2. **Feature selection** using a Restricted Boltzmann Machine (RBM)
3. **Machine learning models**: CNN, LSTM, Random Forest Regressor, AdaBoost, Gradient Boosting, and Voting Regressor
4. **Anomaly detection and validation** using STL decomposition, Z-score, and coincidence rate analysis



## Repository Contents
- **data/EgyptSat1_daily_cleaned.csv** → Preprocessed dataset of daily space weather parameters and EgyptSat-1 power subsystem variables.
- **notebooks/**
- Jupyter notebooks for each stage of the workflow:
  model_training.ipynb` – Training CNN, LSTM, RF, AdaBoost, GB, Voting Regressor


tSat-1-reproducibility

