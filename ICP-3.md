# Introduction
In this ICP we learned how to perform some Information Extraction Tasks.

# Objective
Tasks:
* Triplet Extraction
* WordNet Task
  * Hyponym
  * Hypernym
  * Meronym 
  * Holonym
  * Entailment 

# Approach/ Methodology

## Task 1: Triplet Extraction

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task1Code.png?raw=true)

### Explanation
* Tokenizing the sentence.
* Pass the sentence in the processSentence function.
* Pass the tokens extracted to processSubjectObjectPairs which will extract the subject, object and relation.

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task1Output.png?raw=true)

## Task 2: WordNets - Hyponyms

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_1Code.png?raw=true)

### Explanation
* Import the NLTK library.
* Iterate over the synsets of the words.
* Run the hyponyms() function

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_1Output.png?raw=true)

## Task 2: WordNets - Hypernyms

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_2Code.png?raw=true)

### Explanation
* Import the NLTK library.
* Iterate over the synsets of the words.
* Run the hypernyms() function

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_2Output.png?raw=true)

## Task 2: WordNets - Meronyms

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_3Code.png?raw=true)

### Explanation
* Import the NLTK library.
* Iterate over the synsets of the words.
* Run the part_meronyms() function

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_3Output.png?raw=true)

## Task 2: WordNets - Holonyms

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_4Code.png?raw=true)

### Explanation
* Import the NLTK library.
* Iterate over the synsets of the words.
* Run the part_holonyms() function

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_4Output.png?raw=true)

## Task 2: WordNets - Entailments

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_5Code.png?raw=true)

### Explanation
* Import the NLTK library.
* Iterate over the synsets of the words.
* Run the entailments() function

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-3/Documentation/task2_5Output.png?raw=true)

# Difficulty faced
Finding the solution for Triplet Extraction without using CoreNLP was a little tough

# Conclusion
We learned the perform Information Extraction tasks.

## [Youtube Link](https://www.youtube.com/watch?v=2XNbShkgPo0)