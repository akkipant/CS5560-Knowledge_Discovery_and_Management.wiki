# Introduction
In this ICP we learned how to perform LDA.

# Task
* Run the source code multiple times (7 to 10 times minimum) and in each of these runs do the following:
  * Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters). Note once you picked the 3 hyperparameters you need to use them for all the other runs but only need to change the values. 
  * Find the coherence score and record it.
  * show your pyLDAvis visualization.

# Methodology
The Three hyperparameters that I chose were:
* Number of Topics.
* Number of Passes.
* Number of Words.

I did 8 passes and recorded the Coherence Score and they were:

`7 15 4  0.382986935980591`

`8 20 5  0.4243730908502426`

`8 25 5  0.4207971821299826`

`6 20 5  0.40275002149223954`

`11 20 5 0.4339810654272824`

`15 20 5 0.3944421037938397`

`13 20 5 0.41962844451063436`

`12 20 5 0.3470352014264672`

The best score was 0.4339810654272824 which is better than the base score of 0.423.

The pyLDAvis library is incredibly effective at conveying the trends between words and the topic distribution among documents in the corpus. We'd like to further adjust the parameters for this code and see what other topics we can generate. The hyperparameters we have used have the value of no_below = 2, num_topics = 11, passes = 20, and num_words =5 is found best for all the hyperparameters we have been used.

Selecting these hyperparameters was the best because it gave us the best control on the number of topics and how the model will be trained. What words will it take for those topics. It gave a better control on the words and hence a better coherence score.

## The LDAvis Visualization

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-6/Documentation/viz1.png?raw=true)![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-6/Documentation/viz2.png?raw=true)![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-6/Documentation/viz3.png?raw=true)![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-6/Documentation/viz4.png?raw=true)

# Youtube Link : [Link](https://youtu.be/MQyjbo6njFA)