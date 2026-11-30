# Penyelesaian Numerik Model SIRD COVID-19 DKI Jakarta

Proyek Metode Numerik (Tahap 2) — Informatika, Fakultas Informatika dan Sains Data, UNS PSDKU Kebumen.

Proyek ini memodelkan penyebaran COVID-19 di DKI Jakarta (3 Maret – 2 Juni 2020) dengan model **SIRD** (Susceptible, Infected, Recovered, Deceased), lalu membandingkan tiga metode numerik untuk menyelesaikan persamaan diferensial biasa (PDB)-nya: **Euler**, **Heun**, dan **Runge-Kutta orde 4 (RK4)**.

## Model

```
dS/dt = -β·S·I/N
dI/dt =  β·S·I/N - (γ + μ)·I
dR/dt =  γ·I
dD/dt =  μ·I
```

- Populasi N = 10.560.000 (BPS, SP2020); langkah h = 1 hari.
- **Skenario A**: β konstan (ξ = 0).
- **Skenario B**: β turun menjadi β·(1 − ξ) sejak PSBB (10 April 2020, t = 40).
- Parameter (β, γ, μ, ξ) diestimasi dari data dengan *least squares*; hasilnya dibandingkan dengan solusi acuan (`scipy.integrate.solve_ivp`).

## Struktur Folder

| Berkas | Isi |
|---|---|
| `DATACOVID.ipynb` | Kode utama (pembersihan data, estimasi parameter, Euler/Heun/RK4, eksperimen, grafik) dan kode lanjutan (tabel iterasi) |
| `data-kasus-positif-covid-19-provinsi-dki-jakarta-tahun-2020-komponen-data.xlsx` | Data kasus positif COVID-19 DKI Jakarta 2020 (sheet `Data`) |
| `hasil/hasil.json` | Seluruh angka yang dipakai di laporan (parameter, galat, R₀, efisiensi, dll.) |
| `hasil/iterasi_{A,B}_{Euler,Heun,RK4}.csv`, `hasil/tabel_iterasi.xlsx` | Tabel iterasi per langkah |
| `hasil/langkah_rinci_*.txt` | Perhitungan rinci langkah demi langkah tiap metode |
| `hasil/g_*.png` | Grafik: data harian, kecocokan model, galat vs waktu, orde & efisiensi |

## Cara Menjalankan

Prasyarat: Python 3 dengan `numpy`, `pandas`, `scipy`, `matplotlib`, `openpyxl`.

1. Buka `DATACOVID.ipynb` di Jupyter dari folder ini (agar berkas Excel terbaca).
2. Jalankan sel pertama (model utama) → menghasilkan `hasil/hasil.json` dan grafik.
3. Jalankan sel kedua (program lanjutan) → menghasilkan tabel iterasi dan langkah rinci.

## Ringkasan Hasil

- Data bersih: 7.465 kasus positif, 2.406 sembuh, 528 meninggal (hingga 2 Juni 2020).
- Skenario A: β = 0,1404; γ = 0,0387; μ = 0,0117; R₀ ≈ 2,79.
- Skenario B: β = 0,2023; γ = 0,0097; μ = 0,0036; ξ = 0,8836.
- Urutan akurasi: **RK4 > Heun > Euler**. Pada uji puncak epidemi (h = 1), galat relatif puncak I: Euler ≈ 1,82%; Heun ≈ 0,022%; RK4 ≈ 1×10⁻⁶ %.
- Dari sisi efisiensi, RK4 hanya butuh 364 evaluasi fungsi (h = 1), sedangkan Euler memerlukan ±745 ribu evaluasi (h ≈ 0,0001) dan tetap kalah akurat.
