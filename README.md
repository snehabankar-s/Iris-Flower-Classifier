# Iris Flower Classifier 🌸

## Project Overview
This project is my first Machine Learning classification project. It uses the Iris dataset to classify flowers into three species: Setosa, Versicolor, and Virginica.

The project trains and evaluates three classification approaches: a Baseline model, K-Nearest Neighbors (KNN), and Decision Tree.

## Dataset
The Iris dataset contains 150 flower samples with four features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

It contains three flower species:
- Iris Setosa
- Iris Versicolor
- Iris Virginica

## Technologies Used
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Loaded the Iris dataset using `sklearn.datasets.load_iris`.
2. Explored the dataset using shape, species counts, and summary statistics.
3. Visualized flower features using a scatter plot.
4. Split the dataset into 80% training data and 20% testing data.
5. Built a Baseline model using DummyClassifier.
6. Trained a K-Nearest Neighbors model with k=5.
7. Trained a Decision Tree classifier.
8. Compared model accuracy and generated confusion matrices.

## Model Results

| Model | Test Accuracy |
|---|---:|
| Baseline | 33.33% |
| K-Nearest Neighbors (KNN) | 100.00% |
| Decision Tree | 93.33% |

## Confusion Matrix
Confusion matrices for the KNN and Decision Tree models are included in the Jupyter Notebook to evaluate correct and incorrect predictions.

## Conclusion
The Baseline model achieved 33.33% accuracy, providing a simple benchmark. The KNN model achieved the highest test accuracy of 100%, while the Decision Tree model achieved 93.33%. I would choose the KNN model because it performed best on the test dataset. This project helped me understand data exploration, classification algorithms, and model evaluation.

## How to Run
1. Open the notebook in Google Colab.
2. Run all cells from top to bottom.
3. The required Python libraries are imported in the notebook.
4. View the model accuracy results and confusion matrices.

## Project Files
- `Iris_Flower_Classifier.ipynb` – Complete Python code, data exploration, model training, evaluation, and visualizations.
