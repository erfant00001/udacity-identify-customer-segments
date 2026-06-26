# Identify Customer Segments (Arvato)

![Python](https://img.shields.io/badge/Python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-PCA%20%2B%20KMeans-f7931e) ![License](https://img.shields.io/badge/License-MIT-green) ![Udacity](https://img.shields.io/badge/Udacity-Intro%20to%20Machine%20Learning-02b3e4)

An **unsupervised learning** project that applies dimensionality reduction and clustering to demographic data to identify the parts of the population that best describe the **core customer base** of a German mail-order company.

> Completed for the **Udacity — Intro to Machine Learning Nanodegree** (Unsupervised Learning).

## Overview

The notebook cleans a large, mixed-type demographics dataset (assessing and handling missing values, re-encoding categorical and mixed features, imputing and scaling), reduces it with **PCA**, and applies **K-Means** clustering. Comparing the cluster proportions of the customer base against the general population reveals which segments are **over-** and **under-represented** among customers.

## ⚠️ Data notice — important

The raw demographics datasets used in this project — `Udacity_AZDIAS_Subset.csv` (general population) and `Udacity_CUSTOMERS_Subset.csv` (customers) — are **proprietary data owned by Arvato / Bertelsmann**, provided to Udacity students under a strict data-use agreement that **prohibits public redistribution**. They are therefore **intentionally excluded** from this repository and are **not** committed via Git LFS either.

Only the following non-proprietary supporting files are shared:

| File | Description |
|------|-------------|
| `Identify_Customer_Segments.ipynb` | The complete project notebook (code + analysis) |
| `Data_Dictionary.md` | Description of the dataset's features |
| `AZDIAS_Feature_Summary.csv` | Per-feature type / missing-value summary |

To run the notebook you must supply the original datasets from your own Udacity course materials.

## Acknowledgements

Starter code, data dictionary, and specification provided by **Udacity** in partnership with **Arvato Financial Solutions**. Implementation by Erfan Taatizadeh.

## ⚠️ Academic integrity

Shared as a personal portfolio / learning reference. If you are enrolled in this Nanodegree, do **not** submit this code as your own — see the [Udacity Honor Code](https://www.udacity.com/legal/en-us/honor-code).

## License

[MIT License](LICENSE) for the author's contributions; Udacity starter code and the (excluded) datasets remain the property of Udacity / Arvato.
