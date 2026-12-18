# Machine Learning Learning Journey

A collection of notebooks I built while learning machine learning, from core Python data libraries to image classifiers and a chatbot. Each folder is a self-contained project with its own notebook and notes.

All notebooks were developed in **Google Colab** and can be opened there directly.

## Tools & Libraries

`Python` · `NumPy` · `pandas` · `scikit-learn` · `PyTorch` · `Matplotlib` · `Google Colab`

## Projects

| # | Project | What it covers | Tools |
|---|---------|----------------|-------|
| 01 | [Fundamentals](01-fundamentals/) | Practice with arrays, DataFrames, a first scikit-learn model, and PyTorch tensors | NumPy, pandas, scikit-learn, PyTorch |
| 02 | [Candy Analysis](02-candy-analysis/) | Exploring which candy attributes relate to popularity | pandas, scikit-learn |
| 03 | [Titanic Survival](03-titanic-survival/) | Cleaning passenger data and predicting survival with classification models | pandas, scikit-learn |
| 04 | [Pets & Pet Matcher](04-pets/) | Analyzing pet data and building a model that matches pets to people | pandas, scikit-learn |
| 05 | [Fashion Classifier](05-fashion-classifier/) | Training a neural network to classify clothing images | PyTorch |
| 06 | [Waste Classifier](06-waste-classifier/) | Classifying waste images into categories for sorting | PyTorch |
| 07 | [Chatbot](07-chatbot/) | Building a simple conversational chatbot | Python |

## Repository Structure

```
ml-learning/
├── 01-fundamentals/
│   ├── numpy-basics.ipynb
│   ├── pandas-basics.ipynb
│   ├── scikit-learn-mini-lab.ipynb
│   └── pytorch-basics.ipynb
├── 02-candy-analysis/
├── 03-titanic-survival/
├── 04-pets/
├── 05-fashion-classifier/
├── 06-waste-classifier/
└── 07-chatbot/
```

## How to Run

1. Open any `.ipynb` file on GitHub.
2. Click the **Open in Colab** badge at the top of the notebook (or go to [colab.research.google.com](https://colab.research.google.com) → **File → Open notebook → GitHub** and paste the link).
3. Run the cells in order. Datasets are either included in the project folder or linked in that folder's README.

## What I Learned

- Loading, cleaning, and exploring real datasets with pandas
- Training and evaluating classic models with scikit-learn (train/test splits, accuracy, feature importance)
- Building and training neural networks in PyTorch for image classification
- Turning a notebook experiment into something other people can read and rerun
