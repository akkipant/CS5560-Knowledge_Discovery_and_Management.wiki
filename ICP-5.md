# Introduction
In this ICP we learned how to perform TFIDF and Spark Programming.

#Task 1: Create 5 separate text files containing text data (blogs, news articles, etc)and perform the following Tasks:

## Task 1.a) Find out the top10 TF-IDF words for the above input.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-5/Documentation/task1a.png?raw=true)

* Imported the text documents
* Removed stopWords.
* Using tfidfVectorizer for finding the score.
* Then using sum to find the total score and then find top 10.



## Task 2.b) Find out the top10 TF-IDF words for the lemmatized input.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-5/Documentation/task1b.png?raw=true)

* Imported the text documents
* Removed stopWords.
* Lemmatize the words.
* Using tfidfVectorizer for finding the score.
* Then using sum to find the total score and then find top 10.



## Task 2.c) Find out the top10TF-IDF words for the n-gram based input.

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-5/Documentation/task1c.png?raw=true)

* Imported the text documents
* Removed stopWords.
* Making N-Grams with ngrams function.
* Using tfidfVectorizer for finding the score for the ngrams.
* Then using sum to find the total score and then find top 10.




#Task 2: Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words

## Task 2.a) Try without NLP

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-5/Documentation/task2a.png?raw=true)

* Imported the text document as spark textfile
* Removed all special characters from the text document
* Using HashingTF for finding the termFrequency
* Then using IDF to get the TFIDF score and then showing the score.



## Task 2.b) Try with Lemmatization

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-5/Documentation/task2b.png?raw=true)

* Creating a Spark environment
* Imported the text document using SparkContext
* Used WordNet Lemmatizer for lemmatizing the words in the document.
* Stored the lemmatized data in a new file "Test.txt"
* Calculated the TF-IDF value of the given document and displayed the result



## Task 2.c) Try with NGrams

![](https://github.com/akkipant/CS5560-Knowledge_Discovery_and_Management/blob/main/ICP-5/Documentation/task2c.png?raw=true)

* Removed all special characters and stop words.
* Created n-grams using vectorizer and printed all features
* Using TfidfVectorizer() printing the score of n-grams
* Finding the top 10 using the sum and using the ranking.

# Difficulty Faced
Had nothing on word2vec with TFIDF.

# Youtube Link
[Link](https://youtu.be/wLLOcCPDl-8)