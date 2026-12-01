# Machine Learning Notes

A collection of hands-on Jupyter notebooks I wrote while studying data science and machine learning. Each notebook mixes short theory notes with runnable code, plots and my own interpretation of the results.

## Contents

### 01 · Data preprocessing
| Notebook | Topics |
|---|---|
| [missing_values.ipynb](01-data-preprocessing/missing_values.ipynb) | Detecting and simulating missing values, visualising with `missingno`, mean/median/mode imputation, KNN and regression imputation |
| [data_preprocessing.ipynb](01-data-preprocessing/data_preprocessing.ipynb) | Outlier detection with IQR, label and one-hot encoding, log transformation, data consistency, train/test split, mini project: cleaning the Boston Housing dataset |
| [dataset_preprocessing_and_visualization.ipynb](01-data-preprocessing/dataset_preprocessing_and_visualization.ipynb) | Building and analysing a sample customer dataset, correlation analysis, a full tour of Matplotlib and Seaborn plots and when to use each |
| [normalization.ipynb](01-data-preprocessing/normalization.ipynb) | Min-Max, Z-score, Robust scaling and log transformation, manual formulas vs. scikit-learn scalers, choosing the right method |

### 02 · Feature extraction
| Notebook | Topics |
|---|---|
| [feature_extraction.ipynb](02-feature-extraction/feature_extraction.ipynb) | Text features: Bag of Words, TF-IDF, word embeddings, FastText with 2D visualisation on the IMDB reviews dataset |
| [feature_extraction_images.ipynb](02-feature-extraction/feature_extraction_images.ipynb) | Image features with OpenCV and scikit-image: colour histograms, Sobel edges, Harris corners, hand-crafted vs. CNN features |

### 03 · Machine learning
| Notebook | Topics |
|---|---|
| [machine_learning_intro.ipynb](03-machine-learning/machine_learning_intro.ipynb) | ML terminology and learning types, KNN with the elbow method (UCI Heart Disease), decision trees (Iris), logistic regression |

### 04 · Dimensionality reduction
| Notebook | Topics |
|---|---|
| [pca.ipynb](04-dimensionality-reduction/pca.ipynb) | Principal Component Analysis, reducing 4 features to 2 and 3 components, 2D/3D visualisation of the Iris dataset |

## Datasets

Most notebooks use datasets built into scikit-learn (Iris, Breast Cancer, Diabetes) or generate their own data. Others download data at runtime:

- Boston Housing – loaded from a public CSV URL
- UCI Heart Disease – via `ucimlrepo`
- IMDB 50K movie reviews – via `kagglehub` (needs a Kaggle account)
- `missing_values.ipynb` expects a `housing.csv` file uploaded to the working directory

## Running the notebooks

The notebooks were written in Google Colab, so the easiest way is to open them there. To run locally:

```bash
pip install -r requirements.txt
jupyter notebook
```

## Related projects

- [Predictive Maintenance](https://github.com/Zeynepyavuz970/Predictive_Maintenance) – failure prediction from machine sensor data with Random Forest
- [Energy Consumption Forecasting](https://github.com/Zeynepyavuz970/Energy-Consumption-Forecasting) – household energy consumption forecasting with time-series features and Random Forest
