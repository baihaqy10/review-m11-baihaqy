Review Paper dan GitHub: Deteksi Penyakit Tanaman dari
Foto Daun
Catatan: ini hanya contoh. Topik PlantVillage sudah dibahas di materi, jadi jangan dipakai untuk tugas
Anda. Pilih permasalahan dan referensi Anda sendiri.
Nama: Fatkhullah Baihaqy
NPM: 1052600015
Mata kuliah: Implementasi AI – Pertemuan 11
1. Permasalahan
Penyakit tanaman dapat menurunkan hasil panen petani, tetapi tidak semua petani punya akses ke ahli
penyakit tanaman untuk memeriksa daun yang sakit. Jika penyakit bisa dikenali otomatis dari foto daun
menggunakan ponsel, petani bisa mengambil tindakan lebih cepat.
Jenis data: gambar
2. Referensi
Judul paper Using Deep Learning for Image-Based Plant Disease Detection
Penulis & tahun Sharada P. Mohanty, David P. Hughes, Marcel Salathé (2016)
Jurnal / konferensi Frontiers in Plant Science, Vol. 7, Artikel 1419
DOI / link paper https://doi.org/10.3389/fpls.2016.01419
Repositori GitHub https://github.com/spMohanty/PlantVillage-Dataset
3. Metode
Paper ini memakai Deep Learning, yaitu Convolutional Neural Network (CNN) dengan dua arsitektur:
AlexNet dan GoogLeNet. CNN dipilih karena mampu mempelajari ciri-ciri gambar (warna, bercak, tekstur
daun) secara otomatis, tanpa harus ditentukan manual seperti pada Machine Learning klasik.
4. Alur Proses
1 Data: dataset PlantVillage berisi 54.306 foto daun dari 14 jenis tanaman dan 26 penyakit (plus daun
sehat).
2 Pra-pemrosesan: gambar disiapkan dalam tiga versi, yaitu berwarna, grayscale, dan tersegmentasi
(latar belakang dihilangkan).
3 Pemodelan: CNN AlexNet dan GoogLeNet dilatih untuk mengklasifikasikan pasangan
tanaman–penyakit.
4 Evaluasi: model diuji dengan data uji terpisah. Akurasi terbaik mencapai 99,35%.
5. Kelebihan
• Akurasi sangat tinggi pada data uji (99,35%).
• Dataset besar dan terbuka, sehingga penelitian bisa diulang orang lain.
• Pendekatannya membuka jalan untuk diagnosis penyakit tanaman lewat ponsel.
6. Keterbatasan
• Foto diambil di laboratorium dengan latar belakang seragam.
• Saat diuji dengan foto dari kondisi nyata, akurasi turun menjadi sekitar 31,4%.
• Perlu data yang lebih beragam agar bisa dipakai langsung di lapangan.
7. Insight
Model yang sangat akurat di laboratorium belum tentu bagus di dunia nyata. Untuk mini project, saya
perlu memastikan data latih mirip dengan kondisi saat model dipakai, misalnya menambah foto daun
yang diambil langsung di kebun dengan pencahayaan dan latar belakang yang berbeda-beda.
8. Uji Coba di Google Colab
Notebook yang dicoba: (contoh) notebook klasifikasi PlantVillage dengan CNN di Google Colab.
(Di sini mahasiswa menempelkan screenshot hasil, misalnya grafik akurasi atau contoh prediksi.)
Contoh jika error:
Muncul ModuleNotFoundError: No module named 'tensorflow_datasets'. Saya
menambahkan sel !pip install tensorflow-datasets, lalu menjalankan ulang notebook dari
atas. Setelah itu notebook berjalan.
9. Sumber
1 Mohanty, S. P., Hughes, D. P., & Salathé, M. (2016). Using Deep Learning for Image-Based Plant
Disease Detection. Frontiers in Plant Science, 7, 1419. https://doi.org/10.3389/fpls.2016.01419
2 Repositori PlantVillage Dataset: https://github.com/spMohanty/PlantVillage-Dataset
