# PGAIML_PROJECTS
A collection of Python and Jupyter Notebook projects covering machine learning, deep learning, computer vision, and natural language processing. The notebooks document the complete workflow for each project: problem definition, data exploration, preprocessing, model development, evaluation, and insights.

## Projects

| Project | Area | Objective | Main tools |
|---|---|---|---|
| [Project 1: FoodHub Data Analysis](Project_1_Foodhub_Full_Code_By_KIrti_Kamerkar.ipynb) | Python foundations / exploratory analysis | Analyze FoodHub order data and delivery behavior to identify operational patterns and improvement opportunities. | NumPy, pandas, Matplotlib, Seaborn |
| [AllLife Bank Personal Loan Prediction](AIML_ML_Project_2_Kirti_Kamerkar_full_code_notebook.ipynb) | Machine learning / classification | Predict whether liability customers are likely to purchase personal loans and identify important customer segments. | pandas, scikit-learn, Matplotlib, Seaborn |
| [Credit Card Customer Churn Prediction](AML_Project_Credit%20Card%20Users%20Churn%20Prediction_Kirti_Kamerkar.ipynb) | Advanced machine learning / classification | Predict credit card customer churn and compare machine-learning approaches for identifying customers at risk of leaving. | scikit-learn, XGBoost, pandas, Matplotlib |
| [Plant Seedlings Classification](CV_Project_Plant_Seedlings_Classification_by_Kirti_Kamerkar.ipynb) | Computer vision / image classification | Classify plant seedlings into species categories with convolutional neural networks. | TensorFlow, Keras, OpenCV, NumPy |
| [Food Image Classification](Food_Image_classification_week_2.ipynb) | Computer vision / image classification | Build and evaluate a CNN-based classifier for food images across multiple categories. | TensorFlow, Keras, OpenCV, NumPy |
| [NASDAQ Stock News Sentiment and Prediction](NLP_Project_NASDAQ_Stock_Prdiction_By_Kirti_Kamerkar.ipynb) | NLP / sentiment analysis | Analyze stock-related news sentiment and use it to support market prediction. | NLTK, PyTorch, XGBoost, scikit-learn |
| [Bank Customer Churn Prediction](NN_Project4_Bank_Churn_Prediction_Kirti_Kamerkar_1.ipynb) | Neural networks / classification | Build a neural-network classifier to predict whether a bank customer will leave within six months. | TensorFlow, Keras, scikit-learn |

## Repository Structure

```text
.
├── AIML_ML_Project_2_Kirti_Kamerkar_full_code_notebook.ipynb
├── AML_Project_Credit Card Users Churn Prediction_Kirti_Kamerkar.ipynb
├── CV_Project_Plant_Seedlings_Classification_by_Kirti_Kamerkar.ipynb
├── CV_Project_Plant_Seedlings_Classification_by_Kirti_Kamerkar.html
├── Food_Image_classification_week_2.ipynb
├── Labels-1.csv
├── NLP_Project_NASDAQ_Stock_Prdiction_By_Kirti_Kamerkar.ipynb
├── NN_Project4_Bank_Churn_Prediction_Kirti_Kamerkar_1.ipynb
├── NN_Project4_Bank_Churn_Prediction_Kirti_Kamerkar_1.html
└── Project_1_Foodhub_Full_Code_By_KIrti_Kamerkar.ipynb
```

The `.html` files are rendered copies of their corresponding Jupyter notebooks and can be opened directly in a browser.

## Skill Sets

- **Python Programming:** Data structures, functions, exploratory scripting, and notebook-based analysis
- **Data Analysis:** Data loading, cleaning, preprocessing, feature analysis, aggregation, and visualization
- **Machine Learning:** Logistic and linear models, decision trees, random forests, XGBoost, model comparison, and feature importance
- **Deep Learning:** Neural networks, convolutional neural networks, model training, validation, and evaluation
- **Computer Vision:** Image preprocessing, augmentation, CNN architecture development, and image classification
- **Natural Language Processing:** Text preprocessing, sentiment analysis, news summarization, and NLP-based prediction
- **Evaluation:** Accuracy, precision, recall, F1 score, confusion matrices, ROC curves, and AUC
- **Python Libraries:** pandas, NumPy, Matplotlib, Seaborn, scikit-learn, TensorFlow, Keras, OpenCV, NLTK, PyTorch, and XGBoost
- **Development Tools:** Jupyter Notebook, JupyterLab, Google Colab, Git, GitHub, and virtual environments

## Getting Started

### Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- Required packages for the selected project, including:
  - `numpy`
  - `pandas`
  - `matplotlib`
  - `seaborn`
  - `scikit-learn`
  - `tensorflow`
  - `keras`
  - `opencv-python`
  - `nltk`
  - `torch`
  - `xgboost`

### Installation

Clone the repository:

```bash
git clone https://github.com/kirti80/PGAIML_PROJECTS.git
cd PGAIML_PROJECTS
```

Create and activate a virtual environment, then install the packages used by the notebooks:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn tensorflow keras opencv-python nltk torch xgboost
```

### Run a Notebook

```bash
jupyter notebook
```

Open a notebook from the Jupyter interface and run the cells in order. Some projects use datasets or files mounted from Google Drive or hosted externally; update the data-loading paths in the notebook if your files are stored elsewhere.

Computer vision notebooks use image datasets and may benefit from a GPU runtime. If using Google Colab, upload or mount the required datasets and ensure that the notebook paths match the uploaded files.

## Dataset and Output Notes

- Several notebooks include their own data-loading, cleaning, exploratory analysis, visualization, and evaluation steps.
- `Labels-1.csv` contains image labels for a plant seedling classification project.
- HTML exports are available for the plant-seedling and bank-churn notebooks for convenient viewing without Jupyter.
- Model checkpoints, processed datasets, and generated output files are not required to view the notebooks, but may need to be downloaded or regenerated for a fresh run.

## Author

**Kirti Kamerkar**
