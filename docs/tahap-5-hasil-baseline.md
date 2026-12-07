# Tahap 5 – Hasil dan Pengujian Baseline RS Sehat Sentosa

Status: hasil simulasi (bukan data RS nyata). Semua parameter adalah data asumsi.
Revisi 7 Des 2026 (dua kali, atas permintaan penyusun): (1) kedatangan rawat jalan diubah dari pola puncak pagi menjadi merata; (2) ditambah poli sore. Semua angka di bawah sudah dihitung ulang.

## Pengaturan
- Simulasi kejadian diskret, 40 hari, warm-up 10 hari (data dibuang), 10 replikasi (benih 12345 + 101·i).
- Kapasitas: loket 2, dokter poli pagi 3 (08.00–14.00) dan sore 2 (15.00–20.00), keduanya lembur sampai pasien terdaftar habis; perawat triase 1, dokter IGD 1, tempat tidur IGD 6, analis lab 2, apoteker 2, kasir 1, tempat tidur rawat inap 30.
- Kedatangan: poli pagi 65/hari (pendaftaran 08.00–13.30), poli sore 25/hari (15.00–19.30), keduanya Poisson homogen; IGD 1,5/jam Poisson 24 jam (merah 10%, kuning 30%, hijau 60%).
- Pergantian sesi poli: jumlah dokter berganti; pasien yang sedang diperiksa tidak dihentikan.

## Hasil Baseline (rata-rata ± setengah lebar CI 95%, 10 replikasi)
| Indikator | Nilai |
|---|---|
| Utilisasi dokter poli (jam bertugas) | 65,5% ± 0,7 |
| Tunggu rata-rata poli | 5,7 ± 0,6 menit |
| Utilisasi dokter IGD | 73,7% ± 1,6 |
| Tunggu dokter IGD (semua kelas) | 50,1 ± 4,3 menit |
| Tanggap dokter IGD merah / kuning / hijau | 26,1 ± 6,0 / 38,8 ± 5,8 / 109,4 ± 31,7 menit |
| BOR rawat inap | 82,5% ± 2,9 |
| Pasien IGD dirawat yang tertahan (boarding) | 19,6% ± 8,5 |
| Boarding rata-rata | 81,5 ± 52,3 menit |
| Utilisasi lab / tunggu lab | 41,6% / 18,8 ± 2,3 menit |
| Utilisasi apotek / kasir / loket / triase | 35,0% / 28,9% / 9,3% / 10,8% |
| Waktu di sistem RJ pulang langsung | 56,4 ± 1,8 menit |
| Pasien selesai per hari | 124,8 ± 1,2 (kedatangan ±126/hari) |

## Dampak penambahan poli sore (Baseline merata tanpa sore → dengan sore)
- BOR rawat inap 73,3 → 82,5%; pasien IGD tertahan 6,8 → 19,6%; boarding rata-rata 24 → 82 menit. Penyebab: 25 pasien sore × 4% = +1 admisi/hari, tempat tidur tetap 30.
- Tanggap IGD merah 24,9 → 26,1 (tempat tidur IGD lebih lama dipegang pasien boarding).
- Lab utilisasi 33,8 → 41,6%; tunggu poli 6,8 → 5,7 menit.
- Uji tambahan (tidak masuk slide): tempat tidur rawat inap 35 → BOR 70,9%, tertahan 2,9%; 40 → BOR 62,0%, tertahan 0%.

## Skenario S1 (dokter IGD 1 → 2), uji beda berpasangan
- Tanggap merah 26,1 → 8,2; kuning 38,8 → 8,4; hijau 109,4 → 13,7 menit (semua nyata).
- Utilisasi dokter IGD 73,7 → 36,9%; tunggu dokter 50,1 → 3,0 menit.
- Tertahan menunggu kamar 19,6 → 19,2% (tidak nyata); tunggu lab +5%.

## Verifikasi dan validasi
- Uji mesin: 8 kelompok uji (termasuk pergantian dokter poli sore), semua lulus.
- Hukum Little terpenuhi di semua stasiun.
- Dokter IGD vs M/G/1 prioritas non-preemptif: 16 / 30 / 95 menit; simulasi dikurangi triase ±4,6 menit: 21 / 34 / 105 (selisih = tunggu tempat tidur IGD, kini lebih besar karena boarding).
- Rawat inap vs Erlang C (8,35 admisi/hari × 3 hari = beban 25,1; 30 tempat tidur): P(menunggu) 25,5%; simulasi 19,7% semua pasien. Selisih wajar: Erlang C menganggap lama rawat eksponensial, sedangkan model lognormal (CV 0,5) yang lebih seragam.
- Warm-up: hunian rawat inap mencapai 95% rata-rata tunak (24,8) pada hari ke-7; warm-up 10 hari cukup.

## Catatan kritis
- Indikator boarding sangat tidak presisi (CI ±43–64% dari rata-rata).
- Masalah kini dua: IGD (1 dokter) dan rawat inap mendekati penuh. S1 hanya mengatasi yang pertama.
- Lab utilisasi 42% tetapi tunggu ±19 menit: rujukan lab hanya datang pada jam poli.
- Loket (9%), triase (11%), kasir (29%) berkapasitas lebih.
