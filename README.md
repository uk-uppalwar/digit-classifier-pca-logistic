# digit-classifier-pca-logistic
Handwritten digit recognition using PCA for dimensionality reduction (64 to 40 features, 95% variance kept) and Logistic Regression, reaching 96.1% accuracy on the scikit-learn digits dataset.
# Handwritten Digit Recognition using PCA and Logistic Regression

This project uses **Principal Component Analysis (PCA)** to reduce the number of features in the handwritten digits dataset, then trains a **Logistic Regression** model to recognise digits from 0 to 9.

## Project Files

- `pca_digit_recognition.ipynb` : the full notebook with code, graphs and results

The dataset is the **digits dataset** that comes built into scikit-learn (1,797 images of 8x8 pixels, 64 features), so no separate download is needed.

## Steps Followed

1. Loaded the digits dataset and converted it into a DataFrame
2. Visualised the digit images
3. Scaled the data using StandardScaler
4. Applied PCA to keep 95% of the variance
5. Reduced the data from **64 features to 40 features**
6. Split the data into 80% training and 20% testing
7. Trained a Logistic Regression model
8. Evaluated it using accuracy, a classification report and a confusion matrix

## Results

| Metric | Value |
|---|---|
| Original features | 64 |
| Features after PCA | 40 |
| Variance kept | 95% |
| Test accuracy | 96.1% |

## What is PCA?

PCA is a technique that reduces the number of columns in a dataset while keeping most of the important information. Here it cut 24 features (37.5% fewer) with very little loss in accuracy.

## Tools Used

Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn

## How to Run

1. Download or clone this repository
2. Install the libraries: `pip install numpy pandas matplotlib seaborn scikit-learn`
3. Open the notebook in Jupyter Notebook or Google Colab and run all cells

## Author

uk-uppalwar
