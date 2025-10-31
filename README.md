# Health Costs Linear Regression Project

This project demonstrates a linear regression model built with TensorFlow/Keras to predict individual medical expenses based on various health-related features. The goal is to accurately estimate healthcare costs, which can be valuable for insurance companies, healthcare providers, and individuals.

## Project Structure

The project is implemented as a Python notebook, following these key steps:

1.  **Data Loading and Exploration:**
    - The dataset containing health costs and related features is loaded.
    - Initial exploration of the data is performed to understand its structure and contents.

2.  **Data Preprocessing:**
    - Categorical features (`sex`, `smoker`, `region`) are converted into numerical format using One-Hot Encoding.
    - The data is split into training and testing sets to evaluate the model's performance on unseen data.
    - Features are normalized using StandardScaler to ensure that they have a similar scale, which can improve the training process of the model.

3.  **Model Development:**
    - A sequential neural network model is built using TensorFlow/Keras.
    - The model consists of dense layers with ReLU activation and an output layer with a single neuron for regression.
    - The model is compiled using the RMSprop optimizer and Mean Squared Error (MSE) as the loss function, with Mean Absolute Error (MAE) and MSE as evaluation metrics.

4.  **Model Training:**
    - The trained model is trained on the scaled training data.
    - Early Stopping is implemented to prevent overfitting by monitoring the validation loss.

5.  **Model Evaluation:**
    - The trained model is evaluated on the scaled test dataset to assess its generalization capability.
    - The Mean Absolute Error (MAE) is calculated to determine the average difference between the predicted and actual expenses.

6.  **Visualization:**
    - A scatter plot is generated to visualize the relationship between the true expenses and the model's predictions on the test set.

## Dataset

The dataset used in this project is the "Medical Cost Personal Datasets" available on Kaggle. It includes features such as age, sex, BMI, number of children, smoking status, region, and individual medical expenses.

## Requirements

To run this notebook, you will need the following libraries installed:

-   pandas
-   numpy
-   matplotlib
-   tensorflow
-   sklearn
-   tensorflow-docs (for plotting and EpochDots callback)

You can install the required libraries using pip:

```bash
pip install pandas numpy matplotlib tensorflow scikit-learn tensorflow-docs