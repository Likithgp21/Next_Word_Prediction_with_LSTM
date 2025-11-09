**Next Word Prediction with LSTM**

This project is a Python script that demonstrates how to build and train a Long Short-Term Memory (LSTM) neural network for next word prediction. It uses TensorFlow and Keras to create, train, and run the model.

**Overview**

The core task of this script is to take a "seed" (a starting sequence of words) and predict the next most likely word. It does this by training an LSTM model on a small corpus of text (proverbs). The model learns the statistical relationships between words to understand which word typically follows another in a given context.

**How It Works**

**The script follows these key steps:**

**Load Data:** A small corpus of text (proverbs) is defined directly in the script.

**Tokenize: **The text is tokenized, meaning every unique word is assigned a unique integer ID.

**Create Sequences:** The script processes the corpus into "n-gram" sequences. For example, the line "a stitch in time" becomes:

[a, stitch]

[a, stitch, in]

[a, stitch, in, time]

**Pad Sequences:** All sequences are padded with zeros at the beginning to ensure they are the same length, which is required by the LSTM.

**Split X and y:** The sequences are split into features (X) and labels (y). X is all words except the last, and y is the very last word.

**Build Model:** A Sequential Keras model is built with three main layers:

**Embedding**: Turns the integer IDs into dense vectors of a fixed size.

**Bidirectional(LSTM):** The main recurrent layer that learns the sequential patterns.

**Dense**: The output layer with a softmax activation that produces a probability for every word in the vocabulary.

**Train Model**: The model is compiled and trained on the X and y data.

**Generate Text:** A function (generate_text) uses the trained model to take a seed text, predict the next word, append it, and repeat the process for a desired number of words.
