# Tugas UAS: K-Means, PCA, & Q-Learning

## Identitas Mahasiswa
- **Nama:** Yuan Kanezar
- **NIM:** 241011402720
- **Kelas:** Reg C
- **RANDOM_STATE:** 20

## Ringkasan Hasil
- **Bagian A – K-Means Clustering (`Kopi_Data.csv`, 120 data):**
  - Jumlah cluster terpilih: **K = 4** (inertia terbaik `23.6910`, silhouette score tertinggi `0.6325`).
  - Terbentuk 4 segmen pelanggan: *Pelanggan Menengah Reguler*, *Pelanggan Harian Hemat*, *Pelanggan Sesekali Belanja Rendah*, dan *Pelanggan Belanja Besar*.
  - Prediksi pelanggan baru (`P1`–`P5`) menempatkan `P1` ke Cluster 1, `P2` ke Cluster 2, `P3` ke Cluster 3, `P4` ke Cluster 0, dan `P5` ke Cluster 3 (dengan selisih jarak dua centroid terdekat terkecil pada `P5` sebesar `0.1689`).
- **Bagian B – PCA + K-Means (`Smartphone_Data.csv`, 120 data, 7 fitur):**
  - Dua komponen utama (`PC1` = `44.52%`, `PC2` = `34.43%`) menyimpan **78.95%** varians (`85.81%` jika memakai 3 komponen).
  - Jumlah cluster terpilih pada ruang PCA: **K = 4** (inertia `57.9853`, silhouette score `0.7091`), selaras penuh (`0` perbedaan anggota) dengan clustering pada 7 fitur ter-scaling melalui `pd.crosstab`.
  - Prediksi smartphone baru (`H1`–`H4`) setelah scaling → PCA → K-Means menempatkan `H1` ke Cluster 1, `H2` ke Cluster 3, `H3` ke Cluster 0, dan `H4` ke Cluster 2.
- **Bagian C – Q-Learning (`Maze_Map.csv`, ukuran `7 x 9`):**
  - *Random agent* (1.000 episode) berakhir di `hole` sebanyak 932 kali, `goal` 43 kali, dan `time out` 25 kali.
  - Dengan `alpha=0.1`, `gamma=0.9`, `epsilon_decay=0.99`, `mud_reward=-10`, rata-rata total reward meningkat dari `-48.50` (50 episode pertama) menjadi `10.24` (50 episode terakhir).
  - Jalur greedy (`agent.play`) menempuh **10 langkah** dengan total reward **11.0** tanpa melewati sel lumpur `(3, 1)`.
  - Pada eksperimen reward lumpur (`-1`, `-2`, `-5`, `-10`), agent melewati lumpur (8 langkah) saat reward `-1` dan `-2`, lalu memutar tanpa lumpur (10 langkah) saat reward `-5` dan `-10`.
- **Bagian D & Bonus:**
  - Meliputi penjelasan konsep utama machine learning/reinforcement learning serta perbandingan implementasi NumPy dengan `scikit-learn`.