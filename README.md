# Water Quality Prediction Using Machine Learning

**Graduate Deep Learning Coursework | Pace University | CS 672**

## Project Overview

This project explores the application of machine learning and deep learning to water-quality monitoring using environmental measurements.

The accompanying Jupyter notebook implements a Multi-Layer Perceptron (MLP) neural network to predict dissolved oxygen concentrations from water-quality measurements. The project report additionally discusses water-quality classification using Random Forest, XGBoost, and ensemble learning methods.

The work was completed as a three-member graduate coursework project at Pace University.

**Team Members:** Kanishk Devda, Megha Patel, Yash Pol

## Project Objectives

- Explore relationships among environmental water-quality indicators.
- Prepare numerical water-quality data for machine learning.
- Develop a neural network for dissolved oxygen prediction.
- Evaluate model performance using regression metrics.
- Visualize relationships among environmental measurements.
- Investigate machine learning approaches to water-quality classification.

## Dataset

The project uses water-quality monitoring measurements, including variables such as:

- pH
- Temperature
- Dissolved Oxygen
- Salinity
- Turbidity
- Specific Conductance
- Chlorophyll
- Water Speed and Direction

**Prediction target in the notebook:** Dissolved Oxygen

The notebook expects a CSV file named `water_quality.csv`.

The original project report references the UCI Water Quality Prediction dataset. The precise relationship between that dataset and the notebook's input file has not yet been independently verified.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and implementation |
| Pandas | Data loading and preprocessing |
| NumPy | Numerical computations |
| Scikit-learn | Data splitting, scaling, and evaluation |
| TensorFlow / Keras | Neural network implementation |
| Matplotlib | Data visualization |
| Seaborn | Correlation and confusion-matrix visualization |
| Jupyter Notebook / Google Colab | Development environment |

## Methodology

### 1. Data Exploration and Preprocessing

The notebook includes:

- Loading water-quality measurements from a CSV file.
- Inspecting dataset structure and missing values.
- Removing records containing missing values.
- Separating input features from the prediction target.
- Splitting the dataset into training and testing subsets using an 80:20 ratio.
- Standardizing numerical features using `StandardScaler`.

### 2. Neural Network Architecture

A feedforward Multi-Layer Perceptron was implemented using TensorFlow/Keras.

| Layer | Configuration |
|---|---|
| Input | Number of input features |
| Hidden Layer 1 | 64 neurons, ReLU |
| Hidden Layer 2 | 32 neurons, ReLU |
| Output | 1 neuron, linear activation |
| Optimizer | Adam |
| Loss Function | Mean Squared Error |
| Epochs | 50 |
| Batch Size | 32 |

The neural network learns relationships between environmental measurements and dissolved oxygen concentrations.

### 3. Model Evaluation

The notebook evaluates the neural network using:

- Mean Squared Error (MSE)
- R-squared (R²)
- Training and validation loss curves
- Actual versus predicted values
- Confusion matrix after converting dissolved oxygen predictions into three categories using thresholds of 6 and 8

The categorical evaluation is derived from continuous dissolved oxygen predictions rather than a separately trained classification model.

### 4. Exploratory Data Analysis

The notebook includes visualizations of:

- Temperature distribution
- Correlations among water-quality parameters
- Training and validation loss
- Actual versus predicted dissolved oxygen values
- Threshold-based classification confusion matrix

## Additional Model Comparisons in the Project Report

The accompanying project report discusses four approaches:

1. Multi-Layer Perceptron
2. Random Forest
3. XGBoost
4. Weighted Ensemble

The report presents comparative classification metrics, including accuracy, precision, recall, F1 score, and ROC-AUC.

**Important:** The uploaded Jupyter notebook does not reproduce the full Random Forest, XGBoost, and ensemble comparison. Therefore, the report's classification results should be treated as separately documented coursework results rather than independently reproduced notebook outputs.

## Repository Structure

```text
water-quality-prediction/
│
├── Water_quality_prediction_final_project.ipynb
├── Water_Quality_Prediction_Report.docx
├── Water_Quality_Prediction_Slides.pptx
├── README.md
└── .gitignore
```

The dataset can be added separately after confirming its source and redistribution permissions.

## How to Run

1. Open `Water_quality_prediction_final_project.ipynb` in Google Colab or Jupyter Notebook.
2. Install the required Python libraries.
3. Obtain the original dataset and prepare it as `water_quality.csv`.
4. Update the notebook's dataset path if necessary.
5. Execute the cells sequentially.
6. Review the generated evaluation metrics and visualizations.

**Reproducibility note:** The notebook was developed in a course environment and has not been fully validated in a fresh environment. The test subset is also used for validation during training, so a separate validation set is recommended before interpreting the reported test performance as an unbiased final evaluation.

## Limitations

- The notebook primarily demonstrates dissolved oxygen regression rather than comprehensive water-quality classification.
- The dataset must be supplied separately.
- The neural network has not been systematically compared against independently reproduced baselines in the uploaded notebook.
- A separate validation dataset is needed for stronger evaluation.
- The current implementation is an academic prototype and has not been validated for operational environmental monitoring.

## Learning Outcomes

This project provided practical experience with:

- Preparing environmental datasets for machine learning.
- Building feedforward neural networks with TensorFlow/Keras.
- Applying feature standardization.
- Evaluating continuous predictions using regression metrics.
- Exploring correlations and visualizing model behavior.
- Understanding the importance of reproducibility and reliable model evaluation.

## Future Improvements

- Establish a reproducible dataset-loading pipeline.
- Introduce separate training, validation, and test splits.
- Implement and compare Random Forest and XGBoost baselines.
- Perform systematic hyperparameter tuning.
- Evaluate performance across different data splits.
- Investigate feature importance and generalization across environmental conditions.

## Academic Context

**Institution:** Pace University, New York

**Course:** CS 672 — Introduction to Deep Learning

**Project Type:** Graduate Team Coursework

**Contributors:** Kanishk Devda, Megha Patel, Yash Pol

## References

- [Scikit-learn Documentation](https://scikit-learn.org/)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/)
- [Pandas Documentation](https://pandas.pydata.org/)

---

**Project maintained on GitHub by Megha Patel.**

*Research interests: Machine Learning, Deep Learning, Model Evaluation, and Reliable AI Systems.*
