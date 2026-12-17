# Analisis Sentimen Ulasan Gojek

## Overview

Proyek ini adalah proyek machine learning untuk mengklasifikasikan ulasan pengguna aplikasi Gojek ke dalam dua kategori sentimen, yaitu positif dan negatif. Proyek ini dibuat sebagai pembelajaran penerapan dasar Natural Language Processing (NLP) dan klasifikasi teks menggunakan Python.

## Dataset

- **Sumber:** [Gojek App Reviews Bahasa Indonesia](https://www.kaggle.com/datasets/ucupsedaya/gojek-app-reviews-bahasa-indonesia)
- **Jumlah data awal:** 225.002 ulasan
- **Fitur teks:** `content`
- **Label awal:** `score`

Ulasan dengan rating 4 atau 5 dikategorikan positif, rating 1 atau 2 dikategorikan negatif, sedangkan rating 3 dikategorikan netral dan dikeluarkan dari proses klasifikasi.

## Tahapan Proyek

1. **Data preparation:** Memuat dataset, menghapus kolom yang tidak digunakan, dan menangani nilai kosong.
2. **Labeling:** Mengubah rating menjadi kategori sentimen.
3. **Text preprocessing:** Mengubah teks menjadi huruf kecil, menghapus karakter nonalfabet, dan menghapus stopwords.
4. **Feature extraction:** Mengubah teks menjadi representasi numerik menggunakan TF-IDF.
5. **Model training:** Melatih model klasifikasi menggunakan Random Forest.
6. **Evaluation:** Mengevaluasi model menggunakan accuracy, precision, recall, F1-score, dan confusion matrix.
7. **Visualization:** Menampilkan distribusi sentimen, frekuensi kata, dan word cloud.

## Model dan Hasil Evaluasi

**Algoritma:** Random Forest Classifier

**Konfigurasi:** `n_estimators=100`, `random_state=1`

| Metrik            |  Hasil |
| ----------------- | -----: |
| Accuracy          | 90,94% |
| Macro F1-score    |   0,88 |
| Weighted F1-score |   0,91 |

### Classification Report

| Kelas   | Precision | Recall | F1-score |
| ------- | --------: | -----: | -------: |
| Negatif |      0,80 |   0,86 |     0,83 |
| Positif |      0,95 |   0,93 |     0,94 |

## Teknologi

- Python
- Pandas
- Scikit-learn
- NLTK
- Matplotlib
- WordCloud
- Google Colab

## Tujuan Pembelajaran

Proyek ini merupakan latihan penerapan alur dasar machine learning untuk klasifikasi teks, mulai dari pengolahan data hingga evaluasi model.
