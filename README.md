# AI-Based Intelligent IT Infrastructure Monitoring

### Anomaly Detection Using K-Means Clustering and Isolation Forest

## 1. Project Overview

This project explores the application of Machine Learning techniques to identify unusual patterns in IT infrastructure performance metrics.

The system analyses simulated infrastructure data, including CPU usage, memory usage, disk usage, network traffic and response time, to identify potentially abnormal behaviour.

The project uses K-Means clustering for pattern grouping and Isolation Forest for anomaly detection.

## 2. Project Objectives

- Analyse IT infrastructure performance metrics.
- Identify patterns in infrastructure resource utilisation.
- Detect unusual system behaviour using Machine Learning.
- Explore how intelligent monitoring can support IT operations and troubleshooting.

## 3. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## 4. Machine Learning Algorithms

**K-Means Clustering:** Used to group infrastructure performance observations and explore resource utilisation patterns.

**Isolation Forest:** Used to identify potentially anomalous infrastructure observations.

**StandardScaler:** Used to standardise input features before applying Machine Learning algorithms.

## 5. Dataset Description

The project uses a synthetically generated dataset containing 1,000 observations:

- 900 normal observations
- 100 simulated anomalous observations

Features include:

- CPU Usage
- Memory Usage
- Disk Usage
- Network Traffic
- Response Time

The dataset is generated within the notebook and contains no confidential company information.

## 6. Model Evaluation

The Isolation Forest model was evaluated against simulated ground-truth labels.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 99.8% |
| Precision | 99.0% |
| Recall | 99.0% |
| F1 Score | 99.0% |

Confusion matrix results:

- 899 correctly identified normal observations.
- 99 correctly identified anomalous observations.
- 1 false positive.
- 1 missed anomaly.

**Note:** These results were obtained using deliberately generated synthetic data. They should not be interpreted as expected performance on real-world IT infrastructure.

## 7. Repository Contents

- `AI_Based_Intelligent_IT_Infrastructure_Monitoring.ipynb` – Complete project notebook.
- `infrastructure_anomaly_model (1).pkl` – Saved Isolation Forest model.
- `infrastructure_scaler (1).pkl` – Saved feature scaler.
- `README.md` – Project documentation.

## 8. Future Improvements

- Evaluate the system using real-world infrastructure monitoring datasets.
- Explore time-series anomaly detection.
- Investigate Deep Learning approaches such as LSTM autoencoders.
- Explore predictive maintenance and infrastructure failure-risk analysis.
- Investigate automated incident classification and intelligent troubleshooting.

## 9. Research Interest

This project reflects my interest in applying Artificial Intelligence and Machine Learning to IT infrastructure monitoring, network performance analysis and intelligent IT operations.

It is an initial Machine Learning prototype that I aim to develop further through advanced study and research in Artificial Intelligence.

## 10. Author

**Ankita Rankhambe**

GitHub: https://github.com/rankhambeankita1-ui
