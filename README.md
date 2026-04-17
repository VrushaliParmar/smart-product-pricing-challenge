<h1 align="center">🧠 Smart Product Pricing Challenge</h1>

<p align="center">
ML Challenge 2025 | Smart Product Pricing Prediction using Text & Image Features
</p>

<p align="center">

<img src="https://img.shields.io/badge/Machine%20Learning-Project-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Python-ML-yellow?style=for-the-badge&logo=python">
<img src="https://img.shields.io/badge/NLP-Text%20Analysis-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/Computer%20Vision-Image%20Features-green?style=for-the-badge">

</p>

---

# 📌 Project Overview

Pricing products correctly is crucial for e-commerce platforms. Incorrect pricing can lead to **revenue loss, reduced competitiveness, and poor customer engagement**.

This project builds a **machine learning model that predicts product prices using both textual and visual information**.

The model learns from:

📝 Product **titles and descriptions**  
🖼 Product **images**  
📊 Structured **dataset features**

By combining **text + image features**, the system improves prediction accuracy using **multi-modal machine learning**.

---

# 🎯 Objectives

- Predict product prices using machine learning
- Extract insights from product descriptions
- Use image features to improve prediction accuracy
- Compare multiple ML models
- Evaluate performance using regression metrics

---

# 🧠 Technologies Used

### Programming

- Python

### Machine Learning

- Scikit-learn  
- TensorFlow / Keras

### Data Processing

- Pandas  
- NumPy

### Visualization

- Matplotlib  
- Seaborn

### Computer Vision

- OpenCV

### Development Environment

- Google Colab

---

# 📊 Project Architecture
## 🏗️ Architecture Diagram

```mermaid
flowchart LR

A[Dataset] --> B[Text Processing]
A --> C[Image Processing]

B --> B1[Tokenization]
B --> B2[TF-IDF / Embeddings]

C --> C1[Image Preprocessing]
C --> C2[CNN Feature Extraction]

B1 --> D[Feature Fusion]
B2 --> D
C1 --> D
C2 --> D

D --> E[Machine Learning Model]

E --> F[Price Prediction]
```

---

# 📈 Exploratory Data Analysis

The dataset was analyzed to understand pricing trends and feature importance.

Key insights include:

- Distribution of product prices
- Relationship between product descriptions and price
- Image feature impact on product value
- Category-wise pricing trends

Visualization techniques used:

- Histograms
- Distribution plots
- Correlation heatmaps
- Feature importance graphs

---

# 🤖 Model Training

Multiple machine learning models were implemented and compared:

| Model | Purpose |
|-----|-----|
| Linear Regression | Baseline model |
| Random Forest | Non-linear feature learning |
| Gradient Boosting | Improved predictive accuracy |
| Neural Networks | Deep learning approach |

Models were trained using:

- Text-based features
- Image-based features
- Combined multi-modal features

---

# 📊 Model Evaluation

Model performance was evaluated using regression metrics:

| Metric | Purpose |
|------|------|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Model accuracy |

These metrics helped determine the **best performing model for price prediction**.

---

# 🚀 Key Highlights

✔ Multi-modal machine learning  
✔ Combination of **text + image features**  
✔ Full ML pipeline implementation  
✔ Data preprocessing & feature engineering  
✔ Model comparison and evaluation  
✔ Insightful data visualization

---

# 📌 Future Improvements

- Deploy the model as a **web application**
- Integrate **deep learning models**
- Use **transformer-based NLP models**
- Improve image feature extraction with **transfer learning**
- Real-time price prediction API

---

# 👩‍💻 Author

**Vrushali Parmar**

B.Tech Electronics & Telecommunication Engineering  
Cummins College of Engineering for Women, Pune

Interests:

Machine Learning  
Data Analytics  
VLSI Design  
Software Development

---

<p align="center">

⭐ If you found this project interesting, consider **starring the repository!**

</p>
