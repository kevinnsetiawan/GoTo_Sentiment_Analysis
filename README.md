# GoPay App Sentiment Analysis & Data Pipeline

## Overview
Project ini bertujuan untuk menganalisis sentimen pengguna aplikasi Gojek/GoPay guna mengidentifikasi isu teknis utama yang dikeluhkan pengguna. Project ini mencakup proses **Data Collection**, **Cleaning**, **Manual Labeling Validation**, dan **Visualization**.

## Methodology
1. **Data Collection:** Scraping 1.000 ulasan terbaru dari Google Play Store menggunakan Python.
2. **Data Cleaning:** Regex filtering, stopword removal, dan normalisasi teks bahasa Indonesia.
3. **Data Validation:** Melakukan validasi manual terhadap 10% sampel data untuk memastikan akurasi label sentimen (bintang vs konteks teks).
4. **Analysis:** Mengidentifikasi kata kunci dominan pada sentimen negatif.

## Key Findings
- 20% ulasan negatif mengandung kata "Topup" dan "Gagal".
- Ditemukan inkonsistensi user: memberi bintang 5 tetapi teks berisi keluhan. (Diselesaikan melalui proses validasi data).

## Tech Stack
- Python (Pandas, NumPy)
- Google Play Scraper
- Matplotlib & Seaborn
