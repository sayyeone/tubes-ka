# Draft Kajian Step 1 & Perencanaan Step 2 — Tugas Besar Kecerdasan Artifisial (IF-04-05)

**Judul Penelitian:**  
*Estimasi Waktu Pengantaran Makanan Aktual Berbasis Decision Tree Regressor (CART) dengan Seleksi Fitur Genetic Algorithm dan Optimasi GridSearchCV*

---

## STEP 1: Kajian Permasalahan dan Penentuan Metode (Dataset 2)

### 1. Pentingnya Kesesuaian ETA dan Waktu Pengantaran Aktual
Dalam layanan pesan antar makanan (*online food delivery*), *Estimated Time of Arrival* (ETA) adalah janji layanan (*service level promise*) yang memengaruhi ekspektasi pelanggan, efisiensi penugasan kurir (*dispatching*), dan sinkronisasi antrean dapur restoran. Berdasarkan hasil eksplorasi terhadap **49.132 pesanan selesai (`Completed`)** pada dataset, ditemukan fenomena ketidaksesuaian yang nyata:
- Rata-rata ETA bawaan platform adalah **30,92 menit**, sedangkan rata-rata waktu pengantaran aktual mencapai **35,15 menit** (terdapat *underestimation bias* sebesar **+4,23 menit**).
- Kesalahan absolut rata-rata (**MAE**) ETA platform mencapai **5,27 menit** (**RMSE = 7,03 menit**) dengan tingkat keterlambatan pesanan (`late_delivery == 1`) sebesar **36,57%** (17.968 dari 49.132 pesanan). Fenomena ini membuktikan perlunya pemodelan berbasis data untuk menghasilkan estimasi yang lebih presisi.

### 2. Faktor Pembeda Keterlambatan pada Dua Pesanan dengan ETA Sama
Dua pesanan yang memperoleh nilai ETA awal serupa dari aplikasi dapat mengalami realisasi waktu tiba yang berbeda akibat faktor dinamis dan interaksi non-linear berikut:
- **Kondisi Lingkungan Eksternal:** Perbedaan tingkat kemacetan (`traffic_level`: *Low, Medium, High*) dan cuaca buruk (`weather`: *Rain, Storm*) memperlambat laju aktual kurir pada jarak yang sama.
- **Kesiapan Dapur Restoran:** Variasi durasi persiapan makanan (`restaurant_preparation_time_minutes`), tipe restoran (`restaurant_type`), serta kompleksitas pesanan (`items_count`).
- **Kapasitas Kurir & Waktu Sibuk:** Jam pemesanan puncak (`order_hour`) serta pengalaman kurir (`delivery_partner_experience_months`).  
Fenomena ini ditelusuri pada dataset dengan mengelompokkan pesanan ber-ETA setara lalu membandingkan distribusi jarak, kemacetan, cuaca, dan waktu persiapan dapurnya.

### 3. Cara Pandang Persoalan: Regresi Waktu Pengantaran vs Klasifikasi Risiko Terlambat
Persoalan ini dapat dipandang melalui dua pendekatan, namun **lebih tepat diselesaikan sebagai masalah Regresi (memperkirakan besarnya waktu pengantaran aktual dalam menit)** karena:
- Estimasi durasi kontinu (`actual_delivery_time_minutes`) memberikan informasi operasional langsung yang dapat ditampilkan kepada pelanggan sebagai ETA baru yang lebih realistis, sekaligus dapat diturunkan menjadi indikator risiko keterlambatan apabila melampaui ambang tertentu (sedangkan klasifikasi biner `late_delivery` hanya memberi label ya/tidak tanpa memberi tahu berapa menit makanan akan tiba).
- Penentuan target kontinu menentukan metrik evaluasi berbasis magnitudo selisih waktu, yakni **MAE, MSE, RMSE, dan $R^2$ Score**.

### 4. Aspek Dasar Pengembangan Model vs Informasi yang Wajib Dihindari (*Data Leakage*)
- **Layak dijadikan fitur input ($X$):** Karakteristik spasial (`distance_km`, `city`, `delivery_area`), lingkungan (`traffic_level`, `weather`), waktu pemesanan (`order_hour`, `day_of_week`, `is_weekend`), restoran (`restaurant_preparation_time_minutes`, `restaurant_type`, `restaurant_primary_category`, `restaurant_rating`), kurir (`delivery_partner_experience_months`, `delivery_partner_rating`), serta profil pesanan/pelanggan (`items_count`, `customer_type`, rincian biaya, `payment_method`).
- **Wajib dihindari karena baru diketahui pasca-pengantaran (*post-delivery leakage*):**
  1. `late_delivery` — Dihitung langsung dari selisih waktu pengantaran aktual terhadap estimasi setelah pesanan tiba.
  2. `customer_rating` — Penilaian pelanggan diberikan sesudah pesanan diterima.
  3. `tip_amount` — Terbukti secara empiris pada dataset memiliki tepat **868 *missing values*** yang identik dengan 868 pesanan `Cancelled` (baru tercatat setelah pengantaran tuntas).
  4. `order_status` & `cancellation_reason` — Merupakan status akhir siklus hidup pesanan.
  5. `estimated_delivery_time_minutes` — Dipisahkan sebagai *benchmark* pembanding agar model baru tidak bergantung pada perhitungan sistem lama.

### 5. Pemanfaatan Hasil Analisis untuk Perencanaan Operasional
- **Kalibrasi ETA Realistis:** Menggantikan rumus ETA statis dengan model berbasis CART yang memperhitungkan interaksi jarak, waktu persiapan dapur, cuaca, dan kemacetan sehingga menekan *MAE* dari **5,27 menit menjadi ~2,40 menit**.
- **Manajemen Ekspektasi & Alokasi Kurir Proaktif:** Memberikan peringatan dini pada kombinasi berisiko tinggi (misal jarak jauh saat hujan badai dan jam makan malam) untuk prioritas penugasan kurir berpengalaman atau pemberian kompensasi waktu tunggu.

### 6. Aspek di Luar Ruang Lingkup Dataset & Perlakuan Pesanan Dibatalkan (`Cancelled`)
- **Di luar ruang lingkup dataset:** Rute GPS *real-time* (koordinat lintang-bujur jalan, lampu merah, insiden kecelakaan mendadak), sistem *batching/double-order* kurir, dan antrean pesanan *offline* di dalam restoran.
- **Perlakuan pesanan dibatalkan:** Sebanyak **868 pesanan (1,74%)** berstatus `Cancelled` (akibat *Driver Unassigned*, *Restaurant Unavailable*, *Customer Cancelled*, *Changed Mind*, dan *Long Prep Delay*) tidak memiliki nilai `actual_delivery_time_minutes`. Oleh sebab itu, ruang lingkup penelitian dibatasi secara tegas pada **pesanan yang berhasil diantar (`order_status == 'Completed'`, 49.132 sampel)** agar fungsi regresi tidak terdistorsi oleh transaksi yang gagal terlaksana.

### 7. Penentuan Judul dan Alasan Pemilihan Metode
- **Judul:** *Estimasi Waktu Pengantaran Makanan Aktual Berbasis Decision Tree Regressor (CART) dengan Seleksi Fitur Genetic Algorithm dan Optimasi GridSearchCV*
- **Alasan pemilihan metode:**
  - **CART (`DecisionTreeRegressor`):** Mampu menangkap interaksi non-linear (misal efek jarak jauh yang berlipat ganda ketika `traffic_level = High` dan `weather = Storm`), tidak memerlukan asumsi distribusi linear maupun normalisasi skala fitur, dan menghasilkan struktur pohon aturan (*if-then*) yang mudah diinterpretasikan.
  - **Genetic Algorithm (GA):** Mencari kombinasi fitur global secara evolusioner sehingga mampu membuang fitur berderau/redundan (mereduksi 24 fitur menjadi 7 fitur inti) yang sering memicu *overfitting* pada pohon keputusan.
  - **GridSearchCV:** Mengoptimalkan kedalaman dan ukuran daun pohon (`max_depth`, `min_samples_split`, `min_samples_leaf`) secara sistematis melalui *5-Fold Cross-Validation*.

---

## STEP 2: Alur Kerja Sistem dan Perencanaan Studi Ablasi

### 1. Flowchart Alur Kerja Aplikasi (*System Workflow*)

```mermaid
flowchart TD
    A["Input Dataset Mentah (50.000 baris x 37 kolom)"] --> B["Filtering Pesanan Completed (49.132 baris) & Eliminasi Kolom ID / Post-Delivery Leakage"]
    B --> C["Train-Test Split 80:20 (Train: 39.305 | Test: 9.827)"]
    C --> D["Feature Encoding (Ordinal & Group-Aware One-Hot Encoding -> 24 Fitur / 76 Kolom)"]
    D --> E["Seleksi Fitur Genetic Algorithm pada Data Train (Populasi=15, Generasi=15, 3-Fold CV)"]
    E --> F["Subset Fitur Optimal Terpilih (7 Fitur Inti / 15 Kolom Encoded)"]
    F --> G["Optimasi Hyperparameter CART dengan GridSearchCV (5-Fold CV pada Data Train)"]
    G --> H["Model Terbaik: CART + GA + GridSearchCV"]
    H --> I["Evaluasi Performa pada Data Testing (MAE, MSE, RMSE, R2) & Prediksi Pesanan Baru"]
```

### 2. Perencanaan Skenario Studi Ablasi (*Ablation Study*)

Komponen utama yang diuji adalah **Seleksi Fitur Genetic Algorithm (GA)** dan **Optimasi Hyperparameter GridSearchCV** di atas model dasar **CART**. Seluruh skenario diuji pada *Data Testing* yang identik menggunakan indikator **MAE, MSE, RMSE, $R^2$ Score**, serta **waktu komputasi**:

1. **Sistem Lengkap / Eksperimen 3 (`CART + GA + GridSearchCV`)** — Sistem acuan lengkap yang mengombinasikan reduksi fitur evolusioner dan regularisasi struktur pohon.
2. **Ablasi Tanpa GA / Eksperimen 2 (`CART + GridSearchCV`)** — Menghilangkan komponen GA (menggunakan seluruh 24 fitur / 76 kolom) untuk mengukur dampak keberadaan fitur redundan terhadap akurasi generalisasi dan lama waktu pencarian *hyperparameter*.
3. **Ablasi Tanpa GridSearchCV / Eksperimen 1 (`CART + GA`)** — Menghilangkan optimasi *hyperparameter* (memakai parameter default CART `max_depth=None` pada fitur terpilih GA) untuk melihat seberapa jauh seleksi fitur saja mampu meredam *overfitting*.
4. **Ablasi Penuh / Model Dasar (`CART Murni`)** — Menghilangkan GA dan GridSearchCV sekaligus untuk melihat batas performa awal algoritma CART standar.

**Analisis Komponen dengan Kontribusi Terbesar:**  
Komponen **GridSearchCV** diperkirakan (dan terbukti) memberikan kontribusi penurunan *error* terbesar pada *Data Testing* karena algoritma CART standar tanpa batas kedalaman (`max_depth=None`) cenderung tumbuh terlalu dalam hingga menghafal *noise* pada 39.305 data latih (*overfitting*). Sementara itu, **Genetic Algorithm** berperan krusial sebagai penguat efisiensi dan generalisasi kedua: mengeliminasi 17 fitur tidak relevan sehingga memangkas kolom *encoded* dari 76 menjadi 15 kolom, mempercepat proses tuning berkali-kali lipat, serta menekan *Test RMSE* lebih rendah lagi hingga mencapai performa puncak (`RMSE = 3,1098 menit`, $R^2 = 0,9561$).
