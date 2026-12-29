# ETAP Short-Circuit Analysis: Double-Circuit 150 kV Transmission System

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Software](https://img.shields.io/badge/ETAP-19.0.1C-orange.svg)
![Standard](https://img.shields.io/badge/Standard-IEC%2060909%20%7C%2050%20Hz-green.svg)

Simulasi dan analisis mekanisme terjadinya serta aliran arus hubung singkat (*short circuit*) pada sistem transmisi **Double-Circuit 150 kV** tipikal jaringan PLN (50 Hz) menggunakan **ETAP 19.0.1C** dengan standar **IEC 60909**.

Projek ini dibuat sebagai dokumentasi edukatif dan portofolio untuk menunjukkan bukan hanya angka arus gangguan (`kA`), tetapi juga *bagaimana* arus gangguan mengalir secara dua arah, bagaimana impedansi urutan ($Z_1, Z_2, Z_0$) memengaruhi hasil, dan mengapa gangguan satu fasa ke tanah (**LG**) dapat melebihi gangguan 3-fasa.

---

## Single-Line Diagram (SLD)

![Skematik Double-Circuit 150 kV](docs/sld-schematic.jpg)

Sistem terdiri dari:
- **Sumber Pembangkit:** `Gen1` (PLTA, 40 MVA / 34 MW, 13.8 kV, *Swing*) & `Gen2` (PLTU, 50 MVA / 42.5 MW, 15.75 kV, *Voltage Control*).
- **Trafo Step-Up:** `T-G1` (45 MVA, 13.8/150 kV) & `T-G2` (55 MVA, 15.75/150 kV), keduanya `YNd11` dengan pentanahan *solid* di sisi 150 kV.
- **Jalur Transmisi Paralel (30 km/sirkit):** Konduktor **ACSR Hawk 240 mm²**, dengan bus bantu **`Bus4`** di tengah `Line 1A` (15 km + 15 km) sebagai titik uji gangguan saluran (`Fault Point F1`).
- **Trafo Step-Down & Beban:** `T1` (60 MVA, 150/20 kV) menyuplai `Load1` (25 MVA, PF 0.85 lag) dan `Mtr1` (10 MW, motor induksi ekuivalen 20 kV).

Detail parameter lengkap tersedia di [`docs/system-parameters.md`](docs/system-parameters.md).

---

## Hasil Simulasi Short-Circuit (IEC 60909)

Sumber laporan asli: [`results/summary-base-iec60909.pdf`](results/summary-base-iec60909.pdf) *(Revision: Base, Config: Normal, $i_p$ dihitung dengan Method C, semua arus dalam rms kA kecuali $i_p$ peak)*.

### 1. Ringkasan Arus Hubung Singkat (`I"k`, `ip`, `Ik`)

| Bus ID | kV | 3-Phase `I"k` (kA) | 3-Phase `ip` (kA) | 3-Phase `Ik` (kA) | LG `I"k` (kA) | LL `I"k` (kA) | LLG `I"k` (kA) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Bus1`** (GI A) | 150.00 | 1.735 | 4.606 | 0.708 | **2.116** | 1.476 | 2.063 |
| **`Bus4`** (Tengah `Line 1A`) | 150.00 | 1.628 | 4.230 | 1.336 | **1.826** | 1.388 | 1.803 |
| **`Bus2`** (GI B) | 150.00 | 1.613 | 4.178 | 1.309 | **1.762** | 1.377 | 1.754 |
| **`Bus3`** (Distribusi) | 20.00 | 8.425 | 21.904 | 6.106 | **9.961** | 7.296 | 9.532 |
| **`Bus5`** (Terminal `Gen1`) | 13.80 | 17.809 | 47.346 | 7.829 | **18.792** | 14.939 | 18.524 |
| **`Bus6`** (Terminal `Gen2`) | 15.75 | 19.187 | 51.715 | 6.682 | **21.851** | 16.195 | 21.272 |

### 2. Impedansi Urutan (*Sequence Impedance*) di Setiap Bus

| Bus ID | kV | $Z_1$ ($\Omega$) | $R_1 + jX_1$ ($\Omega$) | $Z_2$ ($\Omega$) | $Z_0$ ($\Omega$) | $R_0 + jX_0$ ($\Omega$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Bus1`** | 150.00 | 54.915 | $2.448 + j54.860$ | 56.850 | **23.282** | $1.291 + j23.246$ |
| **`Bus4`** | 150.00 | 58.521 | $3.537 + j58.414$ | 60.358 | **37.689** | $5.341 + j37.308$ |
| **`Bus2`** | 150.00 | 59.060 | $3.704 + j58.944$ | 60.796 | **42.526** | $6.691 + j41.996$ |
| **`Bus3`** | 20.00 | 1.508 | $0.090 + j1.505$ | 1.507 | **0.810** | $0.040 + j0.809$ |
| **`Bus5`** | 13.80 | 0.492 | $0.021 + j0.492$ | 0.524 | **0.383** | $0.015 + j0.383$ |
| **`Bus6`** | 15.75 | 0.521 | $0.018 + j0.521$ | 0.548 | **0.304** | $0.008 + j0.303$ |

---

## Temuan Teknis Utama

1. **Arus Gangguan LG Lebih Besar dari 3-Phase di Seluruh Bus**
   Di `Bus1` (150 kV), arus LG (**`2.116 kA`**) lebih tinggi **22%** dibandingkan 3-Phase (**`1.735 kA`**). Penyebabnya terlihat jelas dari tabel impedansi urutan: $Z_0$ (`23.282 Ω`) jauh lebih kecil daripada $Z_1$ (`54.915 Ω`) akibat pentanahan *solid* pada sisi 150 kV trafo `T-G1` dan `T-G2`.
2. **Peredaman Impedansi Jalur Transmisi (dan Efek Jalur Paralel)**
   Saat lokasi gangguan bergeser dari `Bus1` (0 km) ke `Bus4` (15 km) dan `Bus2` (30 km), arus 3-Phase turun bertahap dari `1.735 kA` → `1.628 kA` → `1.613 kA`. Penurunannya relatif landai karena jalur paralel (`Line 1B`) tetap menyalurkan arus dari `Bus1` ke `Bus2` dan `Bus4`.
3. **Lonjakan Puncak (`ip`) vs Arus Tunak (`Ik`)**
   Di terminal generator `Bus5` (13.8 kV) dan `Bus6` (15.75 kV), arus puncak mencapai **`47.346 kA`** dan **`51.715 kA`**, sementara arus *steady-state* (`Ik`) turun ke **`7.829 kA`** dan **`6.682 kA`**. Ini menunjukkan mengapa spesifikasi *making capacity* pemutus tenaga (CB) jauh lebih ketat daripada kapasitas pemutusan jangka panjang.
4. **Skenario Lanjutan di `Bus3` (20 kV)**
   Nilai LG di `Bus3` (`9.961 kA`) saat ini masih lebih besar dari 3-Phase (`8.425 kA`) karena $Z_0$ sisi 20 kV sangat rendah (`0.810 Ω`). Untuk membandingkan praktik lapangan PLN, tambahkan uji kasus `NGR 12 Ω` pada netral sisi 20 kV `T1` di folder `results/`.

Penjelasan teori lengkap tersedia di [`docs/iec60909-explanation.md`](docs/iec60909-explanation.md).

---

## Struktur Direktori

```text
etap-150kv-short-circuit/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── sld-schematic.jpg
│   ├── system-parameters.md
│   └── iec60909-explanation.md
├── etap-project/
│   └── README.md              # Taruh file project ETAP (.OTI / .zip) di sini
└── results/
    ├── README.md              # Daftar screenshot & PDF hasil yang perlu ditambahkan
    └── summary-base-iec60909.pdf
```

---

## Cara Menjalankan Ulang di ETAP

1. Buka file project di folder `etap-project/` menggunakan **ETAP 19.0.1+** (frekuensi `50 Hz`).
2. Masuk ke mode **Load Flow** (`LF`) untuk memastikan semua `CB` berstatus `Closed` dan aliran daya normal.
3. Masuk ke mode **Short-Circuit** (`SC`), buka **Edit Study Case** (ikon koper oranye), pastikan standar **`IEC 60909`**, lalu pilih **`Fault All`** pada tab `Info` untuk menghitung semua bus sekaligus.
4. Klik ikon **`60909`** di toolbar kanan, lalu ekspor laporan melalui **Report Manager** (`Summary`).
5. Untuk melihat panah aliran arus dua arah di tengah jalur transmisi, pilih hanya **`Bus4`** sebagai titik gangguan lalu jalankan ulang **`60909`**.

---

## Lisensi

Didistribusikan di bawah lisensi **MIT** — silakan lihat file [`LICENSE`](LICENSE) untuk detail lengkap.
