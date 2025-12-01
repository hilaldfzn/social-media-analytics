# Analisis Sentimen Perbandingan Pendapat Publik: Man of Steel (2013) vs Superman (2025)

Implementasi sistem analisis sentimen komparatif untuk menganalisis persepsi publik terhadap dua era film Superman melalui komentar YouTube menggunakan VADER (Valence Aware Dictionary and sEntiment Reasoner).

## 📋 Deskripsi Proyek

Proyek ini merupakan kelanjutan dari Tugas Kelompok 2 yang berfokus pada analisis mendalam terhadap 24.000 komentar YouTube yang telah dikumpulkan. Sistem analisis dibangun untuk menjawab pertanyaan penelitian tentang perbedaan persepsi publik, dinamika temporal sentimen, faktor-faktor pendorong sentimen, dan korelasi engagement dengan polaritas sentimen.

**Fitur Utama:**

- **Dual-Strategy Preprocessing**: VADER Cleaning untuk sentiment analysis & Topic Cleaning untuk analisis topik
- **Rule-based Sentiment Analysis**: Menggunakan VADER untuk klasifikasi tiga kategori sentimen
- **Analisis Temporal**: Time series analysis untuk melihat evolusi sentimen
- **Topic Analysis**: N-Gram analysis (Bigrams), TF-IDF, dan Word Cloud
- **Comprehensive Visualizations**: Plot dengan Matplotlib & Seaborn

**Target Analisis:**

- 24.000 komentar YouTube (8 video)
- 2 Film: Man of Steel (2013) & Superman (2025)
- 2 Fase: Pre-Release & Post-Release
- 3 Kategori Sentimen: Positive, Neutral, Negative

## 🔬 Pertanyaan Penelitian

1. **RQ1**: Bagaimana perbedaan distribusi polaritas sentimen (Positif, Negatif, Netral) antara film Man of Steel (2013) dan Superman (2025)?
2. **RQ2**: Bagaimana dinamika temporal sentimen publik berevolusi sepanjang siklus rilis film, ditinjau dari pergeseran fase (Pre-Release vs Post-Release) serta tren stabilitasnya dari waktu ke waktu?
3. **RQ3**: Faktor atau topik apa (frasa kunci) yang paling dominan muncul dalam sentimen negatif dan positif pada masing-masing era?

## 🚀 Cara Menjalankan di Google Colab

### 1. Buka Google Colab

Kunjungi [Google Colab](https://colab.research.google.com/)

### 2. Upload Notebook

**Opsi A: Upload dari Local**

1. Klik **File** → **Upload notebook**
2. Pilih file `TugasKelompok3_MasihMikir.ipynb`
3. Tunggu hingga upload selesai

**Opsi B: Dari Google Drive**

1. Upload file `.ipynb` ke Google Drive
2. Di Google Colab, klik **File** → **Open notebook**
3. Pilih tab **Google Drive**
4. Pilih file notebook yang sudah diupload

### 3. Persiapan Dataset

Dataset sudah tersedia di Google Drive dengan **Folder ID**: `1oKHHzq_5KtycO0l04Y8LZacL6NaWABUF`

Notebook akan otomatis:

- Mengautentikasi Google Drive
- Mengunduh 8 file NDJSON (24.000 komentar)
- Memuat data ke dalam pandas DataFrame

**⚠️ PENTING**: Pastikan sudah login ke akun Google yang memiliki akses ke folder dataset.

### 4. Install Dependencies

Jalankan cell pertama untuk install library yang diperlukan:

```python
!pip install -U -q PyDrive
!pip install vaderSentiment wordcloud ndjson
!pip install nltk seaborn matplotlib scikit-learn
```

**Library yang sudah tersedia di Colab:**

- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- `nltk`
- `scipy`, `statsmodels`

### 5. Download NLTK Resources

Notebook akan otomatis mengunduh resource NLTK yang diperlukan:

```python
nltk.download('vader_lexicon')
nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('stopwords')
nltk.download('averaged_perceptron_tagger')
nltk.download('wordnet')
nltk.download('omw-1.4')
```

### 6. Jalankan Notebook

**Opsi A: Run All Cells (Recommended)**

1. Klik menu **Runtime** → **Run all**
2. Tunggu hingga semua cell selesai dieksekusi (~5-10 menit)
3. Scroll untuk melihat hasil analisis dan visualisasi

**Opsi B: Run Cell by Cell**

1. Klik cell pertama
2. Tekan `Shift + Enter` untuk execute
3. Lanjutkan ke cell berikutnya hingga selesai

## 🤝 Anggota Kelompok

**Nama Kelompok: Masih Mikir**

- Gyanamurti Adhikara Bano (2206082266)
- Joseph Bintang Ardhirespati (2206082966)
- Muhammad Hilal Darul Fauzan (2206830542)
- Theodore Kasyfillah (2206083136)
- Zuhdy Nadhif Ayyasy (2206081212)

**Mata Kuliah:** CSIE604284 - Analitika Media Sosial `<br>`
**Semester:** Gasal 2025/2026 `<br>`
**Fakultas Ilmu Komputer, Universitas Indonesia**

## 🎓 Referensi

- [Google Colab Documentation](https://colab.research.google.com/)
- [NDJSON Format Specification](http://ndjson.org/)
- [VADER Sentiment Analysis - Valence Aware Dictionary and sEntiment Reasoner](https://github.com/cjhutto/vaderSentiment)

Made with ❤️ by Kelompok Masih Mikir
