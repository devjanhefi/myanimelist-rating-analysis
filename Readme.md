# MyAnimeList Rating Analysis

## Project Overview

Project ini berfokus pada eksplorasi dan analisis data MyAnimeList (MAL) untuk memahami pola rating, popularitas anime, genre, serta faktor-faktor yang memengaruhi penilaian pengguna. Project ini dibuat sebagai latihan analisis data sekaligus portofolio pembelajaran.

Secara sederhana: ini bukan project pamer. Ini project latihan serius untuk mengasah logika analisis, pemahaman data, dan disiplin kerja.

Dataset yang digunakan merupakan dataset publik MyAnimeList yang mencakup informasi skor, popularitas, engagement pengguna, serta atribut kategori anime.

---

## Tujuan Project

* Memahami struktur dan karakteristik dataset MyAnimeList

* Melakukan pembersihan data (data cleaning) secara sistematis

* Melakukan eksplorasi data (EDA) untuk menemukan pola tersembunyi

* Melatih kemampuan analisis data berbasis pertanyaan, bukan asumsi

* Menjadi pondasi untuk analisis yang lebih kompleks ke depannya

---

### Dataset

Dataset yang digunakan berasal dari MyAnimeList (MAL) dan berisi informasi seperti:

* Judul anime

* Skor / rating

* Jumlah user yang memberi rating

* Genre

* Tipe anime (TV, Movie, OVA, dll)

* Status dan metadata lainnya

Dataset ini bersifat publik dan digunakan hanya untuk keperluan pembelajaran.

---

### Tools yang Digunakan

Python

Pandas

NumPy

Matplotlib / Seaborn

Jupyter Notebook

---

### Tahapan Analisis

1. Data Understanding
   * Memahami kolom, tipe data, serta makna setiap variabel. Di tahap ini banyak kebingungan muncul, dan itu normal.

2. Data Cleaning

   * Menangani missing value

   * Menghapus data tidak relevan

   * Menyesuaikan tipe data

3. Exploratory Data Analysis (EDA)

   * Distribusi rating anime

   * Hubungan antara popularitas dan skor

   * Analisis genre

4. Perbandingan tipe anime

5. Insight & Interpretasi
   Fokus bukan pada grafik yang cantik, tapi pada pertanyaan: "Apa makna angka-angka ini?"

---

### Insight Awal

Beberapa temuan awal:

* Anime populer tidak selalu memiliki rating tertinggi

* Genre tertentu cenderung memiliki rata-rata skor lebih stabil

* Jumlah voter sangat memengaruhi persepsi kualitas

* Insight ini masih bisa berubah seiring pendalaman analisis.

---

## Modeling Summary

Dua pendekatan regresi digunakan:

* **Linear Regression**, metode statistik sederhana memodelkan hubungan garis lurus antar variabel.
* **Random Forest Regressor** algoritma ensemble canggih berbasis pohon keputusan yang menggabungkan banyak pohon untuk prediksi lebih akurat, tahan overfitting, dan mampu menangani pola non-linear kompleks, seringkali mengungguli Linear Regression pada data yang lebih rumit.

Setiap model dilatih menggunakan dua versi dataset:

* Dataset dengan outlier
* Dataset tanpa outlier

Evaluasi dilakukan menggunakan MAE, MSE, dan R² untuk memberikan gambaran performa yang komprehensif.

---

## Analisis

* Analisis  menunjukkan **hubungan linear yang lemah** antara fitur individual (seperti popularity atau members) dengan score anime.

* **Random Forest secara konsisten mengungguli Linear Regression** (R² ≈ 0.63 vs 0.25–0.32), mengindikasikan bahwa hubungan antar fitur dan score bersifat non-linear.

* Penghapusan outlier **tidak meningkatkan performa model**. Model terbaik justru mempertahankan nilai ekstrem, yang menunjukkan bahwa outlier merepresentasikan informasi valid, bukan noise.

* Anime dengan score tinggi tidak selalu populer, dan sebaliknya. **Popularitas tidak identik dengan kualitas**, sesuai dengan temuan EDA.

---
