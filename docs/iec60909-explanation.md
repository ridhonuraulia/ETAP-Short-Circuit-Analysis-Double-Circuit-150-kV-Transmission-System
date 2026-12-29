# Bagaimana Short-Circuit Bekerja pada Sistem Transmisi 150 kV (IEC 60909)

Dokumen ini menjelaskan konsep dasar di balik angka hasil simulasi ETAP di `results/summary-base-iec60909.pdf`.

## 1. Tahapan Waktu Arus Gangguan

1. **Pre-Fault:** Sistem bekerja normal, arus mengalir seimbang dari `Gen1` & `Gen2` melalui dua jalur paralel (`Line 1A` dan `Line 1B`) menuju `Bus3`.
2. **Sub-Transient ($I''_k$ & $i_p$):** Sesaat setelah gangguan terjadi (siklus pertama), fluks rotor generator dan motor induksi (`Mtr1`) melawan perubahan mendadak sehingga arus melonjak tinggi. Nilai puncak $i_p$ menentukan *making capacity* pemutus tenaga (CB).
3. **Transient → Steady-State ($I_k$):** Setelah komponen DC meluruh dan reaktansi generator naik dari $X''_d$ ke $X_d$, arus gangguan turun ke nilai tunak $I_k$.
   - Contoh nyata pada data `Bus5` (terminal `Gen1`): `I"k` = **`17.809 kA`** → `ip` = **`47.346 kA`** → turun menjadi `Ik` = **`7.829 kA`**.

## 2. Pengaruh Impedansi Urutan ($Z_1, Z_2, Z_0$)

Pada standar **IEC 60909**, analisis gangguan tak simetris menggunakan **Komponen Simetris**:
- **3-Phase Fault:** hanya dibatasi oleh $Z_1$:
  $$I''_{k3\phi} = \frac{c \cdot U_n}{\sqrt{3} \cdot Z_1}$$
- **Single Line-to-Ground (LG):** melibatkan ketiga urutan ($Z_1 + Z_2 + Z_0$):
  $$I''_{k1\phi} = \frac{\sqrt{3} \cdot c \cdot U_n}{Z_1 + Z_2 + Z_0}$$

**Kenapa di `Bus1` arus LG (`2.116 kA`) lebih besar daripada 3-Phase (`1.735 kA`)?**
Karena pada `Bus1`, impedansi urutan nol ($Z_0 = 23.282\ \Omega$) **lebih kecil** dari impedansi urutan positif ($Z_1 = 54.915\ \Omega$) akibat pentanahan *solid* sisi 150 kV pada `T-G1` dan `T-G2`. Ketika $Z_0 < Z_1$, penyebut $(Z_1 + Z_2 + Z_0)$ menjadi lebih kecil daripada $3 Z_1$, sehingga arus gangguan 1 fasa ke tanah melampaui 3-fasa.

## 3. Aliran Arus Dua Arah & Motor Backfeed di `Bus4`

Saat gangguan terjadi di **`Bus4`** (tengah `Line 1A`):
- Sumber kiri (`Bus1`) menyuplai arus gangguan secara langsung melalui separuh atas `Line 1A` (15 km).
- Sebagian arus lain dari `Bus1` memutar melewati jalur paralel sehat **`Line 1B` (30 km)** → **`Bus2`** → masuk ke `Bus4` dari arah bawah (15 km).
- Motor induksi **`Mtr1`** (20 kV) mengalami kehilangan tegangan terminal seketika sehingga energi kinetik rotornya mengubahnya sementara menjadi generator (*motor backfeed*) yang ikut menyumbang arus ke arah `Bus2` dan `Bus4`.
