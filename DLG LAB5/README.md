# DLG LAB5 - Handwritten Digit Recognition with an RNN (LSTM)

Each 28 x 28 MNIST image is read as a sequence of 28 rows (28 time steps, 28 features per step). An LSTM with 128 units reads the rows and a Dense softmax layer predicts the digit (0-9).

- Optimiser: Adam, loss: categorical crossentropy, 10 epochs, batch size 64
- Result: about 98.8% test accuracy
