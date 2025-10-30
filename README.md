NLP Project: Detecting Duplicate Question Pairs using Machine Learning

I recently completed a Machine Learning project focused on identifying duplicate question pairs, similar to what platforms like Quora use. This project gave me a deep dive into Natural Language Processing (NLP), feature engineering, and machine learning model building.

Tech Stack

Python
NumPy
Pandas
Seaborn
Matplotlib
FuzzyWuzzy Library
Scikit-learn

Dataset

Source: Kaggle (Quora Question Pairs dataset)
Due to system constraints, I used 30,000 rows for training and testing.
Achieved an accuracy of ~80% 🎯

Data Preprocessing

Text cleaning and normalization
Tokenization and stopword removal

Feature creation based on question text and structure

Feature Engineering
I created several custom features to capture similarity between question pairs:

Basic Features:

q1_length, q2_length
q1_words, q2_words
words_common, words_total, words_share

Advanced Features:

Token Features
cwc_min – Common word count (min)
csc_min – Common stopword count (min)
ctc_min – Common token count (min)
last_word_eq – Checks if last words are equal

Length-Based Features

mean_length
absolute_difference
longest_substr_ratio

Fuzzy Features (using FuzzyWuzzy library)

fuzz_ratio
fuzz_partial_ratio
token_sort_ratio
token_set_ratio

Modeling

Tried multiple models and found Random Forest performed best for this dataset.

💡 Key Learnings

Hands-on experience with text preprocessing and NLP techniques
Understanding of feature importance in model performance
Improved knowledge of ensemble algorithms like Random Forest

This project enhanced my understanding of how machine learning and NLP can work together to solve real-world text similarity problems.

#MachineLearning #NLP #DataScience #Python #FeatureEngineering #Kaggle #RandomForest #FuzzyWuzzy #AI