# A05 Machine Learning with Python

Notebooks and datasets for the **A05 Machine Learning with Python** course of Amsterdam Data Academy.

## How to use the notebooks

1. Click **Open in Colab** next to a notebook below. It opens in Google Colab; you only need a Google account.
2. To keep your work, choose **File > Save a copy in Drive** in Colab. Your copy is yours to edit; the version in this repository does not change.
3. Work through the notebook from top to bottom and run every cell in order.

## Notebooks

| Module | Notebook | Open |
| --- | --- | --- |
| Module 1 | [1.1-scikit-learn-and-linear-regression](module-1/1.1-scikit-learn-and-linear-regression.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A05/blob/main/module-1/1.1-scikit-learn-and-linear-regression.ipynb) |
| Module 1 | [1.2-linear-regression-advanced](module-1/1.2-linear-regression-advanced.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A05/blob/main/module-1/1.2-linear-regression-advanced.ipynb) |
| Module 2 | [2.1-classification](module-2/2.1-classification.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A05/blob/main/module-2/2.1-classification.ipynb) |
| Module 2 | [2.2-the-details-of-modeling](module-2/2.2-the-details-of-modeling.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A05/blob/main/module-2/2.2-the-details-of-modeling.ipynb) |
| Module 2 | [2.3-practice-wine-quality](module-2/2.3-practice-wine-quality.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A05/blob/main/module-2/2.3-practice-wine-quality.ipynb) |
| Module 3 | [3.1-time-series](module-3/3.1-time-series.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A05/blob/main/module-3/3.1-time-series.ipynb) |
| Module 3 | [3.2-clustering](module-3/3.2-clustering.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A05/blob/main/module-3/3.2-clustering.ipynb) |
| Module 3 | [3.3-neural-networks](module-3/3.3-neural-networks.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A05/blob/main/module-3/3.3-neural-networks.ipynb) |
| Module 3 | [3.4-final-assignment](module-3/3.4-final-assignment.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A05/blob/main/module-3/3.4-final-assignment.ipynb) |

## Data

The notebooks load their data straight from the `data` folder of this repository through `DATA_URL`, so there is nothing to download or upload.

| File | Source | Used in |
| --- | --- | --- |
| `iris.csv` | Iris flower measurements (R. A. Fisher) | 1.1, 2.1, 2.2, 2.3, 3.1, 3.2 |
| `churn_data.csv` | Customer churn data (10,000 customers), the case used throughout the course | 1.1, 2.1 |
| `winequality-red.csv` | Wine Quality (red), Cortez et al. 2009, [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality), CC BY 4.0 | 2.3 |
| `Mall_Customers.csv` | Mall customer data for clustering | 3.2 |
| `sample-superstore.xlsx` | Sample Superstore sales data | 3.1 |

## For teachers

- This repository is the single source for the course notebooks. Change a notebook here (via a pull request), not in a copy in Google Drive, so every student gets the same version.
- The links in the Rise modules point to the **Open in Colab** links above.
- Solutions are in the private repository `A05-solutions`.
