# Spam Email Detector

A desktop app that classifies a message as spam or not spam. It cleans and lemmatizes the text with NLTK, turns it into word counts with scikit-learn's `CountVectorizer`, and classifies it with a `LinearSVC` model. The interface is built with Tkinter.

[Quick start](#quick-start) · [How it works](#how-it-works) · [Project structure](#project-structure) · [MIT license](LICENSE)

## Quick start

You need Python 3.8 or later with Tkinter, which ships with the standard Python installers.

```sh
git clone https://github.com/burhanaqeel/spam-email-detector.git
cd spam-email-detector
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS and Linux
pip install -r requirements.txt
python run.py
```

The scripts check for an active virtual environment and stop if there is none.

`run.py` opens a menu with three options:

| Option | Script | What it does |
| --- | --- | --- |
| Convert data | `convert_data.py` | Normalizes the dataset into `mail_data.csv` |
| GUI | `spam_detector.py` | Opens the desktop app, training the model first if no saved model exists |
| Command line | `test_model.py` | Classifies one message: `python test_model.py "Your text here"` |

## How it works

1. **Preprocessing.** The text is lowercased and stripped of special characters, and each word is lemmatized. The 20 most frequent words and all words that appear only once are removed.
2. **Vectorizing.** `CountVectorizer` builds a bag-of-words representation.
3. **Training.** A `LinearSVC` is trained on 70% of the data. A classification report for the other 30% is printed to the console.
4. **Saving.** The vectorizer and model are pickled to `spam_nlp/cv.pkl` and `spam_nlp/svm.pkl`. The app and the command-line tool load them from there.

The dataset in `mail_data.csv` has about 5,500 labelled messages (`ham` or `spam`).

## Project structure

```text
spam_detector.py   Tkinter app, preprocessing and model training
test_model.py      Command-line classifier
convert_data.py    Dataset conversion helper
run.py             Menu that launches the scripts above
mail_data.csv      Labelled dataset
spam_nlp/          Saved vectorizer and model
```

## Built with

Python, scikit-learn, NLTK, pandas and Tkinter.
