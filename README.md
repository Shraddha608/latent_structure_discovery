# Latent Structure Discovery in Radio Signal Recordings

## 📌 Project Overview
This project explores hidden patterns and relationships in radio signal recordings using **Principal Component Analysis (PCA)**. It aims to reduce the dimensionality of extracted signal features while retaining maximum information.

The project uses the RadioML 2016.10A dataset, containing radio signals from 11 modulation classes across different Signal-to-Noise Ratio (SNR) levels.

## 🎯 Objectives
- Explore and preprocess radio signal recordings.
- Extract statistical and frequency-domain features.
- Analyze feature relationships and redundancy.
- Apply PCA for dimensionality reduction.
- Evaluate information retention using explained variance and reconstruction error.
- Visualize patterns and class separation through a Streamlit dashboard.

## 🛠️ Technologies Used
- Python
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- Plotly
- Streamlit
- Jupyter Notebook

## 📊 Key Results
- Dataset contains **22,000 signal recordings**.
- Extracted **12 numerical features** from each recording.
- Reduced the feature space from **12 to 7 principal components**.
- Retained approximately **95.09% of the total variance**.
- Evaluated dimensionality reduction using reconstruction MSE.
- Analyzed class separation using 2D and 3D PCA projections.

## 📁 Project Structure
```text
Radio-Signal-Latent-Structure/
│
├── notebooks/
│   ├── 01_Dataset_Exploration.ipynb
│   ├── 02_Signal_Preprocessing.ipynb
│   ├── 03_Feature_Extraction.ipynb
│   ├── 04_Baseline_Analysis.ipynb
│   ├── 05_feature_analysis.ipynb
│   ├── 06_pca_analysis.ipynb
│   ├── 07_reconstruction_evaluation.ipynb
│   └── 08_class_separation.ipynb
│
├── outputs/
├── app.py
```

Dataset link:
https://github.com/radioML/dataset 
[RadioML 2016.01a]

1. Clone the repository:
```bash
git clone <repository-url>
```

2. Install the required libraries:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn plotly streamlit
```

3. Run the Streamlit dashboard:
```bash
streamlit run app.py
```

## 💡 Conclusion
The project demonstrates how PCA can identify a lower-dimensional representation of radio signal features while preserving a significant amount of information. It also provides insights into feature relationships, reconstruction quality, and modulation-class separation.

## 👩‍💻 Authors
- Shraddha Sharma
- Angelica Dhadwal
