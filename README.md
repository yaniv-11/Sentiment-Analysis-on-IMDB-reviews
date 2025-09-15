🎬 Sentiment Analysis on IMDB Reviews

This project performs sentiment analysis on the IMDB Movie Reviews Dataset
.
The goal is to classify reviews as positive or negative using text preprocessing, feature vectorization, and machine learning models.

📌 Project Highlights

Preprocessing: Cleaned raw reviews by removing HTML tags, stopwords, and converting text to lowercase.

Vectorization:

Bag-of-Words (CountVectorizer) – frequency-based representation.

Word2Vec embeddings – semantic word representations.

Models:

Multinomial Naive Bayes (with Bag-of-Words).

Classifier with Word2Vec embeddings (averaged vectors).

Evaluation: Accuracy score and confusion matrix.

🛠️ Tech Stack

Python

NumPy, Pandas – data handling

NLTK – text preprocessing

scikit-learn – ML models & evaluation

Gensim – Word2Vec embeddings


📈 Results

Bag-of-Words + Naive Bayes: Baseline performance with frequency-based features.

Word2Vec embeddings: Improved semantic understanding, better contextual accuracy.
