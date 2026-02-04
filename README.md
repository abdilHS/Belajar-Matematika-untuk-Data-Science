
# Proyek Matematika untuk Data Science

Repositori ini berisi implementasi berbagai konsep matematika dan statistika yang krusial dalam bidang _Data Science_. Proyek ini dibagi menjadi tiga bagian utama yang mencakup pembuatan data sintetis hingga pengujian hipotesis tingkat lanjut.

## Daftar Isi

1.  Algoritma Naive Bayes & Distribusi Probabilitas
    
2.  A/B Testing: Sistem Rekomendasi (T-Test)
    
3.  A/B Testing: Software Development (Z-Test)
    
4.  Knowledge Check
    

----------

## 1. Algoritma Naive Bayes & Distribusi Probabilitas

Bagian ini fokus pada pemahaman dasar distribusi probabilitas dan penerapannya dalam klasifikasi.

-   **Pembangkitan Data**: Menggunakan teknik _Inverse Transform Sampling_ untuk menghasilkan data acak yang mengikuti distribusi _Uniform_, _Binomial_, dan _Gaussian_.
    
-   **Klasifikasi**: Implementasi algoritma _Naive Bayes_ dari nol untuk memprediksi jenis/ras burung berdasarkan karakteristik fisik yang dihasilkan secara sintetis.
    
-   **Visualisasi**: Menyertakan fungsi untuk memvisualisasikan PDF (_Probability Density Function_) dan PMF (_Probability Mass Function_) guna memahami karakteristik data.
    

## 2. A/B Testing: Sistem Rekomendasi (T-Test)

Studi kasus ini mensimulasikan efektivitas fitur rekomendasi artikel pada sebuah blog terhadap jumlah artikel yang dibaca oleh pengguna.

-   **Metodologi**: Menggunakan _Two-Tailed T-Test_ (Welch's T-Test) untuk membandingkan rata-rata dari dua kelompok yang tidak berpasangan.
    
-   **Analisis**: Perhitungan _Degrees of Freedom_ (DoF), _T-Statistic_, dan _P-Value_ untuk menentukan apakah perbedaan antara kelompok kontrol (_Origin_) dan varian signifikan secara statistik.
    

## 3. A/B Testing: Software Development (Z-Test)

Studi kasus ini menguji fitur baru pada aplikasi pendidikan untuk meningkatkan _conversion rate_ atau retensi pengguna.

-   **Metodologi**: Implementasi _Two-Proportion Z-Test_ untuk membandingkan proporsi keberhasilan antara dua kelompok besar.
    
-   **Ukuran Sampel**: Menghitung jumlah sampel minimal yang dibutuhkan berdasarkan _Statistical Power_ ($1-\beta$) dan tingkat signifikansi ($\alpha$) yang ditentukan.
    

## 4. Knowledge Check

Berisi lembar jawaban (`Answer Sheet`) yang menjelaskan alasan di balik pemilihan metode statistik tertentu, seperti:

-   Alasan penggunaan PMF pada distribusi diskrit.
    
-   Dasar pemilihan _T-Test_ vs _Z-Test_ dalam konteks ukuran data dan parameter yang diketahui.
    

----------

## Teknologi yang Digunakan

-   **Python** sebagai bahasa pemrograman utama.
    
-   **NumPy & Pandas** untuk manipulasi data.
    
-   **SciPy (stats)** untuk fungsi distribusi dan uji statistik.
    
-   **Matplotlib & Seaborn** untuk visualisasi data.
    

## Cara Penggunaan

Setiap bagian tersedia dalam format skrip Python (`.py`) dan Jupyter Notebook (`.ipynb`). Anda dapat menjalankan notebook untuk melihat langkah-langkah penjelasan secara detail atau menjalankan skrip untuk hasil eksekusi langsung.
