# Text Sentiment Analysis using RNN

A small binary sentiment-analysis demonstration built with Python and TensorFlow/Keras. The project uses a simple recurrent neural network (RNN) with an embedding layer to classify short product-review phrases as positive or negative.

## Repository Files

- `20_CompleteRNN.py` - complete example with tokenization, padding, model training, and test predictions.
- `Text_Sentiment_Analysis.py` - alternate version of the same RNN sentiment example.
- `requirement.txt` - pinned Python packages for the local TensorFlow environment.

## How It Works

1. Uses a small, built-in collection of 12 training sentences.
2. Assigns positive reviews a label of `1` and negative reviews a label of `0`.
3. Converts text into integer sequences with `Tokenizer`.
4. Pads sequences to a fixed length of four tokens.
5. Trains an embedding and `SimpleRNN` model for 100 epochs.
6. Predicts sentiment for unseen sample sentences using a sigmoid output:
   - Probability at or above `0.5`: positive
   - Probability below `0.5`: negative

## Requirements

- Python 3.14
- NumPy
- TensorFlow

## Setup

From the repository root in Windows PowerShell:

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirement.txt
```

If PowerShell blocks the activation script, use Command Prompt or activate with:

```powershell
.\.venv\Scripts\activate.bat
```

## Run the Example

```powershell
python 20_CompleteRNN.py
```

You can also run:

```powershell
python Text_Sentiment_Analysis.py
```

Both scripts print the tokenized and padded training data, model summary, training progress, and sentiment predictions for their test sentences.

## Example

```text
Sentence: service was amazing
Sentiment: Positive
```

Predictions may vary slightly between runs because model training is not explicitly seeded.

## Limitations

- The training dataset is intentionally very small and embedded directly in the scripts.
- This is an educational RNN example, not a production sentiment-analysis system.
- Accuracy depends on phrases that resemble the tiny training vocabulary.
- The project does not train an LSTM model or load external datasets despite the repository name.

## License

No license has been specified for this repository. All rights are reserved by the repository owner unless a license is added.