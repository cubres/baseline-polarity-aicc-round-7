# Synonym or antonym: a WordNet baseline

A solution for the Kaggle competition `polarity-aicc-round-7`: given two words, decide whether they are synonyms or antonyms. It runs on a CPU in about 20 seconds, without fine-tuning a language model.

## Result

| Measure | Score |
|---|---|
| Kaggle public score | 0.9532 |
| Kaggle private score | 0.9766 |
| Macro-F1 on the 50 labelled training rows | 1.0000 |

The training set is very small, so the last number says little on its own.

## Method

WordNet synonym and antonym evidence, simple morphology rules, a hand-picked list of common complementary pairs, and a small ExtraTrees model as a fallback.

## What is here

| File | Contents |
|---|---|
| [baseline-polarity-aicc-round-7.ipynb](baseline-polarity-aicc-round-7.ipynb) | The solution |
| [submission.csv](submission.csv) | Generated predictions |
| [kernel-metadata.json](kernel-metadata.json) | Kaggle kernel settings |

## How to run

```bash
pip install numpy pandas scikit-learn nltk jupyter
jupyter notebook baseline-polarity-aicc-round-7.ipynb
```

First download `train.csv` and `test.csv` from the [competition page](https://www.kaggle.com/competitions/polarity-aicc-round-7/data) and put them next to the notebook. Set `POLARITY_DATA_DIR` to use another folder. The first run needs internet access for the WordNet data.

## Licence

Our own code is under the [MIT licence](LICENSE). The competition data belongs to its owners and is not included.
