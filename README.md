# Prediksi Peraih Medali Internasional dari Atlet PON dengan GNN

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![PyTorch Geometric](https://img.shields.io/badge/PyTorch%20Geometric-GNN-EE4C2C?logo=pytorch&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

## Overview

Proyek ini membangun *knowledge graph* prestasi atlet Indonesia dari data PON dan ajang multi-event internasional (SEA Games, Asian Games, Olimpiade), lalu memakai **Graph Neural Network (GNN)** untuk memprediksi atlet PON yang akan meraih medali di event internasional berikutnya.

Hasil model dibaca sebagai **daftar prioritas atlet per event**, bukan sebagai penentu seleksi.

## Data

- **21.121** rekaman medali PON (12.072 atlet) dan **3.696** rekaman medali internasional (2.012 atlet, 246 event), diambil dari Wikipedia.
- Kandidat untuk setiap event internasional adalah peraih medali PON pada kelompok cabang yang sama sebelum tahun event tersebut.
- **1.869** pasangan (atlet, event) bermedali, **1.397** di antaranya masuk sebagai positif pada kandidat.
- Data dibagi berdasarkan waktu agar tidak ada kebocoran informasi dari masa depan: latih 2017–2021, validasi 2022–2023, uji 2024–2025.

## Graf

| Komponen | Isi |
|---|---|
| Simpul | Atlet (12.072), Event PON (228), Event Internasional (246) |
| Relasi pesan | `MENANG_DI` (atlet → event PON), dengan atribut emas, perak, perunggu |
| Relasi target | `MERAIH_MEDALI_DI` (atlet → event internasional), hanya untuk prediksi |
| Atribut simpul | Provinsi dan cabang olahraga (embedding, hanya dipakai GNN) |

Graf dibangun per *snapshot* (PON ≤2016, ≤2021, ≤2024) sehingga model hanya melihat riwayat yang sudah terjadi sebelum event yang diprediksi.

## Model

- **MLP (fitur polos)**: pembanding tanpa graf, 10 fitur riwayat prestasi.
- **MLP + kebaruan**: pembanding tanpa graf dengan tambahan fitur kebaruan prestasi.
- **GNN**: `HeteroConv` + `GraphConv` 2 lapis, dengan skip connection, lalu decoder untuk skor pasangan (atlet, event).
- **Ablasi**: GNN tanpa relasi graf, untuk melihat seberapa besar manfaat struktur graf.

Pelatihan memakai BCE loss, Adam, *negative sampling* 1:5, dan *early stopping* pada AP validasi. Semua hasil dirata-ratakan dari 5 seed.

## Hasil 

Pada data uji (rata-rata 5 seed):

| Model | AP | Hits@10 | MRR |
|---|---|---|---|
| MLP (fitur polos) | 0,118 | 0,704 | 0,353 |
| MLP + kebaruan | 0,160 | 0,616 | 0,349 |
| **GNN** | **0,164** | **0,812** | **0,407** |
| Acak | 0,050 | 0,424 | - |

## Temuan Utama

- Riwayat prestasi (jumlah dan kebaruan medali PON) adalah sinyal terkuat, sehingga MLP tanpa graf pun sudah cukup kompetitif.
- GNN setara MLP + kebaruan pada AP, tetapi lebih baik pada kualitas daftar teratas (Hits@10, Recall@10, MRR).
- 10 atlet teratas GNN memuat minimal satu peraih medali pada sekitar 80% event uji (acak 42%).
- Relasi graf memberi tambahan kecil, paling jelas pada MRR.
- Keunggulan GNN tidak merata: lebih baik pada 21 dari 50 event, MLP + kebaruan pada 19 event, sisanya sama.

## Cara Menjalankan

1. Unggah data mentah ke Google Drive di folder `Dataset_Graf/data`.
2. Buka `Project_GSD_Klp8.ipynb` di Google Colab.
3. Jalankan semua sel (**Runtime → Run all**).

Pustaka utama: `torch`, `torch_geometric`, `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `networkx`, `openpyxl`.

## Lisensi Data

Data berasal dari Wikipedia (CC BY-SA 4.0) melalui MediaWiki API.
