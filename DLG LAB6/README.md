# DLG LAB6 - Bidirectional RNN for Music Generation

Melodies are treated as sequences of note tokens (vocabulary of 50 notes). A two-layer Bidirectional LSTM (128 units each) with a TimeDistributed softmax predicts the next note at every step, and new melodies are generated note by note with greedy decoding.

Note: the dataset is random notes, so the high accuracy comes from label leakage through the backward LSTM, not from learning music (analysed in Task 7 of the notebook).
