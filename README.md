
# House Price Prediction with pytorch ANN

This project implements a complete ML pipeline for predicting house prices using ANN highliting how to integrate scikit-learn preprocessing with pytorch models and how to build a clean and reproductible ML pipeline .


## Project Structure

### DataProcessing (Custom Scikit-learn transformers)
- DropCols : removes irrelevant or high missing columns
- Imputer : imputes missing values (mean/mode)
- Encoding : Ordinal+OneHot for categorical features
- FeatureEngineering : create domain-specific features
- Log_and_Std : Applies a log-transform and Standard Scaler

### Model
- 2 hidden layers with BatchNorm,LeakyReLU and Dropout
- Loss : MSE Loss
- Optimizer : Adam
- Early Stopping : Implemented to avoid overfitting

### Training 
- Monitors training and validation Loss
- Saves the best model state during training 

### Evaluation 
- Plotting the Training Loss vs Validation Loss 
- Prediction generated for the test-dataset