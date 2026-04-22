PROBLEM STATEMENT

The goal of this project is to build a recommendation system that suggests the next chapter a user is likely to read based on their past interactions.

Since the dataset does not contain timestamps, the exact reading order cannot be reliably determined. Therefore, the problem is framed as a **ranking task**, where the system selects the most relevant chapter from a set of candidates.


APPROACH

The system is built using a **Candidate Generation + Ranking** framework:

* First, a set of candidate chapters is generated for each user
* Then, a machine learning model scores each candidate
* Finally, the top-K highest scoring chapters are recommended

A single unified model is used to handle:

* Continuation (next chapter in a book)
* Exploration (new books)
* Cold-start scenarios

CANDIDATE GENERATION

For each user, candidates are generated from multiple sources:

Continuation

* The next chapter is selected from books the user has already read
* Uses `chapter_sequence_no` to maintain order

Exploration

* First chapters of books the user has not interacted with
* Enables discovery of new books

Popularity

* Frequently read chapters across all users
* Helps in cold-start situations



FEATURE ENGINEERING

For each (user, candidate) pair, the following features are computed:

1.Tag Overlap
  Measures similarity between user preferences and candidate chapter tags

2.Author Match
  Indicates whether the candidate author has been read before

3.Popularity
  Number of interactions associated with the chapter

4.Sequential Signal
  Indicates whether the candidate is the next chapter in the same book


MODEL

* Model used: **Random Forest Classifier**
* The model predicts the probability that a candidate chapter is the next item the user will read

TRAINING STRATEGY

* **Leave-One-Out approach**

  * Past interactions → input
  * Last interaction → target


RECOMMENDATION PIPELINE

1. Generate candidate chapters
2. Compute feature vectors for each candidate
3. Predict scores using the trained model
4. Rank candidates based on scores
5. Return top-K recommendations

ASSUMPTIONS

* Interactions are treated as unordered due to the absence of timestamps
* User preferences can be inferred from tags and authors


FUTURE IMPROVEMENTS

* Improve candidate generation to reduce noise
* Use learning-to-rank models (e.g., LightGBM)
* Incorporate sequence-aware models if timestamps are available
* Add richer features such as embeddings or user clustering

CONCLUSION

This project implements a unified recommendation system using a ranking-based approach.
It effectively balances continuation, exploration, and cold-start handling within a single framework.


