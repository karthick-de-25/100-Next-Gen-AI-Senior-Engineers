# Diabetes Prediction ANN

This project implements a diabetes prediction pipeline in `diabetes_ANN.ipynb`.

## Deliverables

- Data preparation:
  - loaded the dataset
  - checked shape, columns, dtypes, and missing values
  - replaced invalid zeros in medical columns with medians
  - split into X/y and train/test sets
  - scaled features with `StandardScaler`

- ANN model:
  - built a Keras `Sequential` model
  - used ReLU for hidden layers and Sigmoid for output
  - compiled with `Adam` and `binary_crossentropy`

- Training:
  - trained with validation split
  - used `EarlyStopping` and `ReduceLROnPlateau`
  - selected batch size and epochs with tuned hyperparameters

- Evaluation:
  - generated predictions on the test set
  - calculated accuracy and confusion matrix
  - current test accuracy around 76.62 %

