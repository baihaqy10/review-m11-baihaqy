# Review Paper dan GitHub: Identifikasi Sistem Layanan Bermasalah dengan analisis Log

> **Catatan:** -

* **Nama:** Fatkhullah Baihaqy
* **NPM:** 1052600015
* **Mata kuliah:** Implementasi AI - Pertemuan 11

---

## 1. Permasalahan
Sistem layanan yang bermasalah dapat memengaruhi operasional bisnis bahkan dapat menimbulkan kan kerugian yang besar. Namun untuk mengidentifikasi engineer perlu membaca log sistem yang besar dan memiliki ribuan atau jutaan event per satu waktu tertentu sehingga memakan banyak waktu dan tenaga. Pada paper ini penulis ingin membuat model yang dapat menganalisis log sehingga dapat mengidentifikasi kesehatan sistem dengan cepat dan tepat.

**Jenis data:** Text

## 2. Referensi

| Komponen | Keterangan |
| :--- | :--- |
| **Judul paper** | Identifying Impactful Service System Problems via Log Analysis |
| **Penulis & tahun** | Shilin He, Qingwei Lin, Jian-Guang Lou, Hongyu Zhang, Michael R. Lyu, Dongmei Zhang (2018) |
| **Jurnal / konferensi** | ESEC/FSE (2018) |
| **DOI / link paper** | https://dl.acm.org/doi/10.1145/3236024.3236083 |
| **Repositori GitHub** | https://github.com/logpai/Log3C |

## 3. Metode
Paper ini memakai metode Log3C untuk mengidentifikasi masalah sistem layanan yang berdampak dengan mengekstraksi tipe event dan menyusun urutan log per ID tugas, mengubah urutan tersebut menjadi vektor berbobot berdasarkan kelangkaan (IDF + sigmoid) dan pengaruhnya terhadap KPI (Key Performance Indicators), mengelompokkannya secara cepat menggunakan cascading clustering berbasis HAC (Hierarchical Agglomerative Clustering dengan proses sampling, clustering, dan matching), lalu memvalidasi hubungan ukuran klaster terhadap perubahan KPI lewat multivariate linear regression dan uji statistik $t$ agar hanya masalah riil yang merugikan layanan yang terdeteksi.

## 4. Alur Proses
1. **Data:** 
- Ril log pada suatu sistem layanan daring yang berskala besar yang memuat informasi waktu, ID/Tugas, serta status.
- KPI metric availibility layanan pada interval waktu yang sama dengan log yang menjadi acuan untuk menilai pola log yang berdampak pada sistem layanan.
2. **Pra-pemrosesan:** 
- Log parsing pembersihan pada nilai dinamis yang seling berubah seperti IP, URL, Timestamp. Lalu message pada log dikelompokkan menjadi tipe log event. 
- Pembentukan log sequence untuk pembentukan log dalam rentang waktu yang sama dan memiliki ID tugas yang sama dirangkai menjadi urutan event.
- Deduplikasi berulang: Event yang muncul berulang secara berdekatan diringkas agar pola retry atau loop tidak menggelembungkan panjang urutan.
- Vektorisasi urutan: Tiap log sequence diubah menjadi vektor berbobot per tipe event dengan memadukan bobot kelangkaan (IDF + fungsi sigmoid) dan bobot pengaruh event terhadap KPI (dari model regresi frekuensi event per interval waktu terhadap nilai KPI).
3. **Pemodelan:** 
- Klasterisasi bertingkat (cascading clustering): Vektor log sequence pada tiap interval waktu dikelompokkan menggunakan HAC (Hierarchical Agglomerative Clustering) dengan jarak Euclidean melalui siklus iteratif sampling → clustering → matching hingga konvergen, sehingga lebih cepat pada volume data besar.
- Analisis korelasi KPI: Perubahan ukuran tiap klaster antar-interval waktu dipetakan ke perubahan nilai KPI menggunakan multivariate linear regression, lalu diuji signifikansinya dengan uji statistik $t$. Klaster yang berkorelasi kuat dengan penurunan KPI ditetapkan sebagai masalah berdampak (impactful problems), sementara perilaku langka tak berbahaya tersaring.
4. **Evaluasi:** 
- Dataset & skenario: Diuji pada data log dan KPI riil dari sistem layanan daring berskala besar serta penerapan operasional di Microsoft.
- Metrik akurasi & kualitas klaster: Precision, Recall, dan F1-Measure untuk mengukur ketepatan deteksi masalah sistem yang berdampak.
Normalized Mutual Information (NMI) untuk menilai kesesuaian hasil pengelompokan masalah terhadap label/insiden acuan.
- Perbandingan baseline & efisiensi: Dibandingkan dengan pendekatan pembanding (seperti klasterisasi standar tanpa cascading / Log3C-SC) serta diukur waktu eksekusi dan skalabilitasnya terhadap ukuran data log.

## 5. Kelebihan
* Akurasi sangat tinggi pada data uji (99,35%).
* Dataset besar dan terbuka, sehingga penelitian bisa diulang orang lain.
* Pendekatannya membuka jalan untuk diagnosis penyakit tanaman lewat ponsel.

## 6. Keterbatasan
* Foto diambil di laboratorium dengan latar belakang seragam.
* Saat diuji dengan foto dari kondisi nyata, akurasi turun menjadi sekitar 31,4%.
* Perlu data yang lebih beragam agar bisa dipakai langsung di lapangan.

## 7. Insight
Model yang sangat akurat di laboratorium belum tentu bagus di dunia nyata. Untuk *mini project*, saya perlu memastikan data latih mirip dengan kondisi saat model dipakai, misalnya menambah foto daun yang diambil langsung di kebun dengan pencahayaan dan latar belakang yang berbeda-beda.

## 8. Uji Coba di Google Colab
**Notebook yang dicoba:** (contoh) notebook klasifikasi PlantVillage dengan CNN di Google Colab.

*(Di sini mahasiswa menempelkan screenshot hasil, misalnya grafik akurasi atau contoh prediksi.)*

**Contoh jika error:**
Muncul `ModuleNotFoundError: No module named 'tensorflow_datasets'`. Saya menambahkan sel `pip install tensorflow-datasets`, lalu menjalankan ulang notebook dari atas. Setelah itu notebook berjalan.

## 9. Sumber
1. Mohanty, S. P., Hughes, D. P., & Salathé, M. (2016). Using Deep Learning for Image-Based Plant Disease Detection. *Frontiers in Plant Science*, 7, 1419. https://doi.org/10.3389/fpls.2016.01419
2. Repositori PlantVillage Dataset: https://github.com/spMohanty/PlantVillage-Dataset
