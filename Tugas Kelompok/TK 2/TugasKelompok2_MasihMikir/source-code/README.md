# Implementasi Sistem Pengumpulan Data - Analisis Sentimen Man of Steel vs Superman (2025)

Sistem pengumpulan data otomatis dari YouTube untuk analisis sentimen perbandingan pendapat publik terhadap film Man of Steel (2013) dan Superman (2025).

## 📋 Deskripsi Proyek

Sistem ini dirancang untuk mengumpulkan dan memproses komentar YouTube dari 8 video terkait film Man of Steel (2013) dan Superman (2025). Data yang dikumpulkan akan digunakan untuk analisis sentimen komparatif antara kedua film.

**Implementasi Utama:**

- Pengumpulan data otomatis menggunakan YouTube Data API v3
- Dual-period filtering khusus untuk video Man of Steel
- Preprocessing otomatis (emoji removal, URL replacement, deduplication)
- Export ke format NDJSON untuk efisiensi storage
- Visualisasi Exploratory Data Analysis (EDA)

**Target Data:**

- 8 video (4 Man of Steel + 4 Superman)
- 3.000 komentar per video
- Total: 24.000 komentar

## 🚀 Cara Menjalankan di Google Colab

### 1. Buka Google Colab

Kunjungi [Google Colab](https://colab.research.google.com/)

### 2. Upload Notebook

**Opsi A: Upload dari Local**

1. Klik **File** → **Upload notebook**
2. Pilih file `TugasKelompok2_MasihMikir.ipynb` dari folder `source-code/`
3. Tunggu hingga upload selesai

**Opsi B: Dari Google Drive**

1. Upload file `.ipynb` ke Google Drive
2. Di Google Colab, klik **File** → **Open notebook**
3. Pilih tab **Google Drive**
4. Pilih file notebook yang sudah diupload

### 3. Dapatkan YouTube API Key

1. Buka [Google Cloud Console](https://console.cloud.google.com/)
2. Buat project baru atau pilih project yang sudah ada
3. Aktifkan **YouTube Data API v3**:
   - Navigation Menu → APIs & Services → Library
   - Cari "YouTube Data API v3"
   - Klik **Enable**
4. Buat API Key:
   - APIs & Services → Credentials
   - Click **Create Credentials** → API Key
   - Copy API Key yang dihasilkan

### 4. Update API Key di Notebook

Cari cell dengan konfigurasi API dan ganti dengan API key Anda:

```python
# Ganti dengan API key Anda sendiri
developer_key = "YOUR_YOUTUBE_API_KEY_HERE"
```

**⚠️ PENTING:**

- Jangan share API key secara publik
- Hapus API key sebelum share notebook

### 5. Install Dependencies

Google Colab sudah memiliki sebagian besar library yang dibutuhkan. Jalankan cell berikut untuk install library tambahan:

```python
!pip install ndjson emoji
```

Library yang sudah tersedia di Colab:

- `google-api-python-client`
- `pandas`
- `numpy`
- `matplotlib`

### 6. Jalankan Notebook

**Opsi A: Run All Cells**

1. Klik menu **Runtime** → **Run all**
2. Tunggu hingga semua cell selesai dieksekusi

**Opsi B: Run Cell by Cell**

1. Klik cell pertama
2. Tekan `Shift + Enter` untuk execute
3. Lanjutkan ke cell berikutnya hingga selesai

### 7. Download Hasil Data

Setelah semua cell selesai dijalankan, download data hasil pengumpulan.

**Download semua file:**

```python
# Jalankan cell ini di notebook
from google.colab import files
import os

# Compress folder sample-data
!zip -r sample-data.zip sample-data/

# Download
files.download('sample-data.zip')
```

**Download file individual:**

```python
# Download satu file
files.download('sample-data/ManOfSteel-PreRelease-1.ndjson')
```

## 📊 Output Data

### Format File: NDJSON (Newline Delimited JSON)

Setiap file berisi 3.000 baris (komentar), dengan struktur:

```json
{"author": "@username", "text": "This movie is amazing!", "likeCount": 1438, "publishedAt": "2024-12-19T14:30:25+00:00", "period": "Period-2"}
```

**Field Explanation:**

- `author`: Username pemberi komentar
- `text`: Teks komentar yang sudah dibersihkan
- `likeCount`: Jumlah likes
- `publishedAt`: Timestamp komentar
- `period`: (Khusus Man of Steel) "Period-1" atau "Period-2"

### File Output

```
sample-data/
├── ManOfSteel-PreRelease-1.ndjson      (3.000 komentar)
├── ManOfSteel-PreRelease-2.ndjson      (3.000 komentar)
├── ManOfSteel-PostRelease-1.ndjson     (3.000 komentar)
├── ManOfSteel-PostRelease-2.ndjson     (3.000 komentar)
├── Superman-PreRelease-1.ndjson        (3.000 komentar)
├── Superman-PreRelease-2.ndjson        (3.000 komentar)
├── Superman-PostRelease-1.ndjson       (3.000 komentar)
└── Superman-PostRelease-2.ndjson       (3.000 komentar)
```

**Total: 24.000 komentar**

## 🐛 Troubleshooting

### Error: "Quota Exceeded"

**Solusi:**

- Tunggu hingga quota reset (biasanya 00:00 Pacific Time / 14:00 WIB)
- Gunakan API key lain
- YouTube Data API v3 memiliki limit 10.000 units/day

### Error: "ModuleNotFoundError: No module named 'ndjson'"

**Solusi:**

```python
!pip install ndjson emoji
```

### Runtime Disconnected

**Solusi:**

- Google Colab memiliki timeout jika tidak ada aktivitas
- Klik **Runtime** → **Run all** lagi untuk melanjutkan
- Sistem akan skip video yang sudah selesai diproses

## 🤝 Anggota Kelompok

**Nama Kelompok: Masih Mikir**

- Gyanamurti Adhikara Bano (2206082266)
- Joseph Bintang Ardhirespati (2206082966)
- Muhammad Hilal Darul Fauzan (2206830542)
- Theodore Kasyfillah (2206083136)
- Zuhdy Nadhif Ayyasy (2206081212)

**Mata Kuliah:** CSIE604284 - Analitika Media Sosial <br>
**Semester:** Gasal 2025/2026 <br>
**Fakultas Ilmu Komputer, Universitas Indonesia**

## 🎓 Referensi

- [YouTube Data API v3 Documentation](https://developers.google.com/youtube/v3)
- [Google Colab Documentation](https://colab.research.google.com/)
- [NDJSON Format Specification](http://ndjson.org/)

Made with ❤️ by Kelompok Masih Mikir