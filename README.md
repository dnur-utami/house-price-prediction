# 🏡 Prediksi Harga Rumah dengan Machine Learning

Aplikasi berbasis **Streamlit** untuk memprediksi harga rumah berdasarkan karakteristik properti seperti jumlah kamar, luas tanah, luas bangunan, lokasi kota, dan jenis furnishing. Model machine learning dimuat dari file `.pkl` dan mendukung input adaptif (raw maupun one-hot encoded).

## 📌 Fitur
- Prediksi harga rumah secara interaktif
- Input properti melalui sidebar
- Mendukung berbagai kota di Jabodetabek
- Mendukung kategori furnishing rumah
- Sistem input adaptif:
  - **Raw Input** (`city`, `furnishing`)
  - **One-Hot Encoding Input**
- Deteksi otomatis format fitur model
- Interface sederhana menggunakan **Streamlit**

## 🧠 Parameter Prediksi
Pengguna dapat memasukkan informasi berikut:
- Jumlah kamar tidur
- Jumlah kamar mandi
- Luas tanah (m²)
- Luas bangunan (m²)
- Jumlah lantai
- Kota lokasi properti
- Jenis furnishing

### Kota yang Didukung
- Bekasi
- Bogor
- Depok
- Jakarta Barat
- Jakarta Pusat
- Jakarta Selatan
- Jakarta Timur
- Jakarta Utara
- Tangerang

### Kategori Furnishing
- Baru
- Furnished
- Semi Furnished
- Unfurnished

## 🛠️ Teknologi yang Digunakan
- **Python**
- **Streamlit**
- **Pandas**
- **NumPy**
- **Pickle**
- **Scikit-Learn** (untuk model machine learning)

## 📂 Struktur Project
```bash
├── prediksiapp.py      # Aplikasi utama Streamlit
├── full_model.pkl      # Model machine learning tersimpan
├── requirements.txt    # Dependencies project
└── README.md
