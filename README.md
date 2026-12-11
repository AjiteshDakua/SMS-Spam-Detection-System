# SMS Spam Detection System

A machine learning project that classifies SMS messages as **spam** or **normal (ham)**. The workflow is implemented in a Jupyter notebook using TF-IDF text features and a Multinomial Naive Bayes classifier.

## Project Overview

The project reads the SMS Spam Collection dataset, cleans message text, converts messages into numeric TF-IDF vectors, trains a classifier, and evaluates predictions on a held-out test set. It also demonstrates predictions for custom messages.

## Features

- Loads and previews the SMS dataset
- Keeps the message and label columns and maps labels to numeric values
- Normalizes message text by lowercasing and removing punctuation
- Converts messages into TF-IDF feature vectors
- Trains and evaluates a Multinomial Naive Bayes model
- Predicts whether a custom SMS is spam or normal

## Technologies Used

- Python
- Jupyter Notebook
- pandas and NumPy
- scikit-learn
- NLTK (listed as a project dependency)

## Project Structure

```text
SMS Spam Detection System/
├── spam_detection.ipynb              # Data preparation, training, evaluation, and examples
├── spam.csv                           # SMS dataset
├── requirements.txt                   # Python dependencies
├── SMS Spam Detection Report.pdf      # Project report
└── README.md
```

## Installation

Use Python 3 and run the following commands from the project directory:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook spam_detection.ipynb
```

Run the notebook cells from top to bottom. The CSV is loaded using the relative path `spam.csv`, so keep the notebook and dataset in the same directory.

## Text Preprocessing

The notebook performs the following preparation steps:

1. Reads `spam.csv` with Latin-1 encoding.
2. Selects `v1` and `v2`, then renames them to `label` and `message`.
3. Maps `ham` to `0` and `spam` to `1`.
4. Converts messages to lowercase.
5. Removes punctuation using Python's `string.punctuation` characters.

## TF-IDF Vectorization

`TfidfVectorizer` converts the cleaned message text into sparse numerical feature vectors. These vectors are used as model input; the label column is the target. The notebook creates the TF-IDF matrix before splitting the data.

## Machine Learning Model

The classifier is `MultinomialNB` from scikit-learn. The data is split into training and test sets with `test_size=0.2` and `random_state=42`. The model is fitted on the training data and evaluated against the held-out test labels.

## Model Accuracy

The accuracy output saved in the notebook is:

```text
Accuracy: 0.95695067264574
```

That is approximately **95.70%** on the notebook's test split. Results can vary if the dataset or preprocessing changes.

## Sample Prediction

The notebook's saved examples produced:

| Message                                 | Prediction         |
| --------------------------------------- | ------------------ |
| `Congratulations! You won free tickets` | Spam (`1`)         |
| `Hey, are you coming to college today?` | Normal / ham (`0`) |

## Sample Prediction Code

Run this after the notebook has created and trained `tfidf` and `model`:

```python
message = ["Congratulations! You won free tickets"]
message_vector = tfidf.transform(message)
prediction = int(model.predict(message_vector)[0])

if prediction == 1:
    print("Message is Spam")
else:
    print("Message is Normal")
```

Expected output for this sample:

```text
Message is Spam
```

## Dataset Preview

The source CSV contains a label column (`v1`) and message text (`v2`), plus unused empty columns. The notebook retains only the label and message.

| v1 (label) | v2 (message)                                                                                                    |
| ---------- | --------------------------------------------------------------------------------------------------------------- |
| ham        | Go until jurong point, crazy.. Available only in bugis n great world la e buffet... Cine there got amore wat... |
| ham        | Ok lar... Joking wif u oni...                                                                                   |
| spam       | Free entry in 2 a wkly comp to win FA Cup final tkts 21st May 2005. Text FA to 87121...                         |

## Accuracy Output

```text
Accuracy: 0.95695067264574
```

## Spam Prediction Output

Output for the promotional sample from the notebook:

```text
[1]
```

Here, `1` represents spam and `0` represents normal (ham).

## Output Screenshots

The notebook contains saved text outputs for accuracy and sample predictions, but no screenshot image files are currently included in this repository. Add screenshots of the notebook outputs here when available, for example under an `output_screenshots/` directory.

## Requirements

The dependencies in `requirements.txt` are:

- pandas
- numpy
- scikit-learn
- nltk
- jupyter

## Learning Outcomes

- Preparing and cleaning text data with pandas
- Representing text with TF-IDF
- Splitting data into training and test sets
- Training a Naive Bayes text classifier
- Evaluating a classification model with accuracy
- Applying a trained model to custom messages

## Future Improvements

- Put TF-IDF and classification into a scikit-learn pipeline, fitting the vectorizer on training data only
- Evaluate precision, recall, F1-score, and a confusion matrix, especially for the spam class
- Use a stratified train/test split and cross-validation
- Save and load the trained pipeline for reuse
- Add a small user interface or API for interactive predictions
- Add automated tests and screenshots of notebook outputs

## Resume Description

Built an SMS spam detection system in Python using text preprocessing, TF-IDF feature extraction, and a Multinomial Naive Bayes classifier. Evaluated the model on a held-out test set and achieved approximately 95.70% accuracy; demonstrated predictions for custom SMS messages.

## Author

**Ajitesh Dakua**
