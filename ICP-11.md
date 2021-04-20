# Introduction
In this ICP we learned how use CNN model to perform classification.

# Objective
Use the source code for CNN and run it on a different data set and report the following.
1. accuracy of the model
2. Describe the Data set
3. Hyperparameters that you have used 
4. Any other observation that you have made

# Approach/ Methodology

## Accuracy of the Model:
The model is giving training accuracy of 93% but the Validation accuracy 88%. Even changing the Hyperparameters does not affect the validation accuracy, it only affects the training accuracy of the model.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-11/Documentation/accuracy.png?raw=true)

## Describe the Dataset

The Dataset I am using is Fashion MNIST which is like MNIST but instead of Number it has Fashion Items. The images are 28*28. The classes are:
1. T-shirt/top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle boot

The dataset is divided into 60000 training images and 10000 testing images.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-11/Documentation/dataset.png?raw=true)

## Hyperparameters changed

I did a few changes in model training:
1. Number of Filters, Filter Size, Pool Size: I changes the values for the convolution filter but it did not do any change in the validation of the model.
2. Number of Epochs: Changing the number of epochs start to overfit the model without affecting the validation accurary.

## Other Observation

Even with the 88% validation accuracy, model is doing very good classification.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-11/Documentation/observation.png?raw=true)



# Difficulty faced
None

# Conclusion
We learned how to CNN models can preform Encoding, Decoding and Classification.

## [Youtube Link](https://youtu.be/u6eAT2ahizI)