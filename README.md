# Bike-Sharing-AI-Model-Regression
This project uses the UCI Bike Sharing dataset and predicts the sum number of hourly bike rentals in Washington, D.C. during 2011-2012. The dataset contains 17,379 records and 12 input features describing calendar and weather conditions. The record index, date and two of the rental-count components were removed to avoid redundant information . I used Linear Regression, Ridge Regression and Random Forest to compare using PyCaret 4.0 with five-fold cross-validation and a separate 20% holdout set. Random Forest did the best, achieving an R^2 of 0.9488, MAE of 24.35 and RMSE of 40.28 on the testing dataset. This shows that machine learning can predict bike rental demand based on weather and time.

https://youtu.be/X0IgtdmV958 
