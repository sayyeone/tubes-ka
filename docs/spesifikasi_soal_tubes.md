# Spesifikasi Tugas Besar
## Mata Kuliah “Kecerdasan Artifisial”
**Kelas:** IF-04-05  
**Penyusun:** PIM
## Deskripsi Tugas Besar
Membuat sebuah program yang mengimplementasikan algoritma yang dipelajari pada Mata
Kuliah Kecerdasan Artifisial. Classifier/model utama yang digunakan wajib dipilih dari salah
satu teknik learning berikut: Regresi, Decision Tree, K-Nearest Neighbor (K-NN), atau Naïve
Bayes, dengan tipe/varian apa pun. Tugas besar yang dibangun harus memenuhi kriteria:
1. Spesifikasi data: setiap kelompok memilih salah satu dataset berikut (lihat bagian Soal
Tugas Besar). Judul/kasus yang diangkat tidak boleh sama antar kelompok (lihat poin 4)
   - **a.** Sleep Health and Lifestyle Dataset:
[https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset)
   - **b.** Food Delivery Orders & ETA Logistics Dataset:
[https://www.kaggle.com/datasets/razanihababdellatif/food-delivery-orders-andeta-logistics-dataset](https://www.kaggle.com/datasets/razanihababdellatif/food-delivery-orders-andeta-logistics-dataset)
2. Ketentuan metode:
   - **a.** Classifier/model utama hanya boleh dipilih dari 4 algoritma berikut beserta
variannya: Regresi (linear, logistik, polinomial, ridge/lasso, dll), Decision Tree
(ID3, C4.5, CART, dll), K-NN (K-NN standar, weighted K-NN, berbagai metrik
jarak, dll), dan Naïve Bayes (Gaussian, Multinomial, Bernoulli, Categorical, dll)
   - **b.** Hanya diperkenankan menambahkan algoritma optimasi (misalnya Genetic
Algorithm, Particle Swarm Optimization, Simulated Annealing, Grid/Random
Search untuk tuning hyperparameter atau seleksi fitur) dan/atau teknik
preprocessing (misalnya pembersihan data, imputasi, encoding,
normalisasi/standardisasi, penanganan outlier, penyeimbangan kelas, seleksi atau
reduksi fitur)
   - **c.** Tidak diperkenankan mengganti classifier utama dengan algoritma lain, seperti
SVM, Neural Network, maupun metode ensemble (Random Forest, Boosting, dan
sejenisnya)
3. Bahasa pemrograman yang digunakan hanya Python, dalam bentuk notebook (.ipynb). File
.ipynb wajib dikumpulkan bersama dokumen laporan
4. Dalam satu kelas, tidak boleh ada yang menggunakan judul yang sama. Jika memang ada
yang menggunakan data yang sama, prediksi (target) atau metode yang digunakan harus
berbeda. Perhatikan dataset yang dipilih, karena ada kemungkinan satu dataset memiliki
lebih dari satu target/kasus yang dapat diselesaikan; silakan pilih salah satu
Tugas Besar dilaksanakan berkelompok dengan anggota kelompok maksimal 3 mahasiswa.
Penilaian dilakukan dengan presentasi dan pengumpulan dokumen. Presentasi dan demo program
dilakukan menggunakan file .ipynb. Ketentuan saat presentasi:
1. Latar belakang pemilihan judul
2. Deskripsi data, termasuk Exploratory Data Analysis (EDA)
3. Alur kerja sistem (system workflow) dalam bentuk flowchart, termasuk alasan pemilihan
setiap tahapannya
4. Deskripsi metode (proses di dalamnya, termasuk preprocessing dan optimasi jika ada)
5. Skenario dan hasil studi ablasi (ablation study)
6. Hasil pengamatan
7. Demo program (menggunakan file .ipynb)
Dokumen laporan ditulis mengikuti format JASMINE: Journal of Intelligent Systems and
Machine Learning (https://journals.telkomuniversity.ac.id/jasmine) dan dikumpulkan dalam
format .docx, bersama dengan file .ipynb program.
Tugas besar dilaksanakan dengan lini masa sebagai berikut:
- Pengerjaan dan responsi: Minggu 14 & Minggu 15
- Pengajuan Step 1 dan Step 2: Minggu 14
- Presentasi: Minggu 16
- Pengumpulan dokumen: Jumat Akhir Minggu 16
---

# Soal Tugas Besar
**Mata Kuliah:** Kecerdasan Artifisial  
**Kelas:** IF-04-05
## Panduan Pengerjaan
*Supaya laporannya lengkap*
## STEP 1: Kajian Permasalahan dan Penentuan Metode
Setiap kelompok memilih salah satu dataset berikut, kemudian menjawab seluruh pertanyaan
pada dataset yang dipilih.
### Dataset 1: Kesehatan Tidur dan Gaya Hidup
Tidur merupakan kebutuhan dasar manusia yang berperan penting dalam menjaga kesehatan fisik,
keseimbangan emosi, dan produktivitas. Tuntutan pekerjaan, tekanan kehidupan sehari-hari, serta
pola aktivitas yang semakin sedentari membuat kualitas istirahat menjadi persoalan yang dialami
banyak orang, termasuk kelompok usia produktif.
Gangguan tidur seperti insomnia dan sleep apnea sering kali tidak disadari oleh penderitanya.
Namun, tidak semua individu dengan durasi tidur yang pendek atau tingkat stres yang tinggi
mengalami gangguan tidur. Terdapat kemungkinan bahwa jenis pekerjaan, tingkat aktivitas fisik,
kategori indeks massa tubuh, tekanan darah, detak jantung, dan jumlah langkah harian turut
berkaitan dengan variasi kondisi tidur seseorang.
Untuk memahami fenomena tersebut, tersedia sebuah dataset yang memuat informasi demografis,
pekerjaan, pola tidur, kebiasaan gaya hidup, indikator kesehatan kardiovaskular, serta keterangan
mengenai ada atau tidaknya gangguan tidur pada setiap individu. Data tersebut dapat dimanfaatkan
untuk mengeksplorasi keterkaitan antara gaya hidup dan kondisi kesehatan tidur.
[https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset)
**Jawab pertanyaan berikut:**
1. Fenomena apa yang dapat diidentifikasi dari keterkaitan antara gaya hidup dan kondisi
tidur seseorang, dan mengapa fenomena tersebut relevan untuk dikaji dalam konteks
masyarakat usia produktif saat ini?
2. Jika dua individu memiliki durasi tidur yang hampir sama tetapi hanya salah satu yang
mengalami gangguan tidur, kondisi apa saja yang mungkin menjelaskan perbedaan
tersebut? Bagaimana data yang tersedia dapat digunakan untuk menelusuri perbedaan
tersebut secara objektif?
3. Apakah individu dengan jenis pekerjaan, tingkat stres, dan kategori indeks massa tubuh
yang berbeda menunjukkan karakteristik kondisi tidur yang serupa, atau justru terdapat
variasi yang menarik untuk ditelusuri lebih lanjut?
4. Dari berbagai informasi yang tersedia dalam dataset, aspek manakah yang paling relevan
untuk menjelaskan munculnya gangguan tidur atau rendahnya kualitas tidur? Mengapa
aspek tersebut layak menjadi fokus suatu penelitian?
5. Bagaimana hasil pengamatan terhadap dataset dapat dikembangkan menjadi suatu kajian
ilmiah yang tidak hanya menggambarkan kebiasaan gaya hidup, tetapi juga memberikan
pemahaman mengenai keterkaitannya dengan kesehatan tidur?
6. Mengingat jumlah data yang relatif terbatas dan sebaran kategori yang mungkin tidak
seimbang, sejauh mana kesimpulan yang dapat dibangun dari dataset ini? Faktor-faktor apa
saja yang perlu dikesampingkan karena tidak tercakup dalam data, dan bagaimana agar
hasil kajian tidak ditafsirkan sebagai diagnosis medis?
7. Tentukan judul yang sesuai dan metode yang mungkin untuk menyelesaikan masalah ini,
dengan classifier/model utama dipilih dari Regresi, Decision Tree, K-NN, atau Naïve
Bayes! Jelaskan pula alasan pemilihan metode tersebut serta teknik preprocessing atau
optimasi yang mungkin ditambahkan.
### Dataset 2: Pesanan Antar Makanan dan Estimasi Waktu Tiba (ETA)
Layanan pesan antar makanan telah menjadi bagian dari aktivitas sehari-hari masyarakat
perkotaan. Dalam layanan ini, estimasi waktu tiba (Estimated Time of Arrival/ETA) yang
ditampilkan kepada pelanggan menjadi janji layanan yang memengaruhi kepuasan pelanggan,
kepercayaan terhadap platform, serta efektivitas pengelolaan kurir dan restoran.
Dalam praktiknya, waktu tiba yang sebenarnya tidak selalu sesuai dengan estimasi yang diberikan.
Sebagian pesanan tiba lebih cepat, sebagian lainnya terlambat, dan sebagian kecil bahkan
dibatalkan. Karakteristik restoran dan lama persiapan makanan, pengalaman serta penilaian kurir,
kondisi lalu lintas dan cuaca, waktu pemesanan, hingga karakteristik pelanggan dan nilai transaksi
merupakan sejumlah aspek yang berpotensi berkaitan dengan selisih antara estimasi dan
kenyataan.
Tersedia sebuah dataset yang merekam siklus hidup pesanan antar makanan, mulai dari pesanan
dibuat hingga diterima pelanggan, beserta informasi restoran, kurir, pelanggan, kondisi
lingkungan, rincian biaya, estimasi waktu tiba, dan waktu pengantaran aktual. Informasi tersebut
dapat dimanfaatkan untuk mengeksplorasi pola keterlambatan serta membangun pendekatan
analisis berbasis data.
[https://www.kaggle.com/datasets/razanihababdellatif/food-delivery-orders-and-eta-logisticsdataset](https://www.kaggle.com/datasets/razanihababdellatif/food-delivery-orders-and-eta-logisticsdataset)
**Jawab pertanyaan berikut:**
1. Mengapa kesesuaian antara estimasi waktu tiba dan waktu pengantaran aktual menjadi
persoalan penting dalam operasional layanan pesan antar makanan? Jelaskan fenomena
yang mendasari perlunya suatu kajian berbasis data.
2. Jika dua pesanan memiliki estimasi waktu tiba yang sama tetapi salah satunya mengalami
keterlambatan, kondisi apa saja yang mungkin menjelaskan perbedaan tersebut?
Bagaimana fenomena ini dapat ditelusuri menggunakan dataset?
3. Apakah persoalan ini lebih tepat dipandang sebagai upaya memperkirakan besarnya waktu
pengantaran, atau sebagai upaya mengenali pesanan yang berisiko terlambat? Bagaimana
cara pandang tersebut memengaruhi penentuan target dan cara mengevaluasi hasilnya?
4. Dari berbagai karakteristik restoran, kurir, pelanggan, lingkungan, dan transaksi yang
tersedia, aspek apa saja yang layak dijadikan dasar pengembangan model? Informasi apa
yang justru perlu dihindari karena baru diketahui setelah pesanan selesai diantar?
5. Bagaimana hasil analisis terhadap dataset dapat dimanfaatkan untuk menghasilkan
informasi yang mendukung perencanaan operasional, misalnya penentuan estimasi waktu
tiba yang lebih realistis atau penanganan pesanan berisiko?
6. Jika kajian hanya dilakukan berdasarkan informasi yang terdapat dalam dataset, aspek
operasional apa saja yang masih berada di luar ruang lingkup penelitian? Bagaimana
perlakuan terhadap pesanan yang dibatalkan dan penentuan batasan penelitian dapat
menjaga agar hasil penelitian tetap terarah?
7. Tentukan judul yang sesuai dan metode yang mungkin untuk menyelesaikan masalah ini,
dengan classifier/model utama dipilih dari Regresi, Decision Tree, K-NN, atau Naïve
Bayes! Jelaskan pula alasan pemilihan metode tersebut serta teknik preprocessing atau
optimasi yang mungkin ditambahkan.
## STEP 2: Alur Kerja Sistem dan Perencanaan Studi Ablasi
Kerjakan berdasarkan dataset, judul, dan metode yang telah dipilih pada Step 1.
1. Dari hasil step pertama, selanjutnya gambarkan alur kerja aplikasi (System Workflow)
menggunakan flowchart yang menunjukkan proses mulai dari masukan (input), tahapan
pengolahan data, hingga menghasilkan keluaran (output). Jelaskan fungsi setiap tahapan
dan hubungan antar komponen dalam sistem tersebut.
2. Berdasarkan aplikasi yang telah dirancang, lakukan perencanaan studi ablasi (Ablation
Study) dengan mengidentifikasi komponen-komponen utama yang digunakan. Buatlah
beberapa skenario eksperimen dengan membandingkan sistem lengkap (baseline) terhadap
sistem yang salah satu komponennya dihilangkan. Jelaskan tujuan setiap skenario, alasan
pemilihan komponen yang diuji, serta parameter atau indikator yang dapat digunakan
untuk mengukur pengaruh penghilangan komponen tersebut terhadap kinerja aplikasi.
Akhiri dengan analisis mengenai komponen yang diperkirakan memiliki kontribusi paling
besar terhadap keberhasilan aplikasi.
