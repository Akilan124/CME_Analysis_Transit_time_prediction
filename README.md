# Coronal Mass Ejection (CME) Transit Time Prediction
This program uses NASA's DONKI API to fetch Coronal Mass Ejection (CME) data, builds a dataset with CME speed, width, and transit time, and trains a Random Forest Regressor to predict CME transit time. It includes data visualization, evaluation using Mean Absolute Error, and saves the trained model for future use.

This project predicts the transit time of Coronal Mass Ejections (CMEs) using real-time data from NASA's DONKI API. It fetches CME event data, extracts relevant features (speed and width), trains a machine learning model, and visualizes the results.

Features

- Fetch CME data using NASA's DONKI API
- Extract CME speed, width, and calculate transit time
- Visualize CME speed vs. transit time
- Train a Random Forest Regressor to predict transit duration
- Evaluate model performance using Mean Absolute Error
- Visualize predicted vs actual transit times
- Save the trained model for future use

Technologies Used

- Python
- Pandas, NumPy
- Matplotlib
- Scikit-learn
- Requests
- Joblib

Prerequisites

- A NASA API Key: Get it from https://api.nasa.gov
- Python 3.7 or higher
- Install required libraries:

  ```bash
  pip install numpy pandas matplotlib scikit-learn requests joblib

  Certainly! Here's the same README.md content in plain text without emojis or symbols:


---


How to Run

1. Replace the placeholder API key with your NASA API key:

NASA_API_KEY = "YOUR_API_KEY"


2. Run the Python script:

python cme_transit_predictor.py



Output

Scatter plot: CME Speed vs Transit Time

Mean Absolute Error of the model predictions

Scatter plot: Predicted vs Actual transit hours

Trained model saved as cme_transit_rf_model.joblib


Dataset Description

The dataset is dynamically built using DONKI API and includes:

speed: CME speed in km/s

width: Angular width (2 × halfAngle)

transit_hours: Time between CME start and Earth impact


Sample Output

Retrieved 157 CME events  
Dataset: 89 usable records  
Mean Absolute Error (hours): 5.43  
Model saved as cme_transit_rf_model.joblib

Notes

Events with missing or incomplete analysis data are automatically skipped.

The model uses only speed and width as predictors.


This project is built using NASA's publicly available data.

---

Let me know if you want a short version or a Jupyter Notebook version of this!

