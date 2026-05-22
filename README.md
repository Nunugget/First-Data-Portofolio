# 💧 Water Quality & Potability Analysis

## 📌 Deskripsi Proyek
Proyek ini bertujuan untuk menganalisis parameter kualitas air (seperti pH, Turbidity, Sulfate, dll) untuk memprediksi apakah sebuah sumber air layak minum (Potable) atau tidak. Analisis ini menggunakan pendekatan Data Science yang digabungkan dengan **standar kelayakan air WHO (World Health Organization)**.

## 🛠️ Tools yang Digunakan
* **Bahasa Pemrograman:** Python
* **Library Data Cleaning:** Pandas
* **Library Visualisasi:** Matplotlib, Seaborn
* **Dataset:** Kaggle (Water Quality)

## 📊 Wawasan Bisnis (Key Insights)
Dari proses *Exploratory Data Analysis (EDA)* yang dilakukan terhadap 3.276 sampel air, ditemukan beberapa fakta krusial:
1. **Tingkat Bahaya Tinggi:** Lebih dari separuh sumber air yang diuji **(61%) terbukti TIDAK AMAN** untuk diminum. 
2. **pH Bukan Jaminan Utama:** Berdasarkan visualisasi rentang pH (standar aman WHO: 6.5 - 8.5), mayoritas air yang *kotor/tidak layak* ternyata juga memiliki pH yang terlihat "normal" dan berada di dalam batas aman WHO. 
3. **Kesimpulan:** Pengujian pH saja tidak cukup untuk menentukan kelayakan air minum. Diperlukan pengujian parameter kimia yang lebih menyeluruh (seperti *Sulfate* dan Kekeruhan).

## 📂 File Proyek
* `water_quality.csv` : Dataset mentah hasil pengujian laboratorium.
* `01_water_analysis.ipynb` : Kode sumber yang berisi proses Data Cleaning, Imputasi Data Kosong (Sensor Error), dan Visualisasi Matplotlib.
