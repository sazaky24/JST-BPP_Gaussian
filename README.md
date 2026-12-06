# JST-CriticWASPAS: Prediksi Return Harian IHSG dengan Backpropagation, Gaussian HMM, dan Kombinasi

## 📋 Ringkasan Proyek

Proyek ini melakukan eksperimen peramalan return harian IHSG (Indonesia Stock Exchange Composite Index) menggunakan berbagai pendekatan model:
1. **Backpropagation** (MLPRegressor) dengan 12 fitur harga/volatilitas
2. **Gaussian HMM** (Hidden Markov Model) dengan probabilitas state
3. **Gaussian + Backpropagation** - menggabungkan fitur probabilitas state Gaussian ke dalam backpropagation
4. **Stacking** - kombinasi prediksi backpropagation dan Gaussian menggunakan regresi linear

Eksperimen ini mengikuti struktur artikel dengan Bab 2 (metode dan skenario), Bab 3 (hasil), dan evaluasi statistik lengkap.

## 🎯 Tujuan

- Mencoba empat model peramalan yang berbeda pada data IHSG harian
- Menguji ketahanan model pada data eksternal (440 baris terakhir, kronologis)
- Membandingkan model menggunakan uji statistik Diebold-Mariano, Clark-West, McNemar, dan Bootstrap blok

## 📊 Arsitektur Eksperimen

### Empat Percobaan yang Diperkenalkan

| Percobaan | Model | Masukan | Alasan |
|-----------|-------|---------|--------|
| 1 | **Backpropagation** | 12 fitur harga/volatilitas | Pembanding utama (tanpa informasi rezim) |
| 2 | **Gaussian saja** | Return harapan dari rezim Gaussian | Menguji apakah informasi rezim saja sudah cukup |
| 3 | **Gaussian + Backpropagation** | 12 fitur + probabilitas state Gaussian | Menguji apakah informasi rezim memperbaiki backpropagation bila dijadikan fitur |
| 4 | **Stacking** (Backpropagation + Gaussian) | Prediksi percobaan 1 dan 2 | Menguji apakah penggabungan hasil dua model lebih baik |

### Pembagian Data

| Split | Jumlah Baris | Periode | Cara Pembagian | Fungsi |
|-------|-------------|---------|----------------|--------|
| **train** | 3,078 | 2006-05-01 s/d 2024-12-30 | Acak (seed 42) | Melatih Gaussian dan backpropagation |
| **validation** | 734 | 2006-05-03 s/d 2024-12-19 | Acak (seed 42) | Menentukan bobot stacking |
| **test** | 722 | 2006-05-08 s/d 2024-12-20 | Acak (seed 42) | Menguji generalisasi pada kondisi pasar yang sama |
| **external** | 440 | 2025-01-02 s/d 2026-11-09 | Kronologis (440 hari terakhir) | Menguji ketahanan pada masa depan |

### Fitur yang Digunakan (12 features)

- `log_return` - return log hari ini
- `lag1` - `lag20` - lag return 1, 2, 3, 5, 10, 20 hari
- `vol5` - volatilitas 5 hari (annualized)
- `vol20` - volatilitas 20 hari (annualized)
- `range_pct` - rentang harga harian (%)
- `oc_return` - return open-close
- `gap` - gap pembukaan

### Parameter Model

- **Gaussian HMM**: Jumlah state K=4 (dipilih dengan BIC terendah), covariance_type='full', 10 inisialisasi dengan seed yang berbeda
- **Backpropagation**: Satu arsitektur untuk semua percobaan (3 lapisan tersembunyi 64-32-16, ReLU, optimizer Adam, MSE), early stopping 15% data train, rata-rata 10 inisialisasi bobot (seed 42 sampai 51)
- **Stacking**: Regresi linear pada data validation dengan konstanta, bobot backpropagation, dan bobot Gaussian

## 📈 Hasil Utama

### Tabel 1: Hasil Evaluasi Empat Percobaan

Pada data **test** (acak):
- **Stacking** memiliki MSE terendah (1.5062 × 10^-4) dan MAE terendah (0.8241 × 10^-2)
- Backpropagation mendominasi pada data eksternal

Pada data **external** (kronologis):
- **Backpropagation** memiliki MSE terendah (0.4833 × 10^-4) dan MAE (1.0921 × 10^-2)

### Tabel 2: Hasil Uji Statistik

Uji dievaluasi dengan metode Diebold-Mariano (DM), Clark-West (CW), McNemar, dan Bootstrap blok dengan koreksi Holm untuk tiga perbandingan.

**Kesimpulan uji:**
- Pada data test: Stacking signifikan lebih baik dari Gaussian saja (DM p=0.083 < 0.05 setelah Holm), namun tidak signifikan dari Gaussian + Backpropagation
- Pada data external: Backpropagation lebih stabil dan menjadi referensi utama

## ⚙️ Cara Menjalankan

### Prasyarat

- Python 3.x
- Library: numpy, pandas, matplotlib, scipy, hmmlearn, scikit-learn

### Instalasi

```bash
pip install numpy pandas matplotlib scipy hmmlearn scikit-learn
```

### Eksekusi

1. Pastikan file `IHSG_2006-03-24_sampai_terbaru.csv` ada di direktori yang sama
2. Jalankan notebook:
   ```bash
   jupyter notebook Gaussian_HMM_Backprop_IHSG.ipynb
   ```
3. Atau dieksekusi sebagai script Python

### Struktur Output

- `outputs/tabel_pembagian_data.csv` - Tabel pembagian data
- `outputs/tabel_pemilihan_K.csv` - Hasil pemilihan state K berdasarkan BIC
- `outputs/tabel_profil_state.csv` - Profil state Gaussian HMM
- `outputs/tabel1_evaluasi.csv` - Hasil evaluasi MSE, MAE, akurasi arah
- `outputs/tabel2_ujistatistik.csv` - Hasil uji statistik

## 📚 Referensi

- Eksperimen ini dilakukan berdasarkan arsitektur dari artikel yang mengkaji metode backpropagation, Gaussian HMM, dan kombinasi keduanya untuk peramalan return saham
- Pembagian data mengikuti praktik out-of-sample evaluation dengan data eksternal kronologis
- Uji statistik menggunakan Diebold-Mariano, Clark-West, McNemar, dan Bootstrap blok dengan koreksi Holm

## 👥 Tim

Proyek ini dibuat sebagai bagian dari eksperimen pemodelan return IHSG dengan pendekatan JST-CriticWASPAS.

---
*README diotomatisasi berdasarkan eksperimen dalam `Gaussian_HMM_Backprop_IHSG.ipynb`*