# Movie Review Sentiment Analysis with LSTM

<p align="center">
  <strong>Classifying movie reviews as positive or negative with a recurrent neural network.</strong>
</p>

<p align="center">
  ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
  ![TensorFlow](https://img.shields.io/badge/Deep%20Learning-TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
  ![Model](https://img.shields.io/badge/Model-LSTM-7C3AED)
</p>

## Overview
This project explores binary sentiment classification on the IMDB movie-review dataset using an embedding layer and an LSTM network. The repository includes a training notebook, a saved Keras model and a word-index file.

## Model workflow
1. Load and prepare the IMDB review data.
2. Convert reviews into padded integer sequences.
3. Learn word representations with an embedding layer.
4. Process sequences with an LSTM.
5. Predict positive or negative sentiment.

## Run
The recommended environment is Google Colab or a Python environment compatible with the TensorFlow version in `requirements.txt`.
```bash
git clone https://github.com/sariya2007/movie-sentiment-lstm.git
cd movie-sentiment-lstm
python -m pip install -r requirements.txt
```
Open the notebook in Jupyter or Google Colab and run the cells in order.

## Repository contents
- `Untitled18.ipynb` — training and evaluation notebook
- `movie_sentiment_lstm (1).keras` — saved model
- `word_index (1).pkl` — word-index mapping
- `requirements.txt` — dependencies

## Notes
Evaluation results should be taken from the notebook output; no accuracy score is claimed here. Only load pickle files from sources you trust.

## Repository
[View the project](https://github.com/sariya2007/movie-sentiment-lstm)
