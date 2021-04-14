# Introduction
In this ICP we learned how different parameters affect the training of the model.

# Objective
Do the following changes to the data and make observations.
1. Change the train/test ratio and compare your findings with the original train/test split (70/30). Explain why you are observing these changes (if any).
2. Change the number of layers in the model by adding a layer and dropping a layer (you need to do both) and compare the results with the original settings.
3. Change the dropout ratio in the model and compare results with the original configuration (drop out =0.5). Explain any observed changes.
4. Reduce the sampling of negative and neutral tweets and train the model again and compare its performance with the original model.
5. Change the batch size and report the difference in model performance if any.
6. Report all the changes into a tabular form for easy comparison. 

# Approach/ Methodology

## Changing the dataset split mama

### Original accuracy
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/splitOrig.png?raw=true)

### Accuracy after change
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/splitNew.png?raw=true)

The Accuracy increased when the split is changed to 80/20 as the model had more data to train on.

## Changing layers in the model

### Original Model
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/modelOrig.png?raw=true)
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/splitOrig.png?raw=true)

### Removing one layer
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/modelRem.png?raw=true)
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/modelremAcc.png?raw=true)

Removing a layer increased the accuracy.

### Adding one layer
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/modelAdd.png?raw=true)
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/modeladdAcc.png?raw=true)

Adding layer didn't increase the accuracy in comparision to removing a layer.

## Change dropout ratio

### Changing the dropout to 0.2 from 0.5

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/dropout0.2.png?raw=true)

By reducing the dropout ratio we define how much to drop during training to save the model from overfitting and lowering the dropout from 0.5 to 0.2 has affected the training positively.

## Reduce the sampling

### Changing the sampling from 8000 to 5000.
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/sampelingNew.png?raw=true)
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/sampelingAcc.png?raw=true)

Changing the sampling decreases the accuracy of the model from 92 to 87.

## Change the batch size

### Changing the batch size from 256 to 128
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-10/Documentation/batchSizeAcc.png?raw=true)

Decreasing the batch size lowers the accuracy slightly.

## Table

| Change | Accuracy |
| ------------- | ------------- |
| Original Model | 92.61 |
| Decreasing the test size by doing 80/20  | 93.21 |
| Adding layer to model | 93.19 |
| Removing Layer from Model | 93.52 |
| Changing dropout | 93.01 |
| Decreasing Sampling | 87.26 |
| Changing Batch Size | 91.82 |

# Difficulty faced
None

# Conclusion
We learned how to different hyperparameter affect the training of the model.

## [Youtube Link](https://youtu.be/-AYB01rRHGg)