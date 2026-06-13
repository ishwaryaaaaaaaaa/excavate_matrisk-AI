# MatRisk AI: Physics-Aware Material Property Prediction

## Overview

MatRisk AI is a materials informatics project developed for **Task 1 of the EXCAVATE COMPOSIT 31st Edition (2026)** challenge. The goal is to build a physics-aware machine learning pipeline capable of predicting important material properties directly from compositional and structural-summary information.

The project combines domain knowledge from materials science with machine learning techniques such as **Random Forest** and **XGBoost** to model complex composition–structure–property relationships.

---

## Dataset

**Dataset:** `DS1_material_properties_5500.csv`

### Statistics

* **5,500 materials**
* **6 target properties**
* **191 initial features**
* **178 features after pruning**
* **75 features selected per target**

### Target Properties

| Property         | Symbol | Domain        |
| ---------------- | ------ | ------------- |
| Bulk Modulus     | K      | Mechanical    |
| Shear Modulus    | G      | Mechanical    |
| Poisson Ratio    | ν      | Mechanical    |
| Band Gap         | Eg     | Electronic    |
| Formation Energy | Ef     | Thermodynamic |
| Density          | ρ      | Structural    |

---

## Key Features

### Physics-Aware Data Cleaning

Physical constraints were enforced to prevent the model from learning unphysical behavior:

* Bulk Modulus > 0
* Shear Modulus > 0
* Density > 0
* −1 < Poisson Ratio < 0.5

---

### Feature Engineering

The feature pipeline combines:

#### 1. Composition-Based Features

* Number of elements
* Atomic fraction statistics
* Composition entropy
* Stoichiometric descriptors

#### 2. Magpie Features

* Atomic number statistics
* Electronegativity statistics
* Valence electron information
* Covalent radius distributions

#### 3. Structural Summary Features

* Crystal system
* Space group number
* Number of sites
* Volume per site
* Atomic density

#### 4. Physics-Informed Features

* Valence electron concentration (VEC)
* Ionic character descriptors
* Packing proxies
* Bond-length scales
* Cohesive energy density proxies
* Transition metal fraction

---

## Data Leakage Prevention

A strict leakage-safe workflow was implemented.

### Removed from Feature Matrix

* All target properties
* `is_metal`
* `is_stable`
* `energy_above_hull_eV`

### Group-Based Splitting

The dataset was split using **GroupShuffleSplit** with chemical formula as the grouping key.

This ensures:

* No formula overlap between train and test sets
* More realistic generalization performance
* Scientifically defensible evaluation

---

## Machine Learning Models

### Regression Models

* Random Forest Regressor
* XGBoost Regressor

### Band Gap Prediction

A two-stage strategy was used:

1. Metal vs Non-Metal Classification
2. Band Gap Regression for Non-Metals

### Poisson Ratio

Rather than predicting directly, Poisson Ratio was derived using:

ν = (3K − 2G) / (2(3K + G))

This guarantees physical consistency.

---

## Preprocessing Pipeline

1. Median Imputation
2. Mode Imputation
3. Log Transformation
4. Standard Scaling
5. One-Hot Encoding
6. Correlation Pruning
7. Target-Specific Feature Selection

All preprocessing steps were fitted exclusively on the training set.

---

## Results

### Regression Performance

| Target           | Best Model         | R²      |
| ---------------- | ------------------ | ------- |
| Density          | Random Forest      | 0.7708  |
| Formation Energy | Random Forest      | 0.1003  |
| Band Gap         | Two-Stage Pipeline | 0.0889  |
| Bulk Modulus     | Random Forest      | 0.0087  |
| Shear Modulus    | Random Forest      | -0.0021 |
| Poisson Ratio    | Derived            | -0.0368 |

### Band Gap Classification

| Metric   | Score  |
| -------- | ------ |
| Accuracy | 77.14% |
| F1 Score | 0.835  |

---

## Key Insights

### What Worked Well

* Density prediction achieved the strongest performance (**R² = 0.77**)
* Band-gap classification effectively distinguished metals from non-metals
* 100% physical validity was maintained
* Leakage-safe evaluation improved reliability

### Challenges

Elastic properties (Bulk Modulus and Shear Modulus) showed weak performance because they depend heavily on:

* Crystal geometry
* Local atomic connectivity
* Bond topology
* Coordination environments

These effects cannot be fully captured using tabular descriptors alone.

---

## Future Improvements

* Integrate CIF structural files
* Implement CGCNN (Crystal Graph Convolutional Neural Networks)
* Explore Graph Neural Networks (GNNs)
* Add SHAP explainability analysis
* Build hybrid graph + tabular models
* Experiment with ensemble stacking methods
* Explore multi-task learning

---

## Tech Stack

### Libraries

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Matminer
* Matplotlib
* Seaborn

### ML Techniques

* Random Forest
* XGBoost
* Feature Engineering
* Feature Selection
* GroupShuffleSplit
* Classification & Regression

---

## Project Outcome

MatRisk AI demonstrates how physics-aware feature engineering and leakage-safe machine learning can be used to predict material properties from composition and structural summaries. The project serves as a strong baseline for materials informatics and provides a roadmap toward future graph-based material property prediction systems.
