# Malware Detection Models

This directory contains trained machine learning models for detecting Android malware based on behavioral features from the KronoDroid dataset.

## Model Summary

| Model File | Type | Training Method | Architecture | Target Platform |
| :--- | :--- | :--- | :--- | :--- |
| `autoencoder.tflite` | TFLite | Anomaly Detection (Benign Only) | 128-64-32-64-128 | Mobile/Edge |
| `autoencoder_benign_sklearn.pkl` | Scikit-learn | Anomaly Detection (Benign Only) | 128-64-32-64-128 | Python/Server |
| `sklearn_mlp_model.pkl` | Scikit-learn | Supervised Classification | 128-64-32 | Python/Server |

---

## Detailed Model Descriptions

### 1. Autoencoder (TFLite)
- **File**: `autoencoder.tflite`
- **Goal**: Lightweight, edge-compatible anomaly detection.
- **How it works**: It was trained to reconstruct benign behavioral patterns. When it encounters malware, the reconstruction error (MSE) is significantly higher, allowing it to flag the sample as malicious.
- **Training Script**: `train_autoencoder_tf.py`

### 2. Benign Autoencoder (Sklearn)
- **File**: `autoencoder_benign_sklearn.pkl`
- **Goal**: Serve as a baseline for reconstruction-based detection in Python environments.
- **Architecture**: Deep MLPRegressor acting as a bottleneck autoencoder.
- **Training Script**: `train_autoencoder.py`

### 3. MLP Classifier (Sklearn)
- **File**: `sklearn_mlp_model.pkl`
- **Goal**: Standard supervised binary classification (Malware vs. Benign).
- **How it works**: Uses a multi-layer perceptron to learn the decision boundary between classes.
- **Training Script**: `train_sklearn.py`

## Usage

### Using the Sklearn Models
```python
import joblib
import numpy as np

# Load model
model = joblib.load('saved_models/sklearn_mlp_model.pkl')

# Predict (Assuming X is preprocessed features)
prediction = model.predict(X_test)
```

### Using the TFLite Model
```python
import tensorflow as tf

# Load the TFLite model and allocate tensors.
interpreter = tf.lite.Interpreter(model_path="saved_models/autoencoder.tflite")
interpreter.allocate_tensors()

# Get input and output tensors.
input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()

# Test the model on input data.
interpreter.set_tensor(input_details[0]['index'], input_data)
interpreter.invoke()

# The output is the reconstructed input
reconstructed_data = interpreter.get_tensor(output_details[0]['index'])
mse = np.mean(np.square(input_data - reconstructed_data))
```

## Dataset Reference
The models were trained using the **KronoDroid Dataset (2021)**, focusing on real-device and emulator-based behavioral traces.
