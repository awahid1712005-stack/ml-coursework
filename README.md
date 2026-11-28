# Machine Learning and Computer Vision Coursework

Notebooks from my undergraduate courses at NUST SEECS (National University of Sciences and
Technology, School of Electrical Engineering and Computer Science):
CS471 Machine Learning and CS477 Computer Vision. Several models are implemented from
scratch in NumPy and compared against scikit-learn.

The notebooks are saved with their outputs, so the results can be read on GitHub without running anything.

## CS471 Machine Learning

| Folder | Topic | Highlights |
|---|---|---|
| [`lab04-pandas-matplotlib`](cs471-machine-learning/lab04-pandas-matplotlib) | Data handling and plotting | Pandas Series and DataFrames, reading and summarising CSV datasets, 2D and 3D Matplotlib plots |
| [`assignment01-regression-air-quality`](cs471-machine-learning/assignment01-regression-air-quality) | Regression on the UCI (University of California, Irvine) Air Quality dataset | Linear regression with gradient descent from scratch, scikit-learn linear and polynomial regression, decision tree regressor, feature scaling and validation |
| [`lab09-knn-svm-decision-trees`](cs471-machine-learning/lab09-knn-svm-decision-trees) | Classification on the Iris dataset | k-nearest neighbours (k-NN) from scratch and in scikit-learn, support vector machine (SVM), decision trees, principal component analysis (PCA) |
| [`lab10-neural-network-from-scratch`](cs471-machine-learning/lab10-neural-network-from-scratch) | Neural network in NumPy | Activations, weight initialisation, forward and backward propagation, learning-rate sweep. Best test accuracy 69.35% on the Haberman survival dataset |
| [`assignment02-classification-comparison`](cs471-machine-learning/assignment02-classification-comparison) | Predicting at-risk students (UCI Student Performance) | Logistic regression and linear SVM from scratch, compared with decision tree, random forest and AdaBoost using repeated stratified cross-validation. AdaBoost reaches 0.747 test accuracy against a 0.671 majority-class baseline |
| [`project02-football-shot-prediction-tflite`](cs471-machine-learning/project02-football-shot-prediction-tflite) | Goal prediction from shot features, deployed as TinyML | Synthetic 14-feature dataset, small regularised Keras network (1,025 parameters), early stopping, then conversion to TensorFlow Lite in float32 and full int8 quantisation for microcontroller-class devices |

## CS477 Computer Vision

| Folder | Topic |
|---|---|
| [`lab04-sift`](cs477-computer-vision/lab04-sift) | Feature extraction and matching with SIFT (scale-invariant feature transform) in OpenCV |

My CS477 Harris corner detection assignment has its own repository: `harris-corner-detection`.

## Datasets

The datasets are public and not stored here:

- UCI Air Quality: fetched in the notebook with `ucimlrepo` (id 360)
- UCI Student Performance: download `student.zip` from the UCI repository and place `student-mat.csv` next to the notebook
- Haberman's Survival: UCI repository, split into `haberman_train.csv` and `haberman_test.csv`
- Iris: built into scikit-learn
- Football shots: generated inside the notebook (seed 42)

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Most notebooks were written in Google Colab and also run locally. Paths starting with `/content/` refer to Colab.

## License

MIT. See [LICENSE](LICENSE).
