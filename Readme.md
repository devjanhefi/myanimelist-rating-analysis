# MyAnimeList Rating Analysis

## Project Overview

Proyek ini bertujuan untuk menganalisis faktor-faktor yang berkaitan dengan **rating anime (Score)** pada platform MyAnimeList menggunakan pendekatan **data analysis dan machine learning**.

Analisis dilakukan untuk menjawab pertanyaan utama:

* Apakah popularitas berbanding lurus dengan kualitas anime?
* Faktor apa saja yang paling berkontribusi terhadap score anime?
* Apakah model non-linear memberikan performa yang lebih baik dibandingkan model linear?

Dataset yang digunakan merupakan dataset publik MyAnimeList yang mencakup informasi skor, popularitas, engagement pengguna, serta atribut kategori anime.

---

## Analysis Pipeline

Proyek ini mengikuti alur analisis data yang sistematis sebagai berikut:

1. Data Loading & Inspection
2. Data Cleaning & Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Regression Modeling

   * Linear Regression (baseline)
   * Random Forest Regressor
6. Model Evaluation & Comparison
7. Feature Importance Analysis
8. Key Findings & Conclusion

Pipeline ini dirancang untuk memastikan setiap keputusan analisis memiliki dasar eksplorasi dan evaluasi yang jelas.

---

## Modeling Summary

Dua pendekatan regresi digunakan:

* **Linear Regression** sebagai model baseline untuk menguji asumsi hubungan linear.
* **Random Forest Regressor** untuk menangkap hubungan non-linear dan interaksi antar fitur.

Setiap model dilatih menggunakan dua versi dataset:

* Dataset dengan outlier
* Dataset tanpa outlier

Evaluasi dilakukan menggunakan MAE, MSE, dan R² untuk memberikan gambaran performa yang komprehensif.

---

## Key Findings & Conclusion

* Analisis eksploratif menunjukkan **hubungan linear yang lemah** antara fitur individual (seperti popularity atau members) dengan score anime.

* **Random Forest secara konsisten mengungguli Linear Regression** (R² ≈ 0.63 vs 0.25–0.32), mengindikasikan bahwa hubungan antar fitur dan score bersifat non-linear.

* **Engagement-related features** seperti *Favorites, Members,* dan *Popularity* mendominasi feature importance. Fitur-fitur ini berperan sebagai **proxy apresiasi pengguna**, bukan indikator kualitas secara langsung.

* Penghapusan outlier **tidak meningkatkan performa model**. Model terbaik justru mempertahankan nilai ekstrem, yang menunjukkan bahwa outlier merepresentasikan informasi valid, bukan noise.

* Anime dengan score tinggi tidak selalu populer, dan sebaliknya. **Popularitas tidak identik dengan kualitas**, sesuai dengan temuan EDA.

* Secara keseluruhan, **model ensemble non-linear lebih cocok** untuk memprediksi rating anime dibandingkan pendekatan linear sederhana pada dataset ini.

---

## Notes

Proyek ini disusun sebagai bagian dari portofolio analisis data dan machine learning. Fokus utama bukan pada deployment model, melainkan pada **proses analisis, interpretasi, dan pengambilan insight berbasis data**.
