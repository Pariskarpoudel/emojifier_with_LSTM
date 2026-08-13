# Emojifier with LSTM
A text classifier that takes a sentence as input and predicts the most fitting emoji to go with it, using pre-trained word embeddings and an LSTM.

## What it does
- Loads pre-trained GloVe word vectors to represent words as embeddings
- Builds a baseline model (Emojifier-V1) that averages word embeddings and feeds them into a softmax classifier
- Builds a more advanced model (Emojifier-V2) using an embedding layer feeding into a 2-layer LSTM, which accounts for word order
- Handles variable-length sentences via padding so they can be processed in mini-batches
- Predicts the correct emoji for a given sentence (e.g. "I love you" → ❤️)

## Note
Assignment from the [Sequence Models](https://www.coursera.org/learn/nlp-sequence-models) course, part of the Deep Learning Specialization by DeepLearning.AI.
