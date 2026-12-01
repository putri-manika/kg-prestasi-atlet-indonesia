# Knowledge Graph Prestasi Olahraga Indonesia

Proyek UAS Graf Sains Data

## Judul
Penerapan Graph Neural Network untuk Link Prediction Transisi Atlet PON ke Peraih Medali Multi-Event Internasional pada Knowledge Graph Prestasi Olahraga Indonesia

## Ringkasan
Membangun knowledge graph heterogen dari data peraih medali PON (2012, 2016, 2021, 2024) dan multi-event internasional (SEA Games, Asian Games, Olimpiade 2017-2025), lalu memprediksi atlet PON yang akan meraih medali di event internasional dengan GNN. Pembagian data berdasarkan waktu.

## Sumber data
Wikipedia berbahasa Indonesia dan Inggris, diambil lewat MediaWiki API pada 1 Desember 2026. Lisensi teks CC BY-SA. Data pendukung dari Wikidata.

## Struktur repositori
- data/raw/ : data mentah hasil pengambilan
- data/processed/ : data bersih (menyusul)
- notebooks/ : notebook pengambilan, pembersihan, EDA, dan pemodelan
- outputs/ : visualisasi mentah
- docs/ : proposal

## Keterbatasan
Data hanya memuat peraih medali. Atlet dicocokkan lewat nama (tanpa ID).
