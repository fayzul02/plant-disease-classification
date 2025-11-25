f"""# 🌿 Proyek Klasifikasi Penyakit Tanaman (Plant Disease Classification)

Proyek ini adalah submission akhir untuk kelas Machine Learning (Penerapan Image Classification). Model ini dirancang menggunakan **Convolutional Neural Network (CNN)** untuk mendeteksi jenis penyakit pada tanaman berdasarkan citra daun.

## 📊 Ringkasan Proyek
- **Dataset:** PlantVillage (Kaggle)
- **Jumlah Kelas:** {num_classes} Kelas ({class_list_str})
- **Total Gambar:** >10.000 Gambar
- **Preprocessing:** Rescaling, Augmentasi Gambar (Rotation, Zoom, Shear, Flip)
- **Akurasi Model:** >92% (Training & Validation)

---

## 📂 Struktur Folder Submission

Berikut adalah isi dari paket submission ini:

| File / Folder | Deskripsi |
| :--- | :--- |
| `notebook.ipynb` | Kode sumber utama (Jupyter Notebook) yang berisi proses preprocessing, pelatihan, evaluasi, dan konversi model. |
| `requirements.txt` | Daftar pustaka (library) Python beserta versinya yang diperlukan untuk menjalankan proyek ini. |
| `saved_model/` | Folder berisi model dalam format standar TensorFlow (**SavedModel**). Digunakan untuk deployment di server atau Docker. |
| `tflite/` | Folder berisi file `model.tflite` dan `label.txt`. Format ini dioptimalkan untuk perangkat mobile (**Android/iOS**) dan IoT. |
| `tfjs_model/` | Folder berisi `model.json` dan file binari (`shard`). Format ini digunakan untuk menjalankan model di browser web menggunakan **TensorFlow.js**. |

---

## 🛠️ Cara Menjalankan Proyek (Training Ulang)

Jika Anda ingin melatih ulang model menggunakan `notebook.ipynb`:

1.  **Persiapan Environment:**
    Pastikan Python sudah terinstall. Install dependensi menggunakan perintah:
    ```bash
    pip install -r requirements.txt
    ```

2.  **Dataset:**
    Pastikan dataset PlantVillage sudah tersedia atau terhubung (jika menggunakan Google Colab/Drive). Sesuaikan path dataset di dalam notebook jika diperlukan.

3.  **Eksekusi:**
    Jalankan semua sel (Run All) pada `notebook.ipynb`. Notebook ini akan otomatis:
    - Memuat dan membagi dataset (Train/Val/Test).
    - Melakukan Augmentasi data.
    - Melatih model CNN.
    - Mengevaluasi akurasi.
    - Menyimpan model ke 3 format berbeda.

---

## 📱 Panduan Penggunaan Model (Inference)

Model yang telah dilatih dapat digunakan di berbagai platform:

### 1. Menggunakan TensorFlow Lite (Android)
Gunakan file `tflite/model.tflite` dan `tflite/label.txt`.
- Masukkan file tersebut ke folder `assets` pada proyek Android Studio Anda.
- Gunakan library `org.tensorflow:tensorflow-lite-support` untuk memuat model.

### 2. Menggunakan TensorFlow.js (Web Browser)
Gunakan file di dalam folder `tfjs_model/`.
- Install library TFJS: `npm install @tensorflow/tfjs`
- Kode muat model (JavaScript):
  ```javascript
  import * as tf from '@tensorflow/tfjs';
  const model = await tf.loadGraphModel('path/to/tfjs_model/model.json');
  const prediction = model.predict(imageTensor);
