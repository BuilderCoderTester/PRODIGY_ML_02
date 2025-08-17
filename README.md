# 🛍️ Customer Segmentation using K-Means Clustering

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue)](https://python.org)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0%2B-orange)](https://scikit-learn.org)
[![Plotly](https://img.shields.io/badge/Plotly-5.0%2B-green)](https://plotly.com)
[![License](https://img.shields.io/badge/License-MIT-red)](LICENSE)

A comprehensive customer segmentation analysis using **K-Means clustering** to identify distinct customer groups based on demographic and behavioral data. This project provides both **interactive 3D visualizations** and **automated optimal cluster selection**.

## 🎯 Project Overview

This project analyzes customer data from a mall to identify distinct customer segments using machine learning clustering techniques. The analysis helps businesses understand their customer base and develop targeted marketing strategies.

### Key Features
- 🤖 **Automated Optimal Cluster Selection** using Elbow Method and Silhouette Analysis
- 📊 **Interactive 3D Visualizations** with Plotly (Colab) and static fallback (Kaggle)
- 🔍 **Comprehensive Cluster Analysis** with detailed statistics and interpretations
- 💾 **Model Persistence** - Save and reuse trained models
- 🌐 **Multi-Platform Compatibility** - Works in Colab, Kaggle, and local environments

## 📁 Dataset

**Source**: [Customer Segmentation Tutorial in Python](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

**Features**:
- `CustomerID`: Unique customer identifier
- `Gender`: Male/Female
- `Age`: Customer age in years
- `Annual Income (k$)`: Annual income in thousands of dollars
- `Spending Score (1-100)`: Score assigned by mall based on spending behavior

## 🛠️ Installation

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib plotly kagglehub joblib
```

### Optional (for image export)
```bash
pip install kaleido
```

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/customer-segmentation.git
cd customer-segmentation
```

### 2. Run the Analysis
```python
# Import required libraries
import kagglehub
import pandas as pd
import numpy as np
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.metrics import silhouette_score

# Download dataset
path = kagglehub.dataset_download("vjchoudhary7/customer-segmentation-tutorial-in-python")

# Run the complete analysis (see full code in main script)
```

### 3. View Results
- **Interactive 3D Plot**: Displays automatically in Colab
- **Static 3D Plot**: Fallback for Kaggle/local environments
- **Saved Models**: `kmeans_model.pkl` and `scaler_model.pkl`

## 📊 Analysis Workflow

### 1. **Data Preprocessing**
- Handle missing values
- One-hot encode categorical variables (Gender)
- Feature scaling using StandardScaler

### 2. **Optimal Cluster Selection**
- **Elbow Method**: Find the "elbow" in WCSS curve
- **Silhouette Analysis**: Evaluate cluster separation quality
- **Automated Selection**: Choose optimal k based on silhouette score

### 3. **Clustering & Visualization**
- Apply K-Means with optimal parameters
- Generate interactive 3D scatter plots
- Create comprehensive cluster analysis

### 4. **Model Persistence**
- Save trained models for future predictions
- Export cluster assignments and analysis

## 📈 Sample Results

### Optimal Cluster Analysis
```
Optimal number of clusters: 5
Silhouette Score: 0.5532
Total customers analyzed: 200

Cluster 0: Young Budget-Conscious (38 customers)
├── Age: 25.3 ± 5.2 years
├── Income: $26.3k ± $8.1k
├── Spending Score: 20.9 ± 8.7
└── Dominant Gender: Female

Cluster 1: Premium Customers (23 customers)
├── Age: 32.7 ± 6.8 years
├── Income: $88.2k ± $9.4k
├── Spending Score: 82.1 ± 9.2
└── Dominant Gender: Female
```

## 🎨 Visualization Features

### Interactive 3D Plot (Colab)
- **Rotate**: Click and drag to rotate view
- **Zoom**: Mouse wheel to zoom in/out
- **Hover**: Detailed customer information
- **Legend**: Toggle cluster visibility

### Static 3D Plot (Kaggle)
- High-quality matplotlib 3D visualization
- Professional styling and color schemes
- Cluster centroids marked with red diamonds

## 🔧 Platform Compatibility

| Platform | Interactive Plot | Static Plot | HTML Export |
|----------|------------------|-------------|-------------|
| **Google Colab** | ✅ Full Support | ✅ Available | ✅ Yes |
| **Kaggle Kernel** | ❌ Limited | ✅ Full Support | ✅ Yes |
| **Jupyter Local** | ✅ Full Support | ✅ Available | ✅ Yes |
| **VS Code** | ✅ Full Support | ✅ Available | ✅ Yes |

## 📁 Project Structure

```
customer-segmentation/
│
├── customer_segmentation.py    # Main analysis script
├── kmeans_model.pkl           # Trained K-means model
├── scaler_model.pkl           # Feature scaler
├── interactive_3d_clustering.html # Interactive visualization
├── README.md                  # Project documentation
└── requirements.txt           # Dependencies
```

## 🧠 Customer Segments Identified

### 1. 🎓 Young Budget-Conscious
- **Demographics**: Young adults (20-30 years)
- **Behavior**: Low income, conservative spending
- **Strategy**: Value-based marketing, budget-friendly products

### 2. 💼 Middle-Income Moderate
- **Demographics**: Middle-aged professionals (30-50 years)
- **Behavior**: Moderate income and spending
- **Strategy**: Quality-focused, lifestyle products

### 3. 💎 Premium Customers
- **Demographics**: High earners across age groups
- **Behavior**: High income, high spending
- **Strategy**: Luxury products, premium services

### 4. 🛡️ Mature Conservative
- **Demographics**: Older customers (45+ years)
- **Behavior**: Stable income, cautious spending
- **Strategy**: Trust-based marketing, practical products

### 5. 🎯 Mixed Segment
- **Demographics**: Diverse age and income
- **Behavior**: Variable spending patterns
- **Strategy**: Personalized approach, A/B testing

## 📊 Model Performance Metrics

- **Silhouette Score**: 0.55+ (Good cluster separation)
- **Inertia**: Optimized through elbow method
- **Cluster Balance**: Reasonably distributed segments
- **Feature Importance**: All features contribute meaningfully

## 🎯 Business Applications

### Marketing Strategy
- **Targeted Campaigns**: Customize messaging per segment
- **Product Development**: Align with segment preferences
- **Pricing Strategy**: Segment-based pricing models

### Operational Insights
- **Inventory Management**: Stock based on segment preferences
- **Store Layout**: Optimize for dominant segments
- **Customer Service**: Tailor service levels

### Growth Opportunities
- **Cross-selling**: Identify upselling opportunities
- **Customer Acquisition**: Target lookalike audiences
- **Retention**: Segment-specific loyalty programs

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Development Setup
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Dataset**: Kaggle's Customer Segmentation Tutorial dataset
- **Libraries**: Scikit-learn, Plotly, Pandas, NumPy
- **Inspiration**: Real-world customer analytics challenges

## 📧 Contact

**Your Name** - your.email@example.com

**Project Link**: https://github.com/yourusername/customer-segmentation

---

⭐ **Star this repository** if you found it helpful!

### 🚀 Next Steps
- [ ] Add DBSCAN clustering comparison
- [ ] Implement customer lifetime value prediction
- [ ] Create web dashboard with Streamlit
- [ ] Add time-series analysis for customer behavior trends
