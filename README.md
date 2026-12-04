# Gelar Rasa 2024 — Analisis Penjualan dan Deteksi Fraud (Tim Statcore)

Notebook kompetisi Gelar Rasa 2024 (UPN "Veteran" Jawa Timur) oleh tim Statcore.

| File | Isi |
|---|---|
| `Gelar Rasa.ipynb` | Versi lomba. Bagian A: analisis penjualan benih dan pupuk. Bagian B: regresi, clustering, dan klasifikasi fraud. |
| `Gelar_Rasa_Bagian_B_v2.ipynb` | Bagian B dikerjakan ulang setelah audit (4 Des 2026). **Pakai versi ini untuk angka Bagian B.** |
| `sales.xlsx`, `fraud.xlsx` | Data dari panitia. |

## Bagian A — Analisis penjualan (tidak berubah)
999 transaksi penjualan benih dan pupuk tahun 2021–2023, total USD 16,84 juta. Analisis per produk, tipe pelanggan, dan sales rep. Tiga sales rep teratas: BC1984 (USD 3,59 juta), AA1986 (USD 3,52 juta), DD1988 (USD 3,22 juta).

## Bagian B — Apa yang diperbaiki di versi 2
| Bagian | Versi lomba | Versi 2 |
|---|---|---|
| Regresi nilai transaksi | `amt` ikut menjadi fitur untuk memprediksi `amt`, sehingga R² = 0,99994 | Tanpa `amt`: LightGBM MAE USD 70,2, R² 0,388 (baseline median per kategori: MAE USD 88,3) |
| Clustering | `city_pop` tidak di-scale; silhouette 0,89 hanya memotong populasi kota | Setelah log + scaling, silhouette 0,38–0,39 |
| Klasifikasi fraud | SMOTE sebelum split, threshold dipilih di data uji, baris duplikat, F1 0,978 | Duplikat dibuang, data dibagi per pemegang kartu, SMOTE hanya di data latih, threshold dari data latih. Data uji (38 pemegang kartu baru, 3.048 transaksi, 12,2% fraud): recall 0,949, presisi 0,962, F1 0,955, PR-AUC 0,989 |

Temuan lain: label fraud di data ini hampir ditentukan tanggal (Januari–November 2020 seluruhnya fraud, Desember 2020 seluruhnya non-fraud), jadi fitur tanggal dan pembagian berdasarkan waktu tidak bisa dipakai. Ada 63 baris duplikat dan 2 label yang rusak.

## Menjalankan
```bash
pip install pandas numpy scikit-learn imbalanced-learn lightgbm matplotlib seaborn openpyxl
jupyter notebook Gelar_Rasa_Bagian_B_v2.ipynb
```

## Keterbatasan
Data dari panitia lomba dan tampaknya simulasi; hasil menggambarkan dataset ini, bukan perusahaan atau bank nyata.
