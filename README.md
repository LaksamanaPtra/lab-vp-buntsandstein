# Lab Vp Buntsandstein

Laboratorium fisika batuan virtual untuk menguji model kecepatan gelombang P (Vp) terhadap porositas pada 133 sampel batupasir Buntsandstein, Soultz-sous-Forêts (Prancis).

Kelompok 3 · Fisika Batuan · Teknik Geofisika ITS · 2026

## Isi
- Uji model: Wyllie, Gardner, Han, dan Eberhart-Phillips
- Analisis kelompok, tekanan setara, mekanisme pori
- Sumur EPS-1, lab ultrasonik, uji ketidakpastian Monte Carlo
- Glosarium dan daftar rujukan

## Cara menjalankan
Buka `index.html` di peramban modern. Tidak perlu instalasi atau proses build.
Koneksi internet diperlukan untuk memuat MathJax 3.2.2 (jsDelivr) dan fon Overpass (Google Fonts).

## Data
Data sampel: Heap, M. J., dkk. (2017). *Geothermal Energy, 5*, 26.
https://doi.org/10.1186/s40517-017-0085-9 (lisensi CC BY 4.0).
Data tertanam di dalam `index.html`. Rujukan lengkap tercantum di bagian bawah halaman.

## Lab 3D · v8
Buka [eksperimen terpadu](https://laksamanaptra.github.io/lab-vp-buntsandstein/#studio) atau langkah 8 tur. Pilih 347-1 (tegak), Han, tanpa zona lambat. Kirim pulsa pada 40 lalu 5 MPa. Bandingkan selisih waktu puncak R1 dan R2 dengan bias kelompok.

Inti 3D bersifat ilustratif. Ruang triaksial menggunakan pembebanan hidrostatik dengan Pd = Pc − Pp. Di bawah 5 MPa, Han merupakan ekstrapolasi. Medan akustik 2D menggunakan Vp masukan dan tidak memvalidasi model secara independen. Metode tersedia di bawah eksperimen. Versi HTML mandiri dapat dibuka secara lokal dengan font dan persamaan cadangan.

## Versi website
- [v2.0](https://github.com/LaksamanaPtra/lab-vp-buntsandstein/releases/tag/v2.0) · Lab 3D, ruang tekanan, propagasi akustik 2D dan integrasi tur.
- [v1.0](https://github.com/LaksamanaPtra/lab-vp-buntsandstein/releases/tag/v1.0) · Website pertama.

Nomor versi web terpisah dari nomor berkas simulator internal. Setiap pembaruan publik memiliki tag dan catatan rilis. Gunakan v2.0.1 untuk perbaikan kecil, v2.1 untuk fitur tambahan, atau v3.0 untuk perubahan besar.

### [v2.1](https://github.com/LaksamanaPtra/lab-vp-buntsandstein/releases/tag/v2.1) · Tema dan audit ilmiah
Sembilan ruang memakai tema gelap yang sama. Kurva Han berwarna oranye dan Eberhart-Phillips ungu. Penjelasan membedakan RMSE pada data pelatihan, skema rekahan, batas inversi, serta median paper dan simulator. Log EPS-1 dapat digeser pada layar sempit. Data dan koefisien tidak berubah.

### [v2.2](https://github.com/LaksamanaPtra/lab-vp-buntsandstein/releases/tag/v2.2) · Workbook v9 dan paper v10
Data dan koefisien Han diperbarui. Menu Uji model memuat tabel acuan tetap. Inversi menggunakan kisi logaritmik Excel dengan 600 titik dan ekspor CSV. Monte Carlo menampilkan persentil inklusif dan hitungan gabungan. Log EPS-1 memisahkan prediksi artikel dari skenario berbasis pengukuran. Pembacaan G53 sementara 3,96 km/s dengan alternatif 3,98 km/s.
