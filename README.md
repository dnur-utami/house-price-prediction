# 🏡 Prediksi Harga Rumah di Jabodetabek Menggunakan Model _Machine Learning_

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

## Variabel yang Digunakan
- `bedrooms` : jumlah kamar tidur
- `bathrooms` : jumlah kamar mandi
- `land_size_m2` : luas tanah (m²)
- `building_size_m2` : luas bangunan (m²)
- `floors` : jumlah lantai
- `city` : lokasi kota properti
- `furnishing` : kategori furnishing rumah
- `price` : harga rumah (target prediksi)

## Kategori Furnishing
- Baru
- Furnished
- Semi Furnished
- Unfurnished
  
## Kota yang Didukung
- Bekasi
- Bogor
- Depok
- Jakarta Barat
- Jakarta Pusat
- Jakarta Selatan
- Jakarta Timur
- Jakarta Utara
- Tangerang

## 🛠️ Teknologi yang Digunakan
- **Python**
- **Streamlit**
- **Pandas**
- **NumPy**
- **Pickle**
- **Scikit-Learn** (untuk model machine learning)
