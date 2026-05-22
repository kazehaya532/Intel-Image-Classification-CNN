# Proyek Klasifikasi Gambar: Intel Image Classification 🖼️

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=flat&logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-Deep_Learning-red?style=flat&logo=keras)

Proyek ini adalah submission tugas akhir dari modul **"Fundamental Deep Learning"**. Proyek ini bertujuan untuk membangun model *Convolutional Neural Network* (CNN) yang dapat mengklasifikasikan gambar ke dalam beberapa kategori pemandangan alam.

---

## 📊 Dataset
Dataset yang digunakan dalam proyek ini adalah **Intel Image Classification** yang diunduh dari Kaggle. Dataset ini berisi puluhan ribu gambar pemandangan dari seluruh dunia yang terbagi ke dalam 6 kelas:
1. 🏢 Buildings
2. 🌲 Forest
3. 🧊 Glacier
4. ⛰️ Mountain
5. 🌊 Sea
6. 🛣️ Street

---

## 🧠 Struktur Model & Arsitektur
Model CNN dibangun menggunakan framework TensorFlow/Keras (`Sequential`) dengan mengimplementasikan metode **Transfer Learning**. Arsitektur dasarnya menggunakan `MobileNetV2` (dengan bobot dari *ImageNet*) yang dirangkai dengan susunan lapisan kustom:

- `MobileNetV2` *(Base Model, frozen weights untuk mempercepat komputasi)*
- Layer `Conv2D` dan `MaxPooling2D` untuk ekstraksi fitur lanjutan tingkat tinggi.
- Layer `Flatten` untuk meratakan tensor.
- Layer `Dense` dengan aktivasi ReLU dan `Dropout` (0.5) untuk regularisasi agar model tidak mengalami *overfitting*.
- Layer `Dense` (Output) dengan aktivasi Softmax untuk klasifikasi 6 kategori.

> **💡 Pencapaian:**
> Pendekatan *Transfer Learning* ini terbukti sangat ampuh. Model mampu mencapai target akurasi **> 95%** dengan mudah dan stabil, baik pada *Training Set* maupun *Validation Set*, yang artinya melampaui standar kelulusan terbaik!

---

## ⚙️ Syarat Menjalankan Proyek
Semua library yang dibutuhkan dapat diinstal melalui `requirements.txt`.
```bash
pip install -r requirements.txt
```
> **Catatan**: Untuk mengunduh dataset secara otomatis di dalam *notebook*, Anda akan diminta memasukkan kredensial Kaggle (`username` dan `key` dari file `kaggle.json` Anda).

---

## 📦 Ekspor Model
Untuk memudahkan tahap implementasi *(deployment)* ke berbagai platform (Mobile, Web, IoT), model yang telah dilatih dengan akurasi tinggi diekspor ke dalam tiga format siap pakai:
- **SavedModel**: Format standar TensorFlow (direktori `saved_model/`)
- **TF-Lite**: Format ringan untuk perangkat Mobile/Android/IoT (direktori `tflite/`)
- **TFJS**: Format untuk di-*deploy* langsung di browser web (direktori `tfjs_model/`)
