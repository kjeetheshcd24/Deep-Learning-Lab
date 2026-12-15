# DLG LAB7 - Text Classification with Embeddings and a Bidirectional LSTM

- **Example A - IMDB Sentiment:** Embedding -> Bidirectional LSTM(64) -> Dropout -> Dense(1, sigmoid); binary positive/negative classification.
- **Example B - Reuters Topics:** same backbone with a Dense(46, softmax) head and sparse categorical crossentropy for 46 topic classes.
- **Assignment - SMS Spam:** spam/ham classification on the UCI SMS Spam Collection using TextVectorization, class weights and early stopping, evaluated with a classification report and confusion matrix.
