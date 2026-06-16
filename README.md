# BMLP - Machine Learning Project: Clustering & Classification

Proyek Machine Learning untuk submission BMLP (Belajar Machine Learning untuk Pemula) Coding Camp Powered by DBS Foundation 2026 yang mencakup analisis clustering dan klasifikasi data.

## 📁 Struktur Folder

```
BMLP_Dary-Ihsan-Amanullah/
├── [Clustering]_Submission_Akhir_BMLP_Dary-Ihsan-Amanullah.ipynb
├── [Klasifikasi]_Submission_Akhir_BMLP_Dary-Ihsan-Amanullah.ipynb
├── data_clustering.csv
├── data_clustering_inverse.csv
├── model_clustering.h5
├── PCA_model_clustering.h5
├── decision_tree_model.h5
├── explore_RandomForest_classification.h5
├── tuning_classification.h5
├── requirements.txt
└── README.md
```

## 📊 Deskripsi Proyek

### 1. Clustering Analysis (`[Clustering]_Submission_Akhir_BMLP_Dary-Ihsan-Amanullah.ipynb`)
- **Tujuan**: Mengelompokkan data menjadi cluster-cluster yang bermakna
- **Teknik**: K-Means Clustering, PCA (Principal Component Analysis)
- **Output**: 
  - Model clustering (`model_clustering.h5`)
  - Model PCA (`PCA_model_clustering.h5`)
  - Dataset dengan label cluster (`data_clustering.csv`, `data_clustering_inverse.csv`)

### 2. Classification Analysis (`[Klasifikasi]_Submission_Akhir_BMLP_Dary-Ihsan-Amanullah.ipynb`)
- **Tujuan**: Mengklasifikasikan data berdasarkan hasil clustering
- **Algoritma**:
  - Decision Tree Classifier (baseline model)
  - Random Forest Classifier (exploration & tuning)
- **Output**:
  - Model Decision Tree (`decision_tree_model.h5`)
  - Model Random Forest (`explore_RandomForest_classification.h5`)
  - Model tuning (`tuning_classification.h5`)

## 🚀 Cara Menggunakan

### Prerequisites
- Python 3.8+
- Jupyter Notebook atau Google Colab
- Library yang tertera di `requirements.txt`

### Setup

1. Clone repository ini:
```bash
git clone https://github.com/your-username/BMLP_Dary-Ihsan-Amanullah.git
cd BMLP_Dary-Ihsan-Amanullah
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Buka Jupyter Notebook:
```bash
jupyter notebook
```

4. Jalankan notebook dalam urutan:
   - `[Clustering]_Submission_Akhir_BMLP_Dary-Ihsan-Amanullah.ipynb` (terlebih dahulu)
   - `[Klasifikasi]_Submission_Akhir_BMLP_Dary-Ihsan-Amanullah.ipynb` (setelahnya)

## 📋 Requirements

Lihat `requirements.txt` untuk daftar lengkap dependencies.

Library utama yang digunakan:
- **pandas**: Data processing dan manipulation
- **numpy**: Numerical computing
- **scikit-learn**: Machine learning algorithms
- **tensorflow/keras**: Deep learning dan model training
- **matplotlib/seaborn**: Data visualization

## 📈 Model Performance

### Clustering
- Metrik evaluasi: Silhouette Score, Davies-Bouldin Index
- Jumlah cluster optimal: [lihat output notebook]

### Classification
- **Decision Tree**:
  - Accuracy: [lihat output notebook]
  - Precision: [lihat output notebook]
  - Recall: [lihat output notebook]
  - F1-Score: [lihat output notebook]

- **Random Forest**:
  - Accuracy: [lihat output notebook]
  - Precision: [lihat output notebook]
  - Recall: [lihat output notebook]
  - F1-Score: [lihat output notebook]

## 🔍 File Penjelasan

| File | Deskripsi |
|------|-----------|
| `data_clustering.csv` | Dataset hasil clustering (pre-processing standar) |
| `data_clustering_inverse.csv` | Dataset hasil clustering (dengan inverse transformation) |
| `model_clustering.h5` | Model K-Means atau algoritma clustering lainnya |
| `PCA_model_clustering.h5` | Model PCA untuk dimensionality reduction |
| `decision_tree_model.h5` | Baseline classification model (Decision Tree) |
| `explore_RandomForest_classification.h5` | Eksplorasi model random forest |
| `tuning_classification.h5` | Model dengan hyperparameter tuning |

## 📝 Catatan Penting

- Semua model dilatih menggunakan data hasil clustering
- Model disimpan dalam format `.h5` untuk kompatibilitas dengan Keras/TensorFlow
- Dataset CSV berisi fitur yang sudah di-preprocess dan label cluster
- Untuk reproducibility, pastikan random seed sudah di-set di setiap cell

## 🎓 Learning Outcomes

Melalui proyek ini, Anda akan belajar:
- ✅ Teknik clustering dan interpretasi hasil
- ✅ Dimensionality reduction dengan PCA
- ✅ Classification dengan multiple algorithms
- ✅ Hyperparameter tuning dan model optimization
- ✅ Evaluasi model dengan berbagai metrik
- ✅ Data preprocessing dan feature engineering

## 📧 Contact & Support

Untuk pertanyaan atau feedback, silakan kontak:
- **Author**: Dary Ihsan Amanullah
- **Program**: Coding Camp Powered by DBS Foundation 2026

## 📄 License

Dataset dan model dalam proyek ini disesuaikan untuk pembelajaran akademis.
Pastikan untuk memahami lisensi original dataset sebelum distribusi lebih lanjut.

---

**Last Updated**: _2026_
