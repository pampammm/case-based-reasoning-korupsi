# Sistem Case-Based Reasoning (CBR) Putusan Pidana Korupsi

Sistem CBR berbasis Python untuk menganalisis dan memprediksi putusan pengadilan pada kasus **Tindak Pidana Korupsi** dari Direktori Putusan Mahkamah Agung Republik Indonesia.

## Informasi Proyek

| Item | Detail |
|------|--------|
| Mata Kuliah | Penalaran Komputer |
| Domain | Pidana Khusus Korupsi Negara |
| Model | TF-IDF + Support Vector Machine (SVM) |
| Dataset | 35 putusan MA RI |
| Sumber Data | [putusan3.mahkamahagung.go.id](https://putusan3.mahkamahagung.go.id) |

---

## Struktur Proyek

```
cbr_korupsi/
├── data/
│   ├── raw/               # PDF dan TXT putusan (case_001 - case_035)
│   ├── processed/         # cases.csv, cases.json, model (.pkl)
│   ├── eval/              # queries.json, retrieval_metrics.csv, prediction_metrics.csv
│   └── results/           # predictions.csv
├── notebooks/
│   ├── 01_preprocessing.ipynb       # Tahap 1: Membangun Case Base
│   ├── 02_case_representation.ipynb # Tahap 2: Case Representation
│   ├── 03_retrieval.ipynb           # Tahap 3: Case Retrieval
│   ├── 04_predict.ipynb             # Tahap 4: Case Solution Reuse
│   └── 05_evaluation.ipynb          # Tahap 5: Model Evaluation
├── logs/
│   ├── cleaning.log
│   └── cleaning_stats.csv
├── README.md
└── requirements.txt
```

---

## Cara Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/cbr_korupsi.git
cd cbr_korupsi
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Jalankan Jupyter Notebook

```bash
jupyter notebook
```

---

## Cara Menjalankan Pipeline End-to-End

Jalankan notebook secara berurutan:

### Tahap 1 — Membangun Case Base
```
notebooks/01_preprocessing.ipynb
```
- Input  : 35 file PDF di `data/raw/`
- Output : 35 file TXT bersih di `data/raw/`

### Tahap 2 — Case Representation
```
notebooks/02_case_representation.ipynb
```
- Input  : file TXT dari Tahap 1
- Output : `data/processed/cases.csv` dan `cases.json`

### Tahap 3 — Case Retrieval
```
notebooks/03_retrieval.ipynb
```
- Input  : `cases.csv`
- Output : model TF-IDF + SVM (.pkl), `data/eval/queries.json`

### Tahap 4 — Case Solution Reuse
```
notebooks/04_predict.ipynb
```
- Input  : model dari Tahap 3
- Output : `data/results/predictions.csv`

### Tahap 5 — Model Evaluation
```
notebooks/05_evaluation.ipynb
```
- Input  : model + predictions dari tahap sebelumnya
- Output : `data/eval/retrieval_metrics.csv`, `data/eval/prediction_metrics.csv`

---

## Hasil Evaluasi

Lihat `data/eval/retrieval_metrics.csv` dan `prediction_metrics.csv` setelah pipeline dijalankan dengan dataset baru.

---

## Siklus CBR

```
Query Kasus Baru
      ↓
[RETRIEVE] TF-IDF + Cosine Similarity → Top-5 Kasus Mirip
      ↓
[REUSE] Weighted Similarity → Prediksi Label (bersalah/bebas)
      ↓
[EVALUATE] Accuracy, Precision, Recall, F1-Score
```

---

## Requirements

Lihat `requirements.txt` untuk daftar lengkap library.
