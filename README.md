# Movie Sentiment Analysis using LSTM

This project trains a Long Short-Term Memory (LSTM) neural network to classify IMDB movie reviews as positive or negative.

## Dataset
- IMDB movie review dataset provided by `tensorflow.keras.datasets`
- Vocabulary limit: 10,000 words
- Review sequence length: 200 tokens
- Training and testing split: provided by the Keras IMDB dataset

## Model architecture
1. Embedding layer (10,000 input dimensions, 64 output dimensions)
2. LSTM layer (64 units)
3. Dropout (0.5)
4. Dense output layer with sigmoid activation

## Training
- Optimizer: Adam
- Loss: binary cross-entropy
- Metric: accuracy
- Epochs: 5
- Batch size: 64
- Validation split: 20%

## Run in Google Colab
1. Open the notebook `movie_sentiment_lstm.ipynb` in Google Colab.
2. Run the cells from top to bottom.
3. The notebook evaluates the model and plots accuracy and loss.
4. The final cells save and download `movie_sentiment_lstm.keras` and `word_index.pkl`.

## Files
- `movie_sentiment_lstm.ipynb`: training notebook.
- `movie_sentiment_lstm.keras`: trained Keras model (add after downloading from Colab).
- `word_index.pkl`: IMDB word-index dictionary (add after downloading from Colab).

## Requirements
Install dependencies with:

```bash
pip install -r requirements.txt
```

TensorFlow version compatibility can depend on the Python version and operating system. Google Colab is the recommended environment for running this notebook.

## Notes
The notebook uses the built-in IMDB dataset loader. The model and word-index files are generated when the notebook is run; they are not required to train the model from scratch.
