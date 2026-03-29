# Network Intrusion Detection System

A hybrid machine learning and deep learning project to detect network intrusions using supervised, unsupervised, and deep learning techniques on a large-scale dataset.

---

## 🚀 Features
- Handles large-scale dataset (2.8M+ records, 79 features)
- Combines supervised, unsupervised, and deep learning approaches
- Feature selection using variance threshold and correlation filtering
- Model comparison across Isolation Forest, Autoencoder, and Random Forest

---

## 🛠️ Tech Stack
- Python
- NumPy, Pandas, Scikit-learn
- Deep Learning (Autoencoder)

---

## 📂 Dataset
- CICIDS2017 Dataset
- ~2.8 Million rows, 79 features
- Highly imbalanced network traffic data

---

## ⚙️ Models Used

### 🔹 Isolation Forest (Unsupervised)
- Applied anomaly detection on network traffic
- Used for baseline unsupervised performance

### 🔹 Autoencoder (Deep Learning)
- Reconstruction-based anomaly detection
- Feature reduction using:
  - Variance Threshold
  - Correlation Filtering

### 🔹 Random Forest (Supervised)
- Trained on labeled data
- Applied Cross Validation for robust performance

---

## 📊 Results

### 🔸 Isolation Forest
- ROC-AUC: 0.5735  
- F1 Score: 0.3015  
- Precision: 0.2533  
- Recall: 0.3724  

```
Confusion Matrix:
[[321261  93513]
 [ 53454  31722]]
```

---

### 🔸 Autoencoder
- ROC-AUC: 0.7371  
- F1 Score: 0.5569  
- Precision: 0.5403  
- Recall: 0.5745  

```
Confusion Matrix:
[[373143  41631]
 [ 36239  48937]]
```

---

### 🔸 Random Forest (Best Model 🚀)
- ROC-AUC: 0.9997  
- Mean CV F1 Score: 0.9962  

```
Confusion Matrix:
[[414459    315]
 [   347  84829]]
```

---

## 📌 Key Insights
- Random Forest significantly outperformed unsupervised and deep learning models
- Autoencoder improved detection over Isolation Forest
- Feature selection (variance + correlation filtering) boosted deep learning performance
- Cross-validation ensured robustness of supervised model

---

## 🔮 Future Improvements
- Real-time intrusion detection system
- Deployment using Flask / FastAPI
- Experiment with advanced DL models (LSTM, Transformer)
