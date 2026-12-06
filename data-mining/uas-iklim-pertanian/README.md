# UAS Data Mining: Clustering, Klasifikasi, dan Apriori

Proyek ujian akhir semester Lab Data Mining dengan tema lingkungan dan iklim. Proyek ini terdiri dari tiga bagian yang saling terhubung:

1. **Clustering** (K-Means) pada data dampak perubahan iklim terhadap pertanian.
2. **Klasifikasi** (KNN, Naive Bayes, SVM, Random Forest) untuk memprediksi cluster hasil bagian 1.
3. **Apriori** (aturan asosiasi) pada data transaksi minimarket.

Notebook lengkap: [`uas-data-mining-clustering-klasifikasi-apriori.ipynb`](uas-data-mining-clustering-klasifikasi-apriori.ipynb)

## Data

Data tidak disertakan di repositori ini. Silakan unduh sendiri dari sumbernya.

| Bagian | Dataset | Ukuran |
|---|---|---|
| Clustering dan klasifikasi | `climate_change_impact_on_agriculture_2024` (Kaggle) | 10.000 baris, 15 kolom (10 numerik, 4 kategorik, 1 tahun) |
| Apriori | `groceries` (transaksi minimarket) | 9.835 transaksi, 169 produk unik |

## Bagian A: Clustering

**Pra-pemrosesan.** Tidak ada data hilang maupun duplikat. Outlier hanya ada pada `Economic_Impact_Million_USD` (177 baris, 1,77%), ditangani dengan *capping* pada batas IQR agar jumlah baris tetap 10.000. Kolom `Year` dibuang, dan empat kolom kategorik di-encode dengan `LabelEncoder`.

**Seleksi fitur.** Sebagian besar fitur hampir tidak berkorelasi satu sama lain. Dengan ambang korelasi maksimum 0,20, hanya tiga fitur yang dipertahankan: `Economic_Impact_Million_USD`, `Crop_Yield_MT_per_HA`, dan `Average_Temperature_C`.

| Pendekatan | Jumlah fitur | Silhouette (k = 3) |
|---|---|---|
| Seluruh fitur | 14 | 0,0679 |
| PCA (95% varians) | 13 | 0,0695 |
| **Seleksi korelasi** | **3** | **0,3742** |

Jumlah cluster k = 3 dipilih karena Elbow Method dan Silhouette sama-sama menunjuk angka itu pada fitur terpilih.

**Hasil, sebagaimana tercatat di notebook:**

| Cluster | Karakter | Rata-rata hasil panen (MT/ha) | Rata-rata dampak ekonomi (juta USD) |
|---|---|---|---|
| 0 | Dingin, hasil panen rendah | 1,61 | 454 |
| 1 | Hangat, hasil panen rendah-menengah | 1,93 | 485 |
| 2 | Hasil panen dan dampak ekonomi tinggi | 3,36 | 1.134 |

## Bagian B: Klasifikasi

Label cluster dipakai sebagai target. Data dibagi 80% latih dan 20% uji dengan `stratify`.

| Model | Akurasi uji |
|---|---|
| SVM (linear, C = 10, setelah tuning) | 99,60% |
| Random Forest (100 pohon, default) | 97,60% |
| Naive Bayes (default) | 97,35% |
| KNN (K = 49, default) | 93,75% |

Baseline menebak kelas mayoritas hanya 38,05%. Model terpilih adalah SVM linear. Tuning dengan `GridSearchCV` hanya menaikkan SVM (dari 99,35%); Random Forest dan Naive Bayes nyaris tidak berubah, dan KNN justru turun karena rentang K yang diuji tidak mencakup K = 49.

**Catatan penting saat membaca hasil ini.** Label `Target` berasal dari K-Means, yang membagi ruang fitur dengan batas lurus. Karena itu akurasi yang sangat tinggi, terutama pada SVM linear, sebagian besar mencerminkan cara label dibentuk, bukan kemampuan memprediksi fenomena nyata. Feature importance Random Forest juga menunjukkan tiga fitur pembentuk cluster menyumbang sekitar 91% kepentingan.

## Bagian C: Apriori

Dengan `min_support = 0,005`:

- 1.001 frequent itemsets (120 satu item, 605 dua item, 264 tiga item, 12 empat item).
- 487 aturan asosiasi pada `confidence >= 0,30`, dengan 109 di antaranya tergolong kuat (`confidence >= 0,50` dan `lift >= 2`).
- Tiga produk dengan support tertinggi: `whole milk` (25,55%), `other vegetables` (19,35%), dan `rolls/buns` (18,39%).
- Aturan dengan lift tertinggi: {`pip fruit`, `root vegetables`} → {`other vegetables`, `whole milk`}, lift 4,72.

Prinsip antimonotonicity membuat ruang pencarian kandidat tiga item turun dari 790.244 kombinasi menjadi 3.458 (terpangkas 99,56%).

## Cara menjalankan

Notebook ditulis untuk Google Colab, dan juga bisa dijalankan lokal bila kedua file data berada di folder yang sama.

1. Unggah kedua file data ke Google Drive (atau ke folder kerja).
2. Pasang paket tambahan: `pip install kneed mlxtend`.
3. Jalankan seluruh sel dari atas ke bawah.

Paket yang dipakai: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `kneed`, `mlxtend`.
