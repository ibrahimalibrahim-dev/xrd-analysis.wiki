
![Screenshot 2024-03-09 214056](https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/f296b286-7cfb-45fe-96ba-1d468de0d311)

![Screenshot 2024-02-19 144142](https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/2deac730-6fa1-4cdc-b3d7-36f52f797175)

![image](https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/17692184-8a69-4978-9b85-9e798f42d891)


## SVM Image Classification with Preprocessing

### Overview
This Python script showcases the use of Support Vector Machine (SVM) for image classification. It preprocesses image data, extracts features, standardizes them, and trains an SVM model to predict image class labels.

### Key Features
1. **Data Loading and Preprocessing**: Loads image data from CSV, preprocesses images based on flags.
2. **Feature Extraction**: Resizes and flattens images for use as input features.
3. **Feature Standardization**: Standardizes features for model training.
4. **Model Training**: Splits dataset, initializes and trains SVM classifier.
5. **Model Evaluation**: Evaluates model performance on test set.

### Parameters
- **Preprocessing Flags**: Enable interpolation, contrast correction, and downsampling.
- **Kernel Type**: Linear, polynomial, radial basis function (RBF), sigmoid, etc.
- **Regularization Parameter (C)**: Controls regularization strength.

### Pros and Cons
- **Pros**: Effective in high-dimensional spaces, versatile, provides regularization.
- **Cons**: Sensitivity to parameters, resource-intensive, limited interpretability.

### Conclusion
The script offers a basic SVM implementation for image classification. Users should tune parameters and consider computational resources. Experimentation with preprocessing techniques can enhance performance.

## Classification Analysis

### Summary of Results
#### Downsample Flag = True
- **Accuracy**: 96.08%
- **Observations**:
  - The model demonstrates robust performance with high precision and recall overall.
  - Some difficulty is observed in distinguishing between certain classes.

#### Corrected Flag = True, Downsample Flag = True
- **Accuracy**: 97.06%
- **Observations**:
  - Accuracy improves slightly compared to the previous configuration, indicating that contrast correction preprocessing enhances model performance.

#### Interpolation Flag = True, Downsample Flag = True
- **Accuracy**: 94.12%
- **Observations**:
  - Accuracy decreases slightly compared to the previous configurations, indicating that interpolation preprocessing may not be as effective as contrast correction.

### Insights
- The SVM model demonstrates robust performance across different preprocessing configurations.
- Contrast correction preprocessing significantly improves model accuracy and performance.
- Downsampling effectively reduces computational complexity without compromising classification performance.
- Further fine-tuning and experimentation with preprocessing techniques could potentially enhance overall model performance.



## Random Forest Classifier for Image Classification

### Overview
This Python script demonstrates the application of a Random Forest classifier for image classification tasks. It preprocesses images, extracts features, and trains a Random Forest model to predict image class labels.

### Architecture
1. **Data Loading and Preprocessing**: Loads image data from a CSV file, preprocesses images based on specified flags (`INTERPOLATION_FLAG`, `CORRECTED_FLAG`, `DOWNSAMPLE_FLAG`), including interpolation, contrast correction, and downsampling.
2. **Feature Extraction**: Resizes images using nearest-neighbor interpolation (if specified) and flattens them into 1D arrays for classification.
3. **Model Training**: Splits dataset into training and testing sets, initializes a Random Forest classifier with 100 decision trees (`n_estimators=100`), and trains it on the training data.
4. **Model Evaluation**: Evaluates model performance on the test set, reporting metrics such as accuracy, precision, recall, and F1-score.

### Parameters
- **Preprocessing Flags**: Enable interpolation, contrast correction, and downsampling.
- **Number of Estimators**: Number of decision trees in the Random Forest classifier.

### Pros and Cons
- **Pros**: Scalability, ensemble learning for reduced overfitting, feature importance analysis, robustness to noise.
- **Cons**: Lack of interpretability, resource-intensive training, potential overfitting.

### Conclusion
This script provides a foundational implementation of Random Forest classifier for image classification. While it offers scalability and robustness, users should be cautious of computational demands and potential overfitting. Experimentation with preprocessing techniques is recommended for performance optimization.

## Image Classification Analysis

### Summary of Results
#### Experiment 1: DOWNSAMPLE_FLAG = True
- **Random Forest Accuracy**: 95.10%
- **Observations**:
  - Robust performance across most classes.
  - Some challenges in distinguishing between specific classes.

#### Experiment 2: CORRECTED_FLAG = True, DOWNSAMPLE_FLAG = True
- **Random Forest Accuracy**: 99.02%
- **Observations**:
  - Significant improvement in accuracy with contrast correction preprocessing.
  - High precision and recall across all classes.

#### Experiment 3: INTERPOLATION_FLAG = True, DOWNSAMPLE_FLAG = True
- **Random Forest Accuracy**: 95.10%
- **Observations**:
  - Similar performance to Experiment 1, indicating limited impact of interpolation preprocessing.

### Conclusion
- Contrast correction greatly enhances classification accuracy, highlighting the importance of proper preprocessing.
- Downsampling and interpolation flags show minor influence on model performance.
- Further exploration of preprocessing techniques may optimize classification for challenging classes.





