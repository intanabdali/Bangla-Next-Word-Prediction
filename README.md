# Bangla Next Word Prediction

## Overview

This project explores next-word prediction for Bangla text using a
neural language-modeling approach. It preprocesses Bangla text,
tokenizes the corpus, creates input sequences, and trains an LSTM-based
model to predict subsequent words from a user-provided seed phrase.

The notebook also includes a Random Forest experiment and data-balancing
utilities. The primary interactive prediction workflow uses the trained
deep-learning model.

## Dataset

-   File: `original dataset.txt`
-   Format: Plain-text (`.txt`)
-   Language: Bangla
-   Content: Short Bangla sentences and paragraphs
-   Dataset size: The supplied text file contains a small corpus (23
    lines in the uploaded version).

**Important:** This is a small learning/demo dataset. Predictions may be
limited and should not be treated as production-quality language
generation.

## Main Workflow

1.  Load the Bangla text corpus.
2.  Clean text while retaining Bangla Unicode characters.
3.  Tokenize the text and create sequential training examples.
4.  Pad sequences to a consistent length.
5.  Train an LSTM-based next-word prediction model.
6.  Generate next-word predictions from a seed phrase.
7.  Use the interactive input cell to enter a Bangla phrase and request
    predictions.

## Technologies

-   Python
-   TensorFlow / Keras
-   LSTM (Long Short-Term Memory)
-   NumPy
-   Pandas
-   Scikit-learn
-   Imbalanced-learn
-   Matplotlib
-   Google Colab

## Repository Structure

``` text
Bangla-Next-Word-Prediction/
├── Bangal_Next_Word_Prediction.ipynb
├── original dataset.txt
├── README.md
└── requirements.txt
```

## Run in Google Colab

1.  Upload the notebook and `original dataset.txt` to Google Drive.
2.  Place both files in the same folder, or update the `file_path` in
    the notebook to match the dataset's actual Drive location.
3.  Open the notebook in Google Colab.
4.  Run the cells in order, including the Drive mounting and
    model-training cells.
5.  Run the final interactive cell, enter a Bangla phrase, choose the
    number of next words, and click **Predict Next Words**.

## Install Dependencies

``` bash
pip install -r requirements.txt
```

TensorFlow installation can vary by Python version and runtime. Google
Colab is recommended for running the notebook.

## Limitations

-   The included corpus is small and is intended for experimentation.
-   Model quality depends heavily on corpus size, vocabulary coverage,
    and training configuration.
-   The notebook's reported training/evaluation values should be
    verified by running it in the target environment.
-   This project is an educational prototype, not a production-ready
    Bangla language model.

## Author

**Intan Abdali**

-   GitHub: https://github.com/intanabdali
-   LinkedIn: https://www.linkedin.com/in/intan-abdali-2367b32a1/
