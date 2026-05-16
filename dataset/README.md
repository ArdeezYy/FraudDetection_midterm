# Dataset

Place the dataset files in this folder before running the notebook:

```text
dataset/train_transaction.csv
dataset/train_identity.csv
dataset/test_transaction.csv
dataset/test_identity.csv
```

`train_transaction.csv` is required for training and validation. `train_identity.csv` is optional and will be merged by `TransactionID` if available. `test_transaction.csv` is optional and only needed to generate `submission.csv`; `test_identity.csv` is also optional.

The CSV files are intentionally not committed because they are large.
