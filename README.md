# Scale-Invariant Feature Transform (SIFT)

Repositori ini berisi implementasi algoritma **Scale-Invariant Feature Transform (SIFT)** sebagai bagian dari tugas mata kuliah **Visi Komputer**. Proyek ini bertujuan untuk memahami konsep dasar serta tahapan utama algoritma SIFT melalui implementasi langsung dan visualisasi hasil.
Algoritma SIFT digunakan untuk mendeteksi dan mendeskripsikan fitur lokal pada citra yang bersifat invarian terhadap perubahan skala dan rotasi, sehingga banyak digunakan pada berbagai aplikasi visi komputer.

---

## Deskripsi Proyek

Proyek ini mencakup beberapa tahapan utama dalam algoritma SIFT, mulai dari pembentukan *scale-space*, deteksi keypoint, ekstraksi deskriptor, hingga penerapannya pada pencocokan fitur dan pembuatan panorama sederhana (*image stitching*).
Setiap tahap disertai dengan visualisasi hasil untuk membantu pemahaman terhadap mekanisme kerja algoritma.

---

## Struktur Direktori

Struktur folder dalam repositori ini disusun sebagai berikut:
```
SIFT/
├── code/
│ └── Kode program Python untuk seluruh proses SIFT
│
├── images/
│ └── Citra input yang digunakan dalam eksperimen
│
├── results/
│ └── Hasil visualisasi (keypoint, feature matching, panorama)
│
├── laporan.pdf
│ └── Laporan akhir proyek menggunakan format IEEE
│
└── README.md
└── Dokumentasi proyek
```

---

## Tahapan Implementasi

Proyek ini terdiri dari empat bagian utama:

### A. Visualisasi Keypoint
Menampilkan keypoint hasil deteksi SIFT dalam bentuk lingkaran (skala) dan panah (orientasi).

### B. Analisis Scale-Space dan Difference of Gaussian (DoG)
Menganalisis pembentukan ruang skala menggunakan Gaussian blur serta Difference of Gaussian sebagai dasar deteksi fitur yang stabil.

### C. Feature Matching
Melakukan pencocokan fitur antar dua citra menggunakan **Brute-Force Matcher** dengan norma L2 dan penyaringan menggunakan **Lowe’s Ratio Test**.

### D. Panorama Sederhana
Menyusun panorama citra menggunakan estimasi matriks **Homografi** berbasis **RANSAC** dan transformasi perspektif.

---

## Kebutuhan Sistem

Proyek ini dikembangkan menggunakan **Python** dengan beberapa pustaka berikut:

- `opencv-python`
- `numpy`
- `matplotlib`

Instalasi dependensi dapat dilakukan dengan perintah:

```bash
pip install -r requirements.txt

