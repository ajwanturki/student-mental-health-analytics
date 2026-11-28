# Student Mental Health Analytics — اتّزان

Statistical and Machine Learning Analysis of Student Mental Health

[Portfolio case study](https://ajwanturki.github.io/projects/student-depression.html)

## Project details

- **Field:** Statistical Analysis · Machine Learning · Data Analytics

- **Context:** Analytical study

- **Tools:** Regression · K-Means · Hierarchical clustering · Classification · PCA

- **Contribution:** Regression · Clustering · Classification · Anomaly detection

## Repository scope

This repository documents the portfolio case study. Original implementation files and datasets are not included.

## Overview

Student Mental Health Analytics is an analytical study exploring student mental health-related data through statistical methods and machine learning.

The project investigates relationships and patterns in the dataset and examines the insights that different analytical approaches can provide.

## Research Question

Students' experiences involve academic, lifestyle, and personal factors that may be associated with mental health-related indicators.

The project asks how statistical analysis and machine learning can help examine these relationships and reveal patterns that may not be apparent through direct observation.

## Data Exploration

The initial phase examined dataset characteristics, available variables, distributions, and potential relationships.

This exploration provided a foundation for selecting analytical methods and interpreting their outputs within the dataset's context.

## Regression Analysis

Simple and multiple regression were used to investigate relationships between variables and examine how effectively linear models explain variation in the studied indicators.

For the multiple regression shown in the project material, R² was 0.0179 and adjusted R² was 0.0172, indicating low explanatory power. Association does not establish causation.

## Clustering

K-Means and hierarchical clustering were used to explore groups of observations with similar characteristics without relying on predefined labels.

The documented K-Means analysis selected two clusters. A silhouette score of approximately 0.18 indicates limited separation, so the groups should be interpreted cautiously.

## Classification

Classification models examined whether the categories represented in the dataset could be distinguished.

The documented comparison included logistic regression, a decision tree, and random forest. The confusion matrices show similar results for logistic regression and random forest, while the decision tree performed less evenly in the displayed experiment.

## Model Evaluation

ROC curves compare the classifiers' ability to distinguish between categories across decision thresholds.

The displayed AUC values are 0.58 for logistic regression and 0.55 for both the decision tree and random forest, indicating limited discrimination in this experiment.

## Anomaly Detection

The project examined unusual observations using Z-Score, Isolation Forest, and Local Outlier Factor after standardizing numerical features.

The report notes that Z-Score identified fewer extreme cases, while Isolation Forest and Local Outlier Factor marked more observations as anomalous. PCA was used to visualize the results in two dimensions.

## Findings

The study highlights the value of combining analytical methods to examine data from different perspectives.

Regression experiments showed limited explanatory power, while clustering, classification, and anomaly detection provided additional views of the dataset's structure.

## Study Limitations

The findings are limited to the dataset and methods used. They do not establish causal relationships or provide clinical diagnoses.

Results should be interpreted as analytical observations, not individual judgments about students' mental health.

## My contribution

I worked with the dataset and applied regression, clustering, classification, and anomaly-detection methods.

## Visual documentation

Figures are available in the portfolio case study linked above.

- **ROC comparison:** AUC values of 0.58, 0.55 and 0.55 indicate limited discrimination.

- **Elbow method:** The largest decrease in WCSS occurs between one and two clusters.

- **K-means and PCA:** The projection displays two clusters; it does not establish clinical categories.

- **Confusion matrices:** The three models predict the positive class frequently, with many false positives.

<!-- PROJECT-GALLERY-START -->

## Project Gallery

### Confusion matrices

![Confusion matrices](assets/ettizan-confusion-matrices.png)

The three models predict the positive class frequently, with many false positives.

### Elbow method

![Elbow method](assets/ettizan-elbow-method.png)

The largest decrease in WCSS occurs between one and two clusters.

### K-means and PCA

![K-means and PCA](assets/ettizan-kmeans-pca.png)

The projection displays two clusters; it does not establish clinical categories.

### ROC comparison

![ROC comparison](assets/ettizan-roc-curve.png)

AUC values of 0.58, 0.55 and 0.55 indicate limited discrimination.

<!-- PROJECT-GALLERY-END -->


<!-- PORTFOLIO-LINK -->
[Read the full case study](https://ajwanturki.github.io/projects/student-depression.html)
