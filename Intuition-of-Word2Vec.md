* The objective of word2vec is to create vector representation of words that carry semantic meanings for further NLP tasks.
* Each word vector is typically several hundred dimensions and each unique word in the corpus is assigned a vector in the space.
* The transformation from word to vectors is also known as **word embedding**.
* There are two flavors in word2vec, **Continuous Bag-of-Words** or **Continuous Skip-gram(SG)**.
* **Continuous Bag-of-Words**  attempts to guess the output (target word) from its neighboring words(context words).
* ** Continuous Skip-gram(SG)** guesses the context words from the target word.