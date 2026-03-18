# Sensor-Calibration-using-AI
This project focuses on calibrating environmental sensor data using machine‑learning techniques. The goal is to improve the accuracy of low‑cost air‑quality sensors by learning correction patterns from reference‑grade measurements. The system processes raw pollutant data, trains multiple models, evaluates their performance, and outputs calibrated PM10 predictions.

 Project Overview
Low‑cost sensors often produce noisy or biased readings. This project uses AI models to correct those errors and generate more reliable PM10 values. The workflow includes data preprocessing, model training, evaluation, and deployment of the best‑performing model.

 Features
End‑to‑end machine‑learning pipeline

Preprocessing: cleaning, scaling, handling missing values

Models used: Ridge Regression, Random Forest, SVR

Evaluation using MAE, R², Accuracy, and MASE

Automatic selection of the best model

Post‑processing: formatting predictions, flagging high‑pollution events

Ready for deployment or integration into dashboards
 Methodology
Data Acquisition  
Collect pollutant readings (SO₂, NO₂, CO, O₃, PM2.5, PM10) from sensors and reference stations.

Data Preparation  
Clean missing values, scale features, and prepare training/test splits.

Modeling  
Train Ridge, Random Forest, and SVR models to learn calibration patterns.

Assessment  
Evaluate models using MAE, R², Accuracy, and MASE.
Select the best model based on specifications.

Deployment  
Generate final calibrated PM10 predictions and apply post‑processing.

Results Summary
Random Forest achieved the best overall performance.

SVR produced the lowest MAE and MASE.

Ridge Regression performed weakest due to linear limitations.

All key specifications (MAE < 15, R² > 0.45, Accuracy > 50%, MASE < 2.0) were met.

 Future Work
Test advanced models (XGBoost, LightGBM, Neural Networks)

Add more environmental features (humidity, temperature, wind speed)

Expand hyperparameter tuning

Integrate real‑time data streaming

Deploy as a web dashboard or API

 License
This project is open‑source. You may modify and use it for academic or research purposes.
