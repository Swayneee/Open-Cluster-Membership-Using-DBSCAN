# Open Cluster Membership Analysis: 5D DBSCAN on Gaia DR4

Proyek analisis keanggotaan (*membership*) gugus bintang terbuka menggunakan algoritma **DBSCAN 5D** (`ra`, `dec`, `parallax`, `pmra`, `pmdec`) pada data **Gaia DR4**. Studi ini membandingkan dua rezim evolusi dinamis gugus:
* **NGC 2244** — Gugus muda (< 100 Myr) dekat bidang Galaksi.
* **NGC 2243** — Gugus tua (> 1 Gyr) yang telah relaksasi dinamis.

## Alur Pengerjaan
1. **Pre-processing Data:** Pengambilan data Gaia DR4 (radius $2\times r_{\max}$ berbasis katalog Cantat-Gaudin & Anders 2020) dengan pembelahan pita deklinasi otomatis, filter kualitas astrometri (`ruwe < 1.4`, SNR paralaks $\ge 3$, error *proper motion* $< 1$ mas/yr), serta normalisasi Z-score berbasis median.
2. **Clustering 5D DBSCAN:** Estimasi parameter awal `eps` via metode *k-distance knee* dan pemilihan klaster target di sekitar pusat gugus.
3. **Tuning Hyperparameter & Validasi:** Evaluasi *2D Grid Search* dan *Fine Grid Heatmap* menggunakan Silhouette Score, Davies-Bouldin Index (DBI), Mean Nearest Neighbour (MNN), dan Modified Silhouette Score (MSS 5D/3D), serta analisis *over-clustering* vs *under-clustering*.
4. **Isochrone Fitting (CMD):** Fitting diagram warna-magnitudo ($G$ vs $G_{\mathrm{BP}}-G_{\mathrm{RP}}$) menggunakan model **PARSEC v1.2S** (Huber loss + koreksi *parallax zero-point* $+0.025$ mas) dan estimasi ketidakpastian via *bootstrap* untuk menentukan usia ($\log t$), jarak ($d$), dan ekstingsi ($A_V$).
5. **Perbandingan Literatur:** Membandingkan hasil astrometri dan parameter fisis terhadap **Raja et al. (2024)**, **Cantat-Gaudin & Anders (2020)**, dan **Hunt & Reffert (2023)**.

## Pustaka Utama
`numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn`, `astropy`, `astroquery`
