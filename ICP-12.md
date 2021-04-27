# Introduction
In this ICP we learned how to use LSTM model to perform Time Series Predictions.

# Objective
1. Find time-series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and make predictions (for example predicting the stocks for that company).
2. This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters).

# Dataset Used
Here I am using the data for the stock price of Amazon and how it has varied over the years. I downloaded the data from Yahoo Finances website. It provided me with a CSV file that I imported into Colab.

# Approach/ Methodology

## Import the dataset:
Here I am importing the dataset as a data frame for further processing. Also, check the first 5 data points.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-12/Documentation/importData.png?raw=true)

## Data PreProcessing

Here first I divided the data into training and testing datasets.

Then I have performed scaling of the data using MinMax Scaler which scaled all the data for normalization.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-12/Documentation/dataProcess.png?raw=true)

## Defining the LSTM model

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-12/Documentation/modelDefine.png?raw=true)

Here I have defined the LSTM model with dropouts and then defined the hyperparameters. Then I did the training of the model on the data and labels which checking the loss.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-12/Documentation/modelTrain.png?raw=true)

## Performing prediction and visualize it.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-12/Documentation/vis.png?raw=true)

Once I get the trained model I use it to perform prediction on the unseen data and look at how the model is performing. The accuracy of the model was very good for the initial period but did not perform a good prediction after the Covid-19 pandemic.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-12/Documentation/output1.png?raw=true)

# Difficulty faced
None

# Conclusion
We learned how to LSTM model is used and how to use it is used for different predictions.

## [Youtube Link](https://youtu.be/KuUBUE0VLME)