# 💻 Hardware Benchmark Prediction using ML

## 📖 About The Project
The **Hardware Benchmark Prediction** project is a comprehensive Machine Learning and Data Science study. The primary objective is to build predictive models that can accurately estimate the performance benchmark scores (PassMark / G3DMark) of modern **CPUs and GPUs** based on their hardware specifications, such as TDP, Price, and architectural category.

*Note: The project was previously named "AI Benchmark Prediction" due to the use of Artificial Intelligence (Machine Learning) to predict benchmarks, but its core focus is predicting hardware (CPU/GPU) benchmark scores.*

This repository showcases an end-to-end data analysis pipeline, starting from cleaning and merging large datasets (`gpu_benchmarks.csv` and `cpu_benchmarks.csv`), handling missing values, exploratory data analysis (EDA), and ultimately training various regression models to find the most accurate predictor.

### Key Features
- **Data Engineering:** Combines and processes diverse datasets of CPU and GPU specifications.
- **Model Training & Evaluation:** Trains multiple ML algorithms, including Random Forest Regressor, Linear Regression, Decision Trees, and K-Nearest Neighbors (KNN).
- **Performance Metrics:** Evaluates models using MAE, MSE, and R² scores to ensure robust predictive power.
- **Structured Codebase:** Organized neatly within Jupyter Notebooks (`main.ipynb`) for easy reproducibility.

## 🛠️ Built With
- **Language:** Python
- **Libraries:** Pandas, Scikit-Learn (scikit-learn), NumPy, Matplotlib, Seaborn

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook

### Installation
1. Clone the repo:
   ```sh
   git clone https://github.com/yourusername/ai-benchmark-prediction.git
   ```
2. Navigate into the code directory:
   ```sh
   cd "ai-benchmark-prediction/Kod ve Veriseti"
   ```
3. Install dependencies:
   ```sh
   pip install pandas scikit-learn numpy matplotlib seaborn jupyter
   ```
4. Run the Jupyter Notebook:
   ```sh
   jupyter notebook main.ipynb
   ```

## 📈 Use Case & Purpose
This project validates strong analytical thinking, data preprocessing, and the practical implementation of machine learning regression algorithms. It is highly relevant for any Data Science, Data Analyst, or AI-focused software engineering applications.
