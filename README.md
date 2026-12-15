# 🍔 Estimasi Waktu Pengantaran Makanan Aktual

**Estimasi Waktu Pengantaran Makanan Aktual Berbasis Decision Tree Regressor (CART) dengan Seleksi Fitur Genetic Algorithm dan Optimasi GridSearchCV**

---

## 📌 Deskripsi Proyek
Proyek ini merupakan implementasi Tugas Besar mata kuliah **Kecerdasan Artifisial (Artificial Intelligence)** kelas **IF-04-05**, Telkom University.

Penelitian ini bertujuan membangun model *Machine Learning* yang mampu mengestimasi waktu pengantaran makanan aktual (`actual_delivery_time_minutes`) berdasarkan karakteristik pesanan, restoran, kurir, pelanggan, serta kondisi lingkungan.

Permasalahan yang diangkat adalah ketidaksesuaian antara estimasi waktu pengantaran (*Estimated Time of Arrival* / ETA) bawaan platform dengan waktu pengantaran aktual. Berdasarkan eksplorasi pada 49.132 pesanan yang selesai diantar, ETA bawaan platform memiliki rata-rata kesalahan absolut (**MAE**) sebesar **5,27 menit** (**RMSE = 7,03 menit**, **$R^2$ = 0,7757**) dan cenderung *underestimate* rata-rata **+4,23 menit**.

Untuk menyelesaikan permasalahan tersebut, penelitian ini menggunakan **Decision Tree Regressor (CART)** sebagai model utama, dikombinasikan dengan **Genetic Algorithm (GA)** untuk seleksi fitur dan **GridSearchCV** untuk optimasi *hyperparameter*.

---

## 🎯 Tujuan Penelitian
1. Mengidentifikasi faktor-faktor pra-pengantaran yang memengaruhi waktu pengantaran makanan aktual tanpa kebocoran informasi pasca-pengantaran (*post-delivery data leakage*).
2. Membangun model regresi berbasis **Decision Tree Regressor (CART)** untuk mengestimasi waktu pengantaran makanan aktual.
3. Menerapkan **Genetic Algorithm (GA)** untuk memperoleh subset fitur yang paling relevan dan ringkas.
4. Mengoptimalkan *hyperparameter* Decision Tree Regressor menggunakan **GridSearchCV** berbasis *5-Fold Cross-Validation*.
5. Mengevaluasi performa model menggunakan metrik regresi (**MAE, MSE, RMSE, dan $R^2$ Score**) serta menyiapkan skenario **Studi Ablasi (*Ablation Study*)**.

---

## 📂 Dataset
- **Nama Dataset:** Food Delivery Orders & ETA Logistics Dataset
- **Sumber:** [Kaggle - Food Delivery Orders & ETA Logistics Dataset](https://www.kaggle.com/datasets/razanihababdellatif/food-delivery-orders-and-eta-logistics-dataset)
- **Ukuran Data:** 50.000 baris $\times$ 37 kolom (`49.132` pesanan berstatus `Completed` dan `868` pesanan berstatus `Cancelled`).

Kelompok informasi pada dataset mencakup:
- **Order & Transaction Information:** Waktu pemesanan, jumlah item, subtotal, diskon, pajak, biaya layanan, biaya antar, total transaksi, dan metode pembayaran.
- **Customer Information:** Usia dan tipe keanggotaan pelanggan.
- **Restaurant Information:** Tipe restoran, kategori menu utama, rating restoran, dan waktu persiapan dapur.
- **Delivery Partner Information:** Pengalaman kerja (bulan) dan rating kurir.
- **Environmental & Spatial Information:** Kota, area pengantaran, jarak pengantaran (`distance_km`), cuaca (`weather`), dan tingkat kemacetan (`traffic_level`).
- **Delivery Outcome:** Estimasi waktu tiba platform (`estimated_delivery_time_minutes`) dan target waktu pengantaran aktual (`actual_delivery_time_minutes`).

---

## 🧠 Metode Penelitian
1. **Decision Tree Regressor (CART):** Algoritma *Machine Learning* utama yang memodelkan hubungan non-linear antara fitur independen dan waktu pengantaran aktual melalui pembelahan biner berbasis *squared error*.
2. **Genetic Algorithm (GA):** Metode optimasi evolusioner untuk **Seleksi Fitur (*Feature Selection*)**. Berhasil mereduksi **24 fitur kandidat pra-pengantaran (76 kolom encoded)** menjadi **7 fitur inti (15 kolom encoded)**:
   - `distance_km`
   - `restaurant_preparation_time_minutes`
   - `traffic_level`
   - `weather`
   - `restaurant_type`
   - `restaurant_primary_category`
   - `restaurant_rating`
3. **GridSearchCV (5-Fold CV):** Pencarian kombinasi *hyperparameter* terbaik pada CART (`max_depth=12`, `min_samples_split=2`, `min_samples_leaf=3`, `criterion='squared_error'`).

---

## ⚙️ Alur Kerja Sistem
1. **Data Collection** — Memuat dataset dari `dataset/food_delivery_orders_dataset.csv`.
2. **Exploratory Data Analysis (EDA)** — Menganalisis distribusi data, pola *missing values*, korelasi fitur, dan bias ETA bawaan platform.
3. **Data Preprocessing & Anti-Leakage Filtering** — Memfilter pesanan `Completed`, membuang ID unik dan variabel pasca-pengantaran (`late_delivery`, `customer_rating`, `tip_amount`, `order_status`, `cancellation_reason`), membagi data *Train-Test* (80:20), serta melakukan *Ordinal* & *One-Hot Encoding*.
4. **Feature Selection (Genetic Algorithm)** — Mencari kombinasi fitur terbaik pada *Data Training*.
5. **Model Development & Hyperparameter Optimization (CART + GridSearchCV)** — Melatih dan men-tuning pohon keputusan CART pada subset fitur hasil GA.
6. **Model Evaluation** — Menguji model pada *Data Testing* (9.827 sampel) menggunakan metrik MAE, MSE, RMSE, dan $R^2$ Score.
7. **Prediction / Demo** — Simulasi estimasi waktu pengantaran aktual pada pesanan baru.
8. **Ablation Study (Terpisah)** — Kode eksperimen perbandingan 4 skenario studi ablasi disediakan terpisah pada folder `ablation/`.

---

## 📊 Hasil Evaluasi Model Utama (Data Testing — 9.827 Pesanan)

| Sistem / Model | MAE (Menit) | MSE (Menit²) | RMSE (Menit) | $R^2$ Score |
| :--- | :---: | :---: | :---: | :---: |
| *Benchmark: ETA Bawaan Platform* | 5,2708 | 49,4474 | 7,0319 | 0,7757 |
| **CART + GA + GridSearchCV (Data Training)** | 1,9337 | 6,0630 | 2,4623 | 0,9718 |
| **CART + GA + GridSearchCV (Data Testing)** | **2,3979** | **9,6708** | **3,1098** | **0,9561** |

---

## 🧪 Rencana Skenario Ablation Study (`ablation/ablation_study.ipynb`)

| Skenario | Model | Genetic Algorithm | GridSearchCV |
| :--- | :---: | :---: | :---: |
| **Baseline** | CART | ❌ | ❌ |
| **Eksperimen 1** | CART | ✅ | ❌ |
| **Eksperimen 2** | CART | ❌ | ✅ |
| **Eksperimen 3 (Sistem Lengkap)** | CART | ✅ | ✅ |

---

## 🛠️ Teknologi yang Digunakan
- **Python 3.10** (dengan Virtual Environment lokal `.venv`)
- **Jupyter Notebook (`.ipynb`)**
- **Pandas & NumPy** — Pengolahan data & komputasi numerik
- **Matplotlib & Seaborn** — Visualisasi EDA, konvergensi GA, evaluasi, & pohon keputusan
- **Scikit-learn** — Implementasi `DecisionTreeRegressor`, `GridSearchCV`, dan metrik evaluasi
- **Genetic Algorithm** — Implementasi seleksi fitur berbasis grup fitur

---

## 📁 Struktur Repository

```text
tubes-ka/
├── .venv/                                  # Virtual environment Python lokal (di-ignore Git)
├── dataset/
│   └── food_delivery_orders_dataset.csv    # Dataset asli Kaggle (50.000 baris x 37 kolom)
├── notebooks/
│   └── food_delivery_prediction.ipynb      # Notebook UTAMA (CART + GA + GridSearchCV, sudah di-run)
├── ablation/
│   ├── ablation_study.ipynb                # Kode mentahan khusus eksperimen 4 skenario Studi Ablasi
│   └── selected_features_ga.json           # Daftar fitur hasil seleksi GA dari notebook utama
├── docs/
│   ├── spesifikasi_soal_tubes.md           # Arsip spesifikasi & soal resmi Tugas Besar
│   └── draft_step1_dan_step2.md            # Referensi kajian Step 1 & desain alur/ablasi Step 2
├── .gitignore
├── README.md
└── requirements.txt
```

---

## 🚀 Cara Menjalankan Program (Windows PowerShell)

### 1. Clone Repository
```powershell
git clone https://github.com/sayyeone/tubes-ka.git
cd tubes-ka
```

### 2. Buat & Aktifkan Virtual Environment (`.venv`)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies
```powershell
pip install -r requirements.txt
```

### 4. Jalankan Jupyter Notebook
```powershell
jupyter notebook
```
Atau buka langsung file `notebooks/food_delivery_prediction.ipynb` di VS Code dan pilih kernel **`.venv (Python 3.10)`**, kemudian jalankan seluruh sel secara berurutan.

---

## 👥 Anggota Kelompok

| No. | Nama | NIM |
| :---: | :--- | :--- |
| 1. | Nama Anggota 1 | NIM |
| 2. | Nama Anggota 2 | NIM |
| 3. | Nama Anggota 3 | NIM |

- **Mata Kuliah:** Kecerdasan Artifisial  
- **Kelas:** IF-04-05  
- **Institusi:** Telkom University  
