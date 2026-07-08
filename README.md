# Dimensionality Reduction dengan PCA & t-SNE — Wine Dataset

## Deskripsi Kasus
Tugas ini menerapkan teknik *dimensionality reduction* (PCA dan t-SNE) pada kasus **eksplorasi cluster** jenis anggur. Dataset Wine memiliki 13 fitur kimia hasil analisis terhadap anggur dari 3 kultivar (jenis) berbeda. Karena jumlah fitur terlalu banyak untuk divisualisasikan langsung, PCA dan t-SNE digunakan untuk mereduksi data ke ruang 2D/3D sehingga pola pengelompokan antar jenis anggur dapat dilihat dan dianalisis secara visual.

**Masalah:** Apakah ketiga jenis anggur benar-benar memiliki karakteristik kimia yang berbeda dan membentuk kelompok (cluster) yang terpisah?

**Mengapa dimensionality reduction dibutuhkan:** Dengan 13 dimensi, data tidak bisa diplot secara langsung. Reduksi dimensi memampatkan informasi utama dari 13 fitur menjadi 2-3 dimensi baru yang tetap merepresentasikan variasi/struktur penting dalam data.

## Dataset yang Digunakan
**Wine Dataset** (`sklearn.datasets.load_wine`)
- 178 sampel
- 13 fitur numerik: alcohol, malic_acid, ash, alcalinity_of_ash, magnesium, total_phenols, flavanoids, nonflavanoid_phenols, proanthocyanins, color_intensity, hue, od280/od315_of_diluted_wines, proline
- 3 kelas target: class_0, class_1, class_2 (jenis kultivar anggur)

## Ringkasan Metode
1. **Preprocessing:** Standardisasi fitur menggunakan `StandardScaler` (mean=0, std=1), karena PCA dan t-SNE sensitif terhadap skala data.
2. **PCA (Principal Component Analysis):** Mereduksi data ke 2D dan 3D, menghitung explained variance ratio untuk mengukur seberapa besar informasi asli yang dipertahankan.
3. **t-SNE (t-Distributed Stochastic Neighbor Embedding):** Mereduksi data ke 2D dengan parameter `perplexity=30`, `init='pca'`, untuk mempertahankan struktur tetangga lokal antar sampel.
4. Visualisasi hasil kedua metode menggunakan scatter plot berwarna per kelas, dan perbandingan berdampingan.

## Analisis Hasil

Dataset Wine yang memiliki 13 fitur kimia berhasil direduksi ke ruang 2D/3D menggunakan PCA dan t-SNE, dengan tujuan melihat apakah ketiga jenis anggur (class_0, class_1, class_2) membentuk kelompok yang berbeda secara visual.

Hasil PCA menunjukkan bahwa dua komponen utama (PC1 dan PC2) mampu menjelaskan sebagian besar variansi data, dan ketiga kelas sudah cukup terpisah pada bidang 2D, meskipun terdapat sedikit tumpang tindih antara class_1 dan class_2. Menambahkan komponen ketiga (PC3) pada visualisasi 3D membantu memisahkan titik-titik yang tumpang tindih tersebut sedikit lebih jelas, karena PC3 menangkap variansi tambahan yang tidak tercakup oleh dua komponen pertama.

Sebaliknya, hasil t-SNE menghasilkan tiga cluster yang jauh lebih tegas dan rapat dibandingkan PCA. Hal ini terjadi karena t-SNE secara khusus dirancang untuk mempertahankan struktur tetangga lokal, sehingga sampel-sampel yang serupa dalam ruang berdimensi tinggi akan diposisikan saling berdekatan pada ruang 2D, menghasilkan pemisahan visual yang lebih jelas antar kelas dibandingkan pendekatan PCA yang bersifat linear.

Dari sisi interpretasi, PCA memiliki keunggulan karena sumbu hasilnya (komponen utama) memiliki makna yang dapat ditelusuri kembali ke kombinasi linear dari fitur asli, serta memiliki nilai explained variance yang jelas. t-SNE tidak memiliki interpretasi semacam ini; sumbunya hanya digunakan untuk kepentingan visualisasi, dan hasilnya dapat bervariasi tergantung parameter seperti *perplexity* dan *random state*. Dari sisi komputasi, PCA jauh lebih cepat dan bersifat deterministik, sementara t-SNE lebih lambat, terutama pada dataset besar.

Untuk kasus penggunaan **eksplorasi cluster** pada dataset ini, **t-SNE dinilai lebih sesuai** karena tujuan utamanya adalah melihat sejauh mana data membentuk kelompok secara visual, dan t-SNE terbukti menghasilkan pemisahan cluster yang lebih tajam. Meski demikian, PCA tetap berperan penting sebagai tahap awal eksplorasi karena kecepatannya dan kemampuannya memberikan gambaran variansi global data, bahkan digunakan sebagai inisialisasi (`init='pca'`) sebelum menjalankan t-SNE agar hasilnya lebih stabil.

Secara keseluruhan, kedua metode saling melengkapi: PCA baik digunakan untuk eksplorasi awal dan preprocessing yang cepat serta dapat diinterpretasikan, sementara t-SNE lebih unggul untuk tujuan visualisasi akhir yang menonjolkan struktur cluster secara lebih jelas.

## Struktur Repository
```
├── Wine_PCA_tSNE.ipynb   # Notebook lengkap (Google Colab / Jupyter)
├── pca_2d.png            # Visualisasi PCA 2D
├── pca_3d.png            # Visualisasi PCA 3D
├── tsne_2d.png           # Visualisasi t-SNE 2D
├── pca_vs_tsne.png       # Perbandingan PCA vs t-SNE
└── README.md
```

## Cara Menjalankan
1. Buka `Wine_PCA_tSNE.ipynb` di Google Colab.
2. Jalankan seluruh cell secara berurutan (Runtime > Run all).
3. Semua visualisasi akan otomatis tersimpan sebagai file `.png` di direktori kerja.
