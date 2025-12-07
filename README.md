# Breast Cancer Tumor Size Prediction

## Project Overview
This project implements machine learning models to predict breast cancer tumor size (in millimeters) from clinical and demographic data. Using a dataset from the SEER Program of the NCI, three regression models were developed and compared: Linear Regression with Ridge regularization, Random Forest, and Neural Network.

## Dataset
- **Source:** Surveillance, Epidemiology, and End Results (SEER) Program, NCI
- **Sample size:** 4,024 female patients with breast cancer (2006-2010)
- **Features:** 15 clinical and demographic variables
- **Target:** Tumor size in millimeters
- **Dataset reference:** Jing Teng, "SEER Breast Cancer Data," IEEE Dataport (2019)


## Directory Structure
cmse492_project/


├── README.md # Project overview and documentation


├── .gitignore # Git ignore rules for Python/ML projects


├── requirements.txt # Python dependencies and packages


├── data/ # Data directory


│ └── Breast_Cancer.csv


├── notebooks/ # Jupyter notebooks for analysis


│ └── exploratory/ # Exploratory data analysis


├── src/ # Source code modules


│ ├── preprocessing/ # Data cleaning and text preprocessing scripts


│ ├── models/ # Machine learning model implementations


│ └── evaluation/ # Model evaluation and performance metrics


├── figures/ # Generated plots, charts, and visualizations


└── docs/ # Project documentation and reports

## Models Implemented
1. **Linear Regression with Polynomial Features & Ridge Regularization**
   - Simple, interpretable baseline
   - Polynomial degree: 1-2
   - L2 regularization (Ridge)

2. **Random Forest Regressor**
   - Ensemble of decision trees
   - Hyperparameter tuning for tree depth and count

3. **Neural Network (MLPRegressor)**
   - Multi-layer perceptron
   - 1-2 hidden layers, ReLU activation
   - L2 regularization

## Results Summary
| Model | RMSE (mm) | MAE (mm) | R² | Training Time (s) |
|-------|-----------|----------|-----|-------------------|
| Linear Regression | 10.92 | 7.16 | 0.765 | 0.0039 |
| Random Forest | 11.26 | 7.11 | 0.750 | 0.4787 |
| Neural Network | 10.99 | 7.08 | 0.762 | 2.0215 |

**Best Model:** Linear Regression (lowest RMSE, fastest training, most interpretable)

## Key Findings
- Simple linear models outperformed more complex approaches
- Most important features: T Stage, AJCC Stage, positive lymph nodes
- Clinical interpretability is crucial for medical applications
- Model achieves clinically relevant accuracy (~11 mm RMSE)

## How to Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/cmse492_project.git
   cd cmse492_project

Install dependencies:
   pip install -r requirements.txt

Course Information
Course: CMSE 492 - Machine Learning
University: Michigan State University
Semester: Fall 2025

Author
Shanze Owais
Department of Computational Mathematics, Science and Engineering
Michigan State University

License
This project is for academic purposes as part of CMSE 492 coursework.

   
