# Klasifikasi Kebutuhan Perawatan Pasien (Rawat Inap vs. Rawat Jalan) Berdasarkan Parameter Pemeriksaan Hematologi Menggunakan Metode Random Forest dan Regresi Logistik

Repositori ini memuat seluruh luaran proyek akhir mata kuliah **Pengantar Sains Data**, Program Studi S1 Statistika, Fakultas Matematika dan Ilmu Pengetahuan Alam (FMIPA), Universitas Jenderal Soedirman (UNSOED) tahun 2026.

---

## 1. Deskripsi Singkat Proyek

Penentuan status perawatan pasien—apakah memerlukan **rawat inap (`in`)** atau cukup **rawat jalan (`out`)**—membutuhkan keputusan klinis yang cepat dan akurat berdasarkan kondisi fisiologis pasien yang tercermin dari hasil pemeriksaan darah lengkap (hematologi).

Proyek ini menerapkan tahapan lengkap *data science workflow* untuk menyelesaikan permasalahan klasifikasi biner:

* **Dataset:** *EHR Dataset for Patient Treatment Classification* (Sadikin, 2020 — Mendeley Data, V1, DOI: `10.17632/7kv3rctx7m.1`) yang terdiri dari 4.412 observasi dan 11 variabel (10 fitur prediktor dan 1 variabel target `SOURCE`).
* **Sampling & Pembagian Data:** Diambil sampel sebanyak **300 observasi** menggunakan *Stratified Random Sampling* (`random_state=42`), lalu dibagi secara *stratified* dengan proporsi **80:20** menjadi **240 data latih** dan **60 data uji**.
* **Prapemrosesan & Seleksi Fitur:** Validasi kualitas data, eliminasi multikolinearitas menggunakan *Variance Inflation Factor* (VIF) sehingga menyisakan **7 fitur terpilih** (`ERYTHROCYTE`, `LEUCOCYTE`, `THROMBOCYTE`, `MCH`, `MCHC`, `AGE`, `SEX`), *binary encoding* pada `SEX`, serta standardisasi fitur numerik menggunakan `StandardScaler` berbasis data latih untuk mencegah *data leakage*.
* **Pemodelan & Hasil Utama:** Membandingkan algoritma **Random Forest** dan **Logistic Regression** (termasuk optimasi *hyperparameter* menggunakan `GridSearchCV` dengan *10-Fold Cross-Validation*). Dengan memprioritaskan metrik **Recall** untuk menekan risiko klinis *False Negative*, **Random Forest (hasil *tuning*)** terpilih sebagai model terbaik dengan capaian **Recall 62,50%** dan **F1-Score 61,22%** pada data uji, serta mengidentifikasi `THROMBOCYTE` dan `LEUCOCYTE` sebagai prediktor paling berpengaruh.

---

## 2. Anggota Kelompok (Kelompok B)

| No. | Nama Anggota | NIM |
| :-: | :--- | :--- | :--- |
| 1 | **Putri Sitanggang** | `K1D025002` | 
| 2 | **Wafi Awaliya** | `K1D025008` | 
| 3 | **Musfirotun Masfufah** | `K1D025022` | 
| 4 | **Tasya Apriani Siregar** | `K1D025023` | 
---

## 3. Struktur Repositori

```text
├── Dataset/
│   ├── data-ori.csv                 # Dataset lengkap dari Mendeley Data (4.412 observasi)
│   └── data-ehr-300.csv             # Dataset sampel hasil Stratified Sampling (300 observasi)
├── Laporan Akhir/
│   └── Laporan_Akhir_Kelompok_B.pdf # Laporan lengkap proyek (BAB I–V, Daftar Pustaka, Lampiran)
├── Notebook Python/
│   └── PSD_Kelompok_B.ipynb         # Notebook kode analisis, pemodelan, tuning, dan evaluasi
├── Slide Presentasi/
│   └── Projek_Kelompok_B.pdf        # Salindia (slide) presentasi hasil proyek
└── README.md                        # Dokumentasi utama repositori
```

---

## 4. Petunjuk Menjalankan Notebook

Analisis pada proyek ini dikembangkan menggunakan bahasa pemrograman **Python 3**. Anda dapat menjalankan notebook melalui **Google Colaboratory** maupun secara lokal menggunakan **Jupyter Notebook / VS Code**.

### A. Menjalankan di Google Colaboratory (Direkomendasikan)

1. Unduh file notebook dari folder `Notebook Python/` dan file `data-ori.csv` dari folder `Dataset/`.
2. Buka [Google Colaboratory](https://colab.research.google.com/) dan unggah file `.ipynb` tersebut.
3. Unggah file **`data-ori.csv`** ke panel direktori kerja (*Files*) di sisi kiri Google Colab agar perintah `pd.read_csv('data-ori.csv')` dapat terbaca.
4. Klik menu **Runtime** -> **Run all** untuk menjalankan seluruh sel secara berurutan dari awal hingga akhir.

### B. Menjalankan Secara Lokal (Jupyter Notebook / VS Code)

1. *Clone* repositori ini ke komputer lokal Anda:

```bash
git clone [https://github.com/tasyasiregar094/](https://github.com/tasyasiregar094/)<nama-repositori-anda>.git
cd <nama-repositori-anda>
```

2. Pastikan pustaka (*library*) Python berikut sudah terpasang:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Salin file `data-ori.csv` dari folder `Dataset/` ke dalam folder `Notebook Python/` (atau sesuaikan *path* file pada sel pembacaan CSV).
4. Buka file notebook menggunakan Jupyter Notebook atau VS Code, lalu jalankan seluruh sel (*Restart & Run All*).
