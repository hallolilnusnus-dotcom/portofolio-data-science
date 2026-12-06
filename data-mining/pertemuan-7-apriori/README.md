# Praktikum Pertemuan 7: Market Basket Analysis dengan Apriori

Praktikum Data Mining tentang analisis keranjang belanja (*market basket analysis*) memakai algoritma Apriori pada data transaksi minimarket.

Notebook: [`pertemuan-7-market-basket-apriori.ipynb`](pertemuan-7-market-basket-apriori.ipynb)

## Isi notebook

1. **Dasar teori.** Rumus Support, Confidence, dan Lift, serta prinsip antimonotonicity.
2. **Simulasi mini.** Perhitungan manual dengan 5 transaksi. Contoh: aturan Roti → Mentega memiliki Support 0,60, Confidence 0,75, dan Lift 0,9375 (di bawah 1, jadi kedua produk justru sedikit saling menjauhi).
3. **Praktikum pada data minimarket.**
   - Eksplorasi data dan distribusi ukuran keranjang.
   - Transformasi ke *one-hot encoding* dengan `TransactionEncoder`.
   - Pencarian *frequent itemsets* dengan `apriori`.
   - Pembentukan *association rules* dan penyaringan aturan kuat.
   - Visualisasi: scatter plot Support vs Confidence (warna = Lift), barplot aturan teratas, dan heatmap Lift.
4. **Interpretasi bisnis.** Contoh strategi penataan rak (*cross-merchandising*) dan paket promo.

## Hasil, sebagaimana tercatat di notebook

| Hal | Nilai |
|---|---|
| Jumlah transaksi / produk unik | 1.000 / 27 |
| Rata-rata item per keranjang | 4,71 (min 1, maks 14) |
| `min_support` | 0,05 (minimal muncul di 50 transaksi) |
| Frequent itemsets | 203 (19 satu item, 96 dua item, 74 tiga item, 14 empat item) |
| Aturan asosiasi (`confidence >= 0,50`) | 296 |
| Aturan kuat (`confidence >= 0,60` dan `lift >= 2`) | 256 |

Temuan utama:

- Produk paling populer adalah Mie Instan (support 0,389), disusul Roti Tawar (0,333) dan Beras 5kg (0,309).
- Pasangan dua produk yang paling sering muncul bersama: Telur Ayam dengan Mie Instan (support 0,265).
- Asosiasi satu-ke-satu terkuat ada pada kelompok perlengkapan bayi (Popok Bayi dan Tisu Basah, lift 4,66) dan perlengkapan mandi (Shampo dan Sabun Mandi, lift 3,45).
- Aturan dengan lift tertinggi (9,74) melibatkan empat item, yaitu Roti Tawar dan Minyak Goreng dengan Beras 5kg dan Selai Cokelat. Support-nya kecil (0,054), jadi aturan seperti ini perlu dibaca bersama frekuensinya.

## Data

File `transaksi_minimarket.csv` tidak disertakan di repositori ini. Notebook mengharapkan kolom `ID_Transaksi`, `Item_Belanja` (nama produk dipisah koma), dan `Jumlah_Item`.

## Cara menjalankan

Notebook ditulis untuk Google Colab dan membaca data dari Google Drive (`/content/drive/MyDrive/transaksi_minimarket.csv`).

1. Unggah `transaksi_minimarket.csv` ke Google Drive.
2. Pasang paket yang dibutuhkan: `pip install pandas matplotlib seaborn mlxtend`.
3. Jalankan seluruh sel dari atas ke bawah.

Proyek lain yang memakai Apriori pada data berbeda ada di [UAS Data Mining](../uas-iklim-pertanian/).
