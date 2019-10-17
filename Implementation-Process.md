1. **Data Preparation**: Define corpus, clean, normalize and tokenize words.
2. **Hyperparameters**: Learning rate, epochs, window size, embedding size.
3. **Generate Training Data**: Build vocabulary, one-hot encoding for words, build dictionaries that map id to word and vice versa.
4. **Model Training**: Pass encoded-words through forward pass, calculate error rate, adjust weights using backpropagation and compute loss.
5. **Inference**: Get word vector and find similar words.
6. **Further improvements**: Speeding up training time with skip-gram Negative Sampling (SGNS) and Hierarchical Softmax.