# Proyek UAS — Arsitektur Komputer dan Sistem Operasi
**Perbandingan Performa Konkurensi & Paralelisme: Sequential vs Threading vs Multiprocessing vs Asyncio**

## Identitas Kelompok 10
* **Abdurrohman Dzaky Robbani** (`26031554089`)
* **Agatha Kristinawati Himawan** (`26031554127`)
* **Fahri Musyafa** (`26031554180`)

## Metadata Eksperimen
* **ID Konfigurasi:** `2eb216ab`
* **Sidik Hipotesis:** `57c92bae5ba4`
* **Lingkungan Eksekusi:** Linux (WSL2 Ubuntu), Python 3.14.4

## Ringkasan Berkas
* `Proyek_Arsitektur_Komputer_SO.ipynb` — Notebook utama berisi seluruh tahapan eksperimen, pengukuran, visualisasi, dan evaluasi hipotesis.
* `tugas.py` — Modul pengolahan citra Python murni (*Grayscale* ITU-R BT.601, *Box Blur* 3×3, dan *Thresholding*).
* `grafik1_speedup.png` — Kurva *speedup* tiap varian pada beban *I/O-bound* (W1) dan *CPU-bound* (W2).
* `grafik2_cpu_per_core.png` — Perbandingan utilisasi CPU per *core* antara *Threading* (V2) dan *Multiprocessing* (V3).
* `grafik3_context_switch.png` — Perbandingan jumlah *voluntary* dan *involuntary context switch* antar-varian.
* `hasil_mentah.csv`, `konfig_kelompok.json`, `hipotesis.json`, `referensi_2eb216ab.json` — Data mentah dan berkas verifikasi integritas eksperimen.
