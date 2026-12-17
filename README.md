# Review Paper dan GitHub: Identifikasi Sistem Layanan Bermasalah dengan analisis Log

> **Catatan:** -

* **Nama:** Fatkhullah Baihaqy
* **NPM:** 1052600015
* **Mata kuliah:** Implementasi AI - Pertemuan 11

---

## 1. Permasalahan
Sistem layanan yang bermasalah dapat memengaruhi operasional bisnis, bahkan dapat menimbulkan kerugian yang besar. Namun, untuk mengidentifikasi engineer perlu membaca log sistem yang besar dan memiliki ribuan atau jutaan event pada waktu tertentu, sehingga memakan banyak waktu dan tenaga. Pada paper ini, penulis ingin membuat model yang dapat menganalisis log sehingga dapat mengidentifikasi kesehatan sistem dengan cepat dan tepat.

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
- KPI metric availability layanan pada interval waktu yang sama dengan log yang menjadi acuan untuk menilai pola log yang berdampak pada sistem layanan.
2. **Pra-pemrosesan:** 
- Log parsing pembersihan pada nilai dinamis yang selalu berubah seperti IP, URL, timestamp. Lalu, message pada log dikelompokkan menjadi tipe log event. 
- Pembentukan log sequence untuk pembentukan log dalam rentang waktu yang sama dan memiliki ID tugas yang sama dirangkai menjadi urutan event.
- Deduplikasi berulang: Event yang muncul berulang secara berdekatan diringkas agar pola retry atau loop tidak menggelembungkan panjang urutan.
- Vektorisasi urutan: Tiap log sequence diubah menjadi vektor berbobot per tipe event dengan memadukan bobot kelangkaan (IDF + fungsi sigmoid) dan bobot pengaruh event terhadap KPI (dari model regresi frekuensi event per interval waktu terhadap nilai KPI).
3. **Pemodelan:** 
- Klasterisasi bertingkat (cascading clustering): Vektor log sequence pada tiap interval waktu dikelompokkan menggunakan HAC (Hierarchical Agglomerative Clustering) dengan jarak Euclidean melalui siklus iteratif sampling → clustering → matching hingga konvergen, sehingga lebih cepat pada volume data besar.
- Analisis korelasi KPI: Perubahan ukuran tiap klaster antar-interval waktu dipetakan ke perubahan nilai KPI menggunakan multivariate linear regression, lalu diuji signifikansinya dengan uji statistik $t$. Klaster yang berkorelasi kuat dengan penurunan KPI ditetapkan sebagai masalah berdampak (impactful problems), sementara perilaku langka tak berbahaya tersaring.
4. **Evaluasi:** 
- Dataset & skenario: Diuji pada data log dan KPI riil dari sistem layanan daring berskala besar serta penerapan operasional di Microsoft.
- Metrik akurasi & kualitas klaster: Precision, Recall, dan F1-Measure untuk mengukur ketepatan deteksi masalah sistem yang berdampak.
Normalized Mutual Information (NMI) digunakan untuk menilai kesesuaian hasil pengelompokan masalah terhadap label/insiden acuan.
- Perbandingan baseline & efisiensi: Dibandingkan dengan pendekatan pembanding (seperti klasterisasi standar tanpa cascading/Log3C-SC) serta diukur waktu eksekusi dan skalabilitasnya terhadap ukuran data log.

## 5. Kelebihan
* Memisahkan masalah berdampak dari anomali tak berbahaya.
* Skalabilitas tinggi lewat cascading clustering.
* Ringan dan tanpa ketergantungan pada deep learning.
* Menangkap konteks alur eksekusi (log sequence).

## 6. Keterbatasan
* Bergantung pada metrik KPI eksternal.
* Mengasumsikan pengelompokan sekuens yang jelas.

## 7. Insight
Korelasi dengan KPI mengarah ke "Dampak Nyata": Pola log yang aneh secara statistik tidak selalu berdampak pada layanan. Dengan mengaitkan cluster sekuens log terhadap KPI per interval waktu, Log3C memberi insight pola log mana yang paling sering muncul bersamaan dengan memburuknya metrik sistem—sehingga tim ops/analis bisa memprioritaskan investigasi pada masalah yang berdampak.

## 8. Uji Coba di Google Colab
**Notebook yang dicoba:** log3c pada log Linux dengan 2k baris di Google Colab.

![Placeholder](colab1.png)
![Placeholder](colab2.png)

**Contoh jika error:**
Muncul `ModuleNotFoundError: No module named 'tensorflow_datasets'`. Saya menambahkan sel `pip install tensorflow-datasets`, lalu menjalankan ulang notebook dari atas. Setelah itu, notebook berjalan.

## 9. Sumber
1. Shilin He, Qingwei Lin, Jian-Guang Lou, Hongyu Zhang, Michael R. Lyu, & Dongmei Zhang. (2018). Identifying Impactful Service System Problems via Log Analysis. https://doi.org/10.3389/fpls.2016.01419
2. Repositori log3c : https://github.com/logpai/Log3C/
3. Dataset : https://www.kaggle.com/datasets/ggsri123/linux-logs
