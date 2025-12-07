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


│ ├── raw/ # Original, immutable data from Kaggle


│ └── processed/ # Cleaned, transformed, and processed data


├── notebooks/ # Jupyter notebooks for analysis


│ └── exploratory/ # Exploratory data analysis and prototyping


├── src/ # Source code modules


│ ├── preprocessing/ # Data cleaning and text preprocessing scripts


│ ├── models/ # Machine learning model implementations


│ └── evaluation/ # Model evaluation and performance metrics


├── figures/ # Generated plots, charts, and visualizations


└── docs/ # Project documentation and reports

### Install required dependencies:

pip install -r requirements.txt

### Download NLTK data resources:

python
import nltk
nltk.download('stopwords')
nltk.download('punkt')
nltk.download('vader_lexicon')

## Dependencies
All required Python packages are listed in requirements.txt and include:

pandas, numpy for data manipulation

scikit-learn for machine learning

matplotlib, seaborn for visualization

nltk for natural language processing

wordcloud for text visualization

jupyter for notebook environment

## Data Source

https://www.kaggle.com/datasets/kazanova/sentiment140

This dataset is the Kaggle Sentiment140 Dataset that contains 1.6 million tweets with sentiment labels.
