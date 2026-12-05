# Identifikasi dan Analisis Dataset Berdasarkan Jenis Klasifikasi

Dokumen ini mengidentifikasi sembilan dataset ke dalam tiga jenis klasifikasi, yaitu multilabel, binary, dan multiclass. Pembahasan difokuskan pada bentuk data, fitur, target, alasan pengelompokan, serta karakteristik utama setiap dataset.

> **Catatan:** Struktur kolom, jumlah kelas, dan distribusi label pada dataset yang belum dijelaskan secara lengkap di halaman sumber perlu diperiksa kembali setelah file diunduh.

---

# 1. Multilabel Classification

Multilabel classification adalah klasifikasi ketika satu data dapat memiliki beberapa label sekaligus.

## 1.1 Indonesia Instagram Cyberbullying

**Sumber:** https://data.mendeley.com/datasets/xthb26ntc5/1

**Identifikasi:** Dataset berisi komentar Instagram berbahasa Indonesia yang diberi label terkait cyberbullying, seperti neutral, flaming, denigration, dan racism.

**Fitur dan target:**
- Fitur: teks komentar Instagram.
- Target: satu atau beberapa kategori cyberbullying.
- Bentuk data: teks.

**Analisis:** Dataset ini termasuk multilabel karena satu komentar dapat mengandung lebih dari satu jenis cyberbullying sekaligus. Contohnya, komentar dapat memiliki unsur flaming dan racism. Dataset dapat digunakan untuk mengidentifikasi kategori cyberbullying secara otomatis. Tantangannya adalah bahasa tidak baku, singkatan, sarkasme, dan ketidakseimbangan jumlah label.

## 1.2 Human Protein Atlas Image Classification

**Sumber:** https://www.kaggle.com/c/human-protein-atlas-image-classification/data

**Identifikasi:** Dataset berisi citra mikroskopis sel manusia untuk memprediksi lokasi subseluler protein. Kompetisi ini menggunakan 28 kategori lokasi protein dan citra dengan empat kanal warna.

**Fitur dan target:**
- Fitur: citra mikroskopis sel.
- Target: satu atau beberapa dari 28 lokasi protein.
- Bentuk data: citra digital.

**Analisis:** Dataset termasuk multilabel karena satu citra dapat menunjukkan protein pada lebih dari satu lokasi. Model harus dapat memprediksi beberapa label untuk satu gambar. Tantangannya meliputi ukuran citra, variasi bentuk sel, ketidakseimbangan label, dan kebutuhan komputasi yang cukup besar.

## 1.3 Steel Plate Defect Prediction

**Sumber:** https://www.kaggle.com/competitions/playground-series-s4e3/discussion/480817

**Identifikasi:** Dataset berisi karakteristik pelat baja dengan tujuh target jenis cacat, yaitu Pastry, Z_Scratch, K_Scatch, Stains, Dirtiness, Bumps, dan Other_Faults.

**Fitur dan target:**
- Fitur: atribut pengukuran atau karakteristik pelat baja.
- Target: tujuh indikator jenis cacat.
- Bentuk data: tabular.

**Analisis:** Dataset termasuk multilabel atau multi-output karena terdapat tujuh target biner yang dapat menunjukkan jenis cacat pada pelat baja. Satu sampel dapat memiliki lebih dari satu target positif. Dataset dapat digunakan untuk membantu identifikasi cacat produk. Tantangannya adalah ketidakseimbangan label dan perbedaan karakteristik setiap jenis cacat.

---

# 2. Binary Classification

Binary classification adalah klasifikasi yang membagi setiap data ke dalam satu dari dua kelas.

## 2.1 Data Pasien Penyakit Liver

**Sumber:** https://www.kaggle.com/datasets/ahmadreginald/data-pasien-penyakit-liver

**Identifikasi:** Dataset berisi data pasien yang berkaitan dengan penyakit liver. Atribut dan definisi target perlu diperiksa melalui file dataset yang diunduh.

**Fitur dan target:**
- Fitur: atribut atau parameter pasien.
- Target: dua status penyakit liver, jika sesuai label asli.
- Bentuk data: tabular.

**Analisis:** Dataset dapat digunakan untuk memprediksi apakah pasien termasuk kategori terindikasi penyakit liver atau tidak. Dataset termasuk binary jika target hanya memiliki dua kelas. Tantangannya adalah nilai kosong, perbedaan skala fitur, dan kemungkinan ketidakseimbangan kelas. Hasil prediksi hanya untuk analisis akademik, bukan diagnosis medis.

## 2.2 Shrimp Dataset

**Sumber:** https://www.kaggle.com/datasets/achfikri/shrimp-dataset

**Identifikasi:** Dataset berkaitan dengan objek atau kategori udang. Bentuk data dan label perlu diperiksa melalui file yang diunduh.

**Fitur dan target:**
- Fitur: citra udang atau atribut yang tersedia.
- Target: dua kategori, jika label aslinya hanya terdiri dari dua kelas.
- Bentuk data: perlu diverifikasi.

**Analisis:** Dataset dapat digunakan untuk membedakan dua kategori udang berdasarkan ciri yang tersedia. Jika berupa citra, ciri yang dianalisis dapat berupa bentuk, warna, dan tekstur. Pengelompokan sebagai binary harus dipastikan dari label asli. Jika terdapat lebih dari dua kelas, dataset tidak dapat langsung disebut binary.

## 2.3 SMS Spam Collection

**Sumber:** https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset  
**Dokumentasi:** https://archive.ics.uci.edu/dataset/228/sms

**Identifikasi:** Dataset berisi 5.574 pesan SMS yang dikelompokkan menjadi ham (pesan normal) dan spam (pesan tidak diinginkan).

**Fitur dan target:**
- Fitur: isi teks SMS.
- Target: ham dan spam.
- Bentuk data: teks.

**Analisis:** Dataset termasuk binary karena setiap pesan hanya memiliki satu dari dua label, yaitu ham atau spam. Dataset dapat digunakan untuk membangun sistem deteksi pesan spam. Tantangannya adalah variasi bahasa, singkatan, tautan, dan kata-kata yang dapat muncul pada kedua kategori.

---

# 3. Multiclass Classification

Multiclass classification adalah klasifikasi ketika satu data hanya memiliki satu label dari tiga atau lebih kelas.

## 3.1 Batik Motifs

**Sumber:** https://www.kaggle.com/datasets/hamdanialikhsan/batik-motifs

**Identifikasi:** Dataset berisi gambar berbagai motif batik untuk kebutuhan pengenalan kategori motif berdasarkan karakteristik visual.

**Fitur dan target:**
- Fitur: citra motif batik.
- Target: satu kategori motif pada setiap gambar.
- Bentuk data: citra digital.

**Analisis:** Dataset termasuk multiclass apabila setiap gambar hanya memiliki satu label motif, sementara jumlah kategori lebih dari dua. Model mempelajari pola, bentuk, garis, dan warna untuk mengenali motif batik. Tantangannya adalah kemiripan pola dan perbedaan kualitas gambar.

## 3.2 Padang Food

**Sumber:** https://www.kaggle.com/datasets/faldoae/padangfood

**Identifikasi:** Dataset berisi gambar makanan khas Padang yang dapat digunakan untuk mengenali jenis makanan berdasarkan tampilan visual.

**Fitur dan target:**
- Fitur: citra makanan.
- Target: satu kategori makanan pada setiap gambar.
- Bentuk data: citra digital.

**Analisis:** Dataset termasuk multiclass jika setiap gambar hanya memiliki satu label dari beberapa kategori makanan. Model mempelajari bentuk, warna, dan tekstur makanan. Tantangannya adalah beberapa jenis makanan memiliki tampilan yang mirip serta variasi pencahayaan dan penyajian.

## 3.3 Mood Detection Using Tweets

**Sumber:** https://www.kaggle.com/code/wahyuikbalmaulana/mood-detection-using-tweets

**Identifikasi:** Notebook membahas deteksi mood atau emosi berdasarkan teks tweet. Daftar kategori emosi perlu diperiksa pada dataset yang digunakan notebook.

**Fitur dan target:**
- Fitur: teks tweet.
- Target: satu kategori emosi, jika anotasinya bersifat tunggal.
- Bentuk data: teks.

**Analisis:** Dataset termasuk multiclass jika setiap tweet hanya memiliki satu label emosi dari tiga atau lebih kategori. Model mempelajari kata dan konteks untuk mengidentifikasi emosi. Tantangannya adalah bahasa informal, singkatan, sarkasme, dan penggunaan emoji. Jika satu tweet dapat memiliki beberapa label emosi, jenis klasifikasinya perlu diubah menjadi multilabel.

---

# 4. Tabel Perbandingan dan Perbedaan

## 4.1 Perbandingan Dataset

| Jenis klasifikasi | Dataset | Bentuk data | Target |
|---|---|---|---|
| Multilabel | Instagram Cyberbullying | Teks | Beberapa kategori cyberbullying |
| Multilabel | Human Protein Atlas | Citra | Beberapa lokasi protein |
| Multilabel | Steel Plate Defect | Tabular | Tujuh indikator cacat |
| Binary | Pasien Penyakit Liver | Tabular | Dua status penyakit |
| Binary | Shrimp Dataset | Perlu diverifikasi | Dua kategori jika label aktual hanya dua |
| Binary | SMS Spam Collection | Teks | Ham atau spam |
| Multiclass | Batik Motifs | Citra | Satu motif dari beberapa kategori |
| Multiclass | Padang Food | Citra | Satu jenis makanan dari beberapa kategori |
| Multiclass | Mood Detection Tweets | Teks | Satu kategori emosi jika label tunggal |

## 4.2 Perbedaan Jenis Klasifikasi

| Aspek | Binary | Multiclass | Multilabel |
|---|---|---|---|
| Jumlah kelas/label | Dua kelas | Tiga atau lebih kelas | Dua atau lebih label |
| Target setiap data | Satu dari dua kelas | Satu dari banyak kelas | Dapat memiliki beberapa label |
| Contoh | Spam atau ham | Jenis motif batik | Beberapa jenis cyberbullying |
| Representasi target | 0 atau 1 | Integer atau one-hot | Multi-hot |
| Evaluasi umum | Accuracy, precision, recall, F1-score | Accuracy, macro F1, confusion matrix | Micro/macro F1, Hamming Loss |

---

# 5. Kesimpulan Singkat

Sembilan dataset tersebut mewakili tiga jenis klasifikasi dengan karakteristik target yang berbeda. Multilabel memungkinkan satu data memiliki beberapa label, binary hanya memiliki dua pilihan kelas, sedangkan multiclass memilih satu kelas dari tiga atau lebih kategori. Penentuan jenis klasifikasi harus didasarkan pada struktur label asli dataset. Oleh karena itu, pemeriksaan file dan distribusi label tetap diperlukan sebelum proses pemodelan.

---

# Sumber Dataset

1. Mendeley Data. *Indonesia Instagram Cyberbullying*. https://data.mendeley.com/datasets/xthb26ntc5/1
2. Kaggle. *Human Protein Atlas Image Classification*. https://www.kaggle.com/c/human-protein-atlas-image-classification/data
3. Kaggle. *Steel Plate Defect Prediction – Discussion*. https://www.kaggle.com/competitions/playground-series-s4e3/discussion/480817
4. Ahmad Reginald. *Data Pasien Penyakit Liver*. https://www.kaggle.com/datasets/ahmadreginald/data-pasien-penyakit-liver
5. Achfikri. *Shrimp Dataset*. https://www.kaggle.com/datasets/achfikri/shrimp-dataset
6. UCI Machine Learning Repository. *SMS Spam Collection*. https://archive.ics.uci.edu/dataset/228/sms
7. Hamdanial Ikhsan. *Batik Motifs*. https://www.kaggle.com/datasets/hamdanialikhsan/batik-motifs
8. Faldoae. *Padang Food*. https://www.kaggle.com/datasets/faldoae/padangfood
9. Wahyu Ikbal Maulana. *Mood Detection Using Tweets*. https://www.kaggle.com/code/wahyuikbalmaulana/mood-detection-using-tweets
