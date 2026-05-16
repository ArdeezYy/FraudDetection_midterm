# Fraud Detection Midterm - Deep Learning

Repository ini berisi submission UTS individual untuk task fraud detection. Tujuan project adalah membangun pipeline end-to-end deep learning yang memprediksi probabilitas transaksi online bersifat fraud (`isFraud`) dari data transaksi.

## Identitas

- Nama: Ardika Putra Hadian
- NIM: 101032300240
- Kelas: tk-47-01

## Dataset

Dataset yang digunakan:

- `train_transaction.csv`
- `train_identity.csv` jika tersedia
- Target: `isFraud`
- ID transaksi: `TransactionID`

Dataset CSV tidak disertakan di repository karena ukurannya besar. Letakkan file lokal pada path berikut sebelum menjalankan notebook:

```text
dataset/train_transaction.csv
```

Jika tersedia, letakkan juga file test pada:

```text
dataset/test_transaction.csv
dataset/test_identity.csv
```

Notebook akan membuat `submission.csv` secara otomatis jika `test_transaction.csv` tersedia. Jika file test tidak ada, evaluasi tetap berjalan menggunakan stratified validation split dari `train_transaction.csv`.

PDF menyebut transaction dan identity tables. Pada workspace pengerjaan ini hanya `train_transaction.csv` yang tersedia, sehingga hasil run memakai transaction features. Notebook utama sudah mendukung merge identity table secara opsional melalui `TransactionID` jika file identity ditambahkan.

## Notebook

Notebook utama:

- `midterm_deep_learning_fraud_detection_colab.ipynb`

Notebook dengan output hasil run:

- `midterm_deep_learning_fraud_detection_colab_50k_executed.ipynb`
- `midterm_deep_learning_fraud_detection_colab_executed.ipynb`

Gunakan notebook utama untuk menjalankan ulang eksperimen. Notebook executed disertakan agar hasil training, tuning, grafik, dan confusion matrix dapat dilihat langsung di GitHub.

## Pipeline

Pipeline yang dikerjakan sesuai instruksi UTS:

- Load dataset dan EDA singkat
- Analisis missing values
- Analisis class imbalance
- Data preprocessing untuk fitur numerik dan kategorikal
- Feature preparation dengan ordinal encoding dan embedding kategorikal
- Train/validation split stratified
- Model deep learning tabular menggunakan PyTorch MLP
- Handling imbalance menggunakan `pos_weight` pada `BCEWithLogitsLoss`
- Hyperparameter tuning menggunakan Optuna
- Experiment tracking menggunakan MLflow
- Evaluasi menggunakan ROC-AUC, PR-AUC, F1, precision, recall, dan confusion matrix
- Optional generation `submission.csv` jika `test_transaction.csv` tersedia

## Model

Model yang digunakan adalah neural network tabular berbasis PyTorch:

- Numeric features diproses dengan median imputation dan standard scaling
- Categorical features diproses dengan imputation, ordinal encoding, dan embedding layer
- Output layer menghasilkan binary logit untuk prediksi fraud
- Loss function: `BCEWithLogitsLoss`
- Optimizer: `AdamW`

Framework deep learning yang digunakan adalah PyTorch karena mendukung CUDA pada environment lokal dan cocok untuk workflow tabular berbasis GPU.

## Hasil Awal

Hasil berikut berasal dari run awal dengan konfigurasi:

- `FAST_DEV_RUN = True`
- `FAST_SAMPLE_SIZE = 50_000`
- `N_TRIALS = 5`
- validation split 20%

| Metric | Value |
| --- | ---: |
| ROC-AUC | 0.850505 |
| PR-AUC | 0.388453 |
| F1 | 0.414023 |
| Precision | 0.497992 |
| Recall | 0.354286 |
| Best threshold | 0.867543 |

Confusion matrix validation set:

|  | Predicted Not Fraud | Predicted Fraud |
| --- | ---: | ---: |
| Actual Not Fraud | 9,525 | 125 |
| Actual Fraud | 226 | 124 |

Baseline fraud rate pada sample adalah sekitar 0.035. Nilai PR-AUC 0.388453 jauh di atas baseline, sehingga model awal sudah menangkap pola fraud dan layak dilanjutkan ke full dataset atau Optuna trial tambahan.

Best Optuna parameters dari run awal:

```python
{
    "hidden_dim": 512,
    "dropout": 0.1603029599727314,
    "lr": 0.0006858342468202389,
    "weight_decay": 5.746140095229265e-05,
    "batch_size": 1024,
}
```

## Cara Menjalankan

Jalankan lokal:

```powershell
conda activate deeplearning
pip install -r requirements.txt
jupyter notebook midterm_deep_learning_fraud_detection_colab.ipynb
```

Jalankan di Google Colab:

1. Upload notebook ke Google Colab.
2. Upload dataset ke folder `dataset/` atau mount Google Drive.
3. Sesuaikan `DATA_DIR` jika dataset disimpan di Drive.
4. Pilih runtime GPU.
5. Jalankan semua cell dari atas.

Untuk eksperimen cepat, biarkan:

```python
FAST_DEV_RUN = True
```

Untuk training final full dataset, ubah menjadi:

```python
FAST_DEV_RUN = False
```

## Navigasi Repository

```text
.
|-- README.md
|-- requirements.txt
|-- dataset/
|   `-- README.md
|-- midterm_deep_learning_fraud_detection_colab.ipynb
|-- midterm_deep_learning_fraud_detection_colab_50k_executed.ipynb
|-- midterm_deep_learning_fraud_detection_colab_executed.ipynb
|-- notebook_outputs/
|-- notebook_outputs_50k/
`-- mlruns/
```

## Catatan

`test_transaction.csv` belum tersedia pada saat pengerjaan ini, sehingga `submission.csv` belum dibuat. Notebook tetap memuat cell optional untuk membuat submission ketika file test ditambahkan.
