# cmp6202-spambase-classification
# Email Spam Classification with Spambase

This CMP6202 coursework compares Logistic Regression and Random Forest
against a majority-class baseline for classifying emails as spam or
legitimate. It also tests how performance changes when the `george`
and `650` features are removed.

## How to run

1. Download or clone this repository.
2. Open a terminal in the repository folder and run:

   ```bash
   python -m pip install -r requirements.txt
   jupyter notebook
   ```

3. Open `spambase_classification.ipynb` and run all cells in order.

The notebook reads the dataset from `data/` and saves the metrics and
confusion matrices in `results/`.

## Dataset

Hopkins, M., Reeber, E., Forman, G. and Suermondt, J. (1999).
[Spambase](https://doi.org/10.24432/C53G6X). UCI Machine Learning Repository.
Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
