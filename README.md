# SMS Spam Detection System

**An AI-powered text classification project using TF-IDF and Multinomial Naive Bayes**

A machine learning project that detects unwanted SMS messages by classifying them into two categories: **Spam** and **Normal (Ham)**. The system uses Natural Language Processing (NLP), TF-IDF feature extraction, and a Multinomial Naive Bayes classifier to identify spam messages.

---

## Project Overview

The SMS Spam Detection System is built using Python and Scikit-learn. It processes raw SMS messages, cleans the text, converts it into numerical features using TF-IDF, and trains a machine learning model to predict whether a message is spam or normal.

The project also demonstrates how the trained model can classify new, custom SMS messages.

## Key Features

- Loads and explores the SMS Spam Collection dataset.
- Cleans and preprocesses SMS text.
- Converts text into numerical features using TF-IDF.
- Trains a Multinomial Naive Bayes classifier.
- Evaluates model performance using test data.
- Predicts spam or normal messages from custom input.
- Demonstrates a practical application of Natural Language Processing.

## Model Performance

The model achieved approximately **95.70% accuracy** on the test dataset.

| Evaluation Metric   |                  Result |
| :------------------ | ----------------------: |
| Algorithm           | Multinomial Naive Bayes |
| Feature Extraction  |                  TF-IDF |
| Training/Test Split |               80% / 20% |
| Random State        |                      42 |
| Test Accuracy       |              **95.70%** |

\<details> \<summary>Original accuracy output\</summary>

```text
Accuracy: 0.95695067264574
```

\</details>

## Technologies Used

| Technology       | Purpose                                |
| :--------------- | :------------------------------------- |
| Python           | Main programming language              |
| Jupyter Notebook | Development environment                |
| Pandas           | Data loading and manipulation          |
| NumPy            | Numerical operations                   |
| Scikit-learn     | Machine learning and TF-IDF            |
| NLTK             | Natural Language Processing dependency |

## Project Structure

```text
SMS Spam Detection System/
│
├── spam_detection.ipynb
│   └── Data preprocessing, model training,
│       evaluation, and sample predictions
│
├── spam.csv
│   └── SMS Spam Collection dataset
│
├── requirements.txt
│   └── Project dependencies
│
├── SMS Spam Detection Report.pdf
│   └── Project documentation
│
└── README.md
    └── Project overview and instructions
```

## Installation and Setup

Follow these steps to run the project on your local machine.

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd "SMS Spam Detection System"
```

**3. Create a virtual environment**

```powershell
python -m venv .venv
```

**4. Activate the virtual environment**

```powershell
.venv\Scripts\Activate.ps1
```

**5. Install the required dependencies**

```bash
python -m pip install -r requirements.txt
```

**6. Launch Jupyter Notebook**

```bash
jupyter notebook spam_detection.ipynb
```

Run the notebook cells from top to bottom.

**Note:** Keep `spam.csv` in the same directory as the notebook because the dataset is loaded using a relative file path.

## Data Preprocessing

Before training the model, the SMS dataset goes through several preprocessing steps.

1. Load the dataset using Pandas with Latin-1 encoding.
2. Select the relevant columns (`v1` and `v2`).
3. Rename the columns to `label` and `message`.
4. Convert labels into numerical values:
   - `ham` → `0`
   - `spam` → `1`
5. Convert all message text to lowercase.
6. Remove punctuation using Python's `string.punctuation`.

These steps help prepare the text data for machine learning.

## TF-IDF Feature Extraction

The project uses `TfidfVectorizer` from Scikit-learn to convert SMS messages into numerical feature vectors.

TF-IDF (Term Frequency–Inverse Document Frequency) assigns importance to words based on their frequency in a message and their distribution across the dataset.

The resulting numerical vectors are used as input features for the classification model.

## Machine Learning Algorithm

**Multinomial Naive Bayes**

The project uses the Multinomial Naive Bayes algorithm, a probabilistic classification method commonly used for text classification tasks.

The dataset is divided into:

- **80% Training Data:** Used to train the model.
- **20% Testing Data:** Used to evaluate model performance.

The train-test split uses `random_state=42` to make the experiment reproducible.

## Sample Predictions

The trained model can classify new SMS messages.

| Input SMS                             | Prediction   |
| :------------------------------------ | :----------- |
| Congratulations! You won free tickets | Spam         |
| Hey, are you coming to college today? | Normal (Ham) |

**Example prediction code:**

```python
message = ["Congratulations! You won free tickets"]

message_vector = tfidf.transform(message)

prediction = int(model.predict(message_vector)[0])

if prediction == 1:
    print("Message is Spam")
else:
    print("Message is Normal")
```

**Expected output:**

```text
Message is Spam
```

### Prediction Labels

| Label | Meaning      |
| :---: | :----------- |
|  `0`  | Normal (Ham) |
|  `1`  | Spam         |

## Dataset Information

The project uses the **SMS Spam Collection Dataset**, which contains SMS messages labelled as spam or ham.

The original CSV file includes the following relevant columns:

- `v1`: Message category (ham or spam).
- `v2`: SMS message content.

Example dataset records:

| Label | Message                                                   |
| :---- | :-------------------------------------------------------- |
| ham   | Ok lar... Joking wif u oni...                             |
| spam  | Free entry in a weekly competition to win tickets...      |
| ham   | Go until jurong point, crazy.. Available only in bugis... |

Unused columns are removed during data preparation.

## Learning Outcomes

Through this project, I gained practical experience in:

- Text preprocessing and data cleaning.
- Working with real-world text datasets.
- Feature extraction using TF-IDF.
- Training machine learning classification models.
- Splitting datasets into training and testing sets.
- Evaluating model accuracy.
- Building a simple SMS spam prediction system.

## Future Improvements

Some planned improvements for this project include:

- Build a Scikit-learn Pipeline to combine text vectorization and classification.
- Fit TF-IDF only on training data to prevent data leakage.
- Evaluate the model using precision, recall, F1-score, and a confusion matrix.
- Apply stratified sampling and cross-validation.
- Save and load the trained model for future predictions.
- Develop a web-based interface for real-time SMS classification.
- Add automated tests and output screenshots.

## Resume Description

Developed an SMS Spam Detection System using Python, Natural Language Processing, TF-IDF feature extraction, and the Multinomial Naive Bayes algorithm. Achieved approximately **95.70% test accuracy** and implemented predictions for custom SMS messages.

## Author

**Ajitesh Dakua**

Machine Learning | Python | Natural Language Processing

---

_If you find this project useful, consider giving the repository a star!_
