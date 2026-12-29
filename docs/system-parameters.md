# System Parameters (ETAP Input Reference)

Standar jaringan: **50 Hz**, **Metric (km, °C)**, analisis hubung singkat **IEC 60909**.

## 1. Generator (`Synchronous Generator`)

| ID | Tipe / Rotor | Mode | Rating | kV | PF | $X''_d$ (%) | $X'_d$ (%) | $X_d$ (%) | $X_2$ (%) | $X_0$ (%) | $X/R$ |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Gen1 (PLTA)** | Hydro / Salient-Pole | Swing | 40 MVA / 34 MW | 13.8 | 0.85 | 18 | 28 | 110 | 20 | 8 | 25 |
| **Gen2 (PLTU)** | Steam Turbo / Round-Rotor | Voltage Control | 50 MVA / 42.5 MW | 15.75 | 0.85 | 15 | 23 | 180 | 16 | 6 | 40 |

## 2. Transformator (`2-Winding Transformer`)

| ID | Fungsi | Rating | Primer / Sekunder | Vector Group | %Z | $X/R$ | Zero-Seq $X/R$ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **T-G1** | Step-Up (`Gen1`) | 45 MVA | 13.8 / 150 kV | `YNd11` | 10.0 | 18 | 18 |
| **T-G2** | Step-Up (`Gen2`) | 55 MVA | 15.75 / 150 kV | `YNd11` | 11.0 | 20 | 20 |
| **T1** | Step-Down (`Bus2`→`Bus3`) | 60 MVA | 150 / 20 kV | `Dyn11` / `YNyn0` | 12.5 | 20 | 20 |

## 3. Jalur Transmisi (`ACSR Hawk 240 mm²`, 50 Hz)

Mode input ETAP: **User-Defined**, satuan **Ohms per 1 km**.

| Parameter | Nilai per km | Total 30 km (`Line 1B`) | Total 15 km (segmen `Line 1A`) |
| :--- | :---: | :---: | :---: |
| **$R_1 = R_2$** | $0.120\ \Omega/\text{km}$ | $3.60\ \Omega$ | $1.80\ \Omega$ |
| **$X_1 = X_2$** | $0.398\ \Omega/\text{km}$ | $11.94\ \Omega$ | $5.97\ \Omega$ |
| **$R_0$** | $0.360\ \Omega/\text{km}$ | $10.80\ \Omega$ | $5.40\ \Omega$ |
| **$X_0$** | $1.250\ \Omega/\text{km}$ | $37.50\ \Omega$ | $18.75\ \Omega$ |
| **$Y_1$** (opsional) | $2.80\ \mu\text{S/km}$ | $84.0\ \mu\text{S}$ | $42.0\ \mu\text{S}$ |

## 4. Beban di `Bus3` (20 kV)

| ID | Jenis | Rating | kV | `%PF` / `%Eff` | Catatan Short-Circuit |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Load1** | Static Load | 25 MVA | 20 | PF 85% lag | Tidak menyumbang arus *fault* |
| **Mtr1** | Induction Motor | 10 MW | 20 | PF 88% / Eff 95% | LRC 600%, $X'' \approx 16.67\%$, $X''/R = 15$ |

## 5. Circuit Breaker (`HVCB`)

Semua pemutus tenaga menggunakan **High-Voltage Circuit Breaker (HVCB)** karena seluruh level tegangan berada di atas 1 kV.
- Sisi 13.8 kV / 15.75 kV (`CB1`, `CB5`): `Rated kV = 24 kV`, `Rated Amp = 2000–2500 A`, `Breaking = 40 kA`.
- Sisi 150 kV (`CB3`, `CB6`–`CB9`): `Rated kV = 170 kV`, `Rated Amp = 1250–2000 A`, `Breaking = 40 kA`.
