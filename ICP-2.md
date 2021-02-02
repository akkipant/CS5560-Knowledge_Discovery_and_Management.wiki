# Introduction
In this ICP we learned how to perform some NLP Tasks.

# Objective
NLP Tasks:
* Part-of-speech (POS) tagger
* Named entity recognizer (NER)
* Co-reference resolution
* Lemmatization
* Parsing 

# Approach/ Methodology

## Task 1: Part-of-speech (POS) tagger

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task1Code.png?raw=true)

### Explanation
* Tokenizing the sentence.
* Using pos_tag function in nltk library

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task1Output.png?raw=true)

## Task 2: Named entity recognizer (NER)

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task2Code.png?raw=true)

### Explanation
* Using Spacy to process the sentence.
* Printing the text and the labels.

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task2Output.png?raw=true)

## Task 3: Co-reference resolution

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task3Code.png?raw=true)

### Explanation
* Using corefneural library from GitHub to find the different references
* Processing the text and printing the different references

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task3Output.png?raw=true)

## Task 4: Lemmatization

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task4Code.png?raw=true)

### Explanation
* Creating an object of WrodNetLemmatizer.
* Tokenizing the sentence to get every word separated.
* Checking if the tokenized word is punctuation if yes then remove it.
* Using the wordnet_lemmatizer to lemmatize every word and print them.

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task4Output.png?raw=true)

## Task 5: Parsing

### Code
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task5Code.png?raw=true)

### Explanation
* Parsing the text using spacy.
* Rendering the output and displaying it using displacy.

### Output
![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-2/Documentation/task5Output.png?raw=true)

# Difficulty faced
In Task 3 the library installation needs to be done in a specific sequence otherwise the code will not run.

# Conclusion
We learned the perform NLP tasks.

## [Youtube Link](https://youtu.be/wk1GseDGmsM)