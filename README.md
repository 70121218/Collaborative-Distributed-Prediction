# Collaborative-Distributed-Prediction
Collaborative Distributed Prediction Model Based on Decentralized Federated Learning for Efficient Energy Resources Utilization
# Hybrid CNN-LSTM-BiLSTM Based Energy Consumption Prediction

This project implements a hybrid Deep Learning model that integrates **CNN**, **LSTM**, and **Bi-LSTM** architectures for short-term and long-term **energy consumption prediction**. The analysis is performed on **minutely, hourly, daily, and weekly** time-resolution datasets.

The objective of this study is to capture fine-grained temporal dependencies and long-range sequential patterns to improve prediction accuracy across different time scales.

---

## Features
- Hybrid deep learning architecture: **CNN → LSTM → Bi-LSTM**
- Time-series forecasting over multiple temporal granularities:
  - Minutely data
  - Hourly data
  - Daily data
  - Weekly data
- Data normalization using **MinMaxScaler**
- Performance evaluation using **MSE**, **RMSE**, and **MAPE**
- Experimental environment implemented in **Google Colab**
- Optional **blockchain simulation** for secure data auditability

---

## Dataset Usage
Datasets were stored in **Google Drive** and accessed in Colab using:
```python
from google.colab import drive
drive.mount('/content/drive')
Datasets is in time-series format with a timestamp and a consumption/load value column.

Important Liburaries used

import pandas as pd
import numpy as np
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import mean_squared_error, mean_absolute_error
from keras.models import Sequential
from keras.layers import LSTM, Bidirectional, Conv1D, Dense, Dropout, Flatten
from keras.optimizers import Adam
from keras.losses import Huber
import matplotlib.pyplot as plt
import hashlib   # For optional blockchain simulation

**Model Architecture (Concept Overview)**

CNN Layer

Extracts local temporal patterns and short-term consumption dynamics.

LSTM Layer

Learns sequential dependencies across time steps.

Bi-LSTM Layer

Captures forward + backward temporal information to enhance context learning.

Dense Output Layer

Generates final consumption prediction.

**Hardware Requirements**

Component	
CPU --Recommended Specification--	Intel i5 / AMD Ryzen 5 or higher
RAM --Recommended Specification--	Minimum 8 GB, recommended 16 GB+ for large datasets
GPU  --Recommended Specification--	 (Optional but recommended)	NVIDIA GPU with CUDA support (e.g., Tesla T4 / GTX 1660 / RTX 2060 or better)
Disk Space  --Recommended Specification--		5–10 GB for dataset storage and experiment logs

The project was executed on Google Colab, which provides GPU/TPU support.
Colab or any cloud GPU environment is sufficient for training.

**Deployment Possibilities**

The trained model can be deployed in:

Platform	
Cloud Platforms (AWS, GCP, Azure--Usage--Real-time smart-grid monitoring and forecasting services
Edge Devices (Raspberry Pi / Jetson Nano)--Usage--On-site building-level energy management
Web Services / REST API--Usage--Integration with utility dashboards and IoT applications
Local Servers in Smart Buildings--Usage--Demand response systems and automated load balancing

For deployment, the model can be exported and saved in Keras/TensorFlow

**Execution Environment**

The entire experiment was performed in Google Colab, leveraging:

GPU Runtime (when available)

Google Drive for dataset handling and storage

Citation

If you use this code or methodology, please cite the corresponding research work "Collaborative Distributed Prediction Model Based on Decentralized Federated Learning for Efficient Energy Resources Utilization"
