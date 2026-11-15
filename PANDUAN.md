# Panduan Ringkas — Sistem Sijil Berhenti Sekolah SK Bukit Tongkat V1.0

## Membuka sistem
Buka `index.html` dalam **Google Chrome** (klik dua kali). Perlukan internet pada kali pertama kerana 3 pustaka dimuatkan daripada cdnjs (Papa Parse 5.4.1, jsPDF 2.5.1, html2canvas 1.4.1). Fail: `index.html`, `style.css`, `script.js`.

## Aliran kerja
1. **Dashboard → MUAT TURUN TEMPLAT CSV MURID** → fail `TEMPLAT_SIJIL_BERHENTI_SKBT.csv` (31 lajur, 100 baris kosong, UTF-8 BOM) terus dimuat turun.
2. Buka dalam Excel / Google Sheets. **Format lajur `NO_KAD_PENGENALAN`, `NO_SIJIL_LAHIR` dan semua lajur tarikh sebagai *Text* sebelum menaip** (elak `1.5E+11` dan sifar hilang). Tarikh: `DD/MM/YYYY`. Baris lebih 100 boleh ditambah.
3. Simpan sebagai **CSV UTF-8**. Jangan ubah / buang tajuk lajur.
4. **Import CSV Murid → UPLOAD CSV MURID** → **SEMAK DATA** → semak jadual (ralat, belum lengkap, pendua; klik *Betulkan* untuk membetulkan baris) → **IMPORT DAN SIMPAN**.
5. **Jana Sijil** → pilih kelas & bilangan (1 / 5 / 10 / 20 / 30 / 50 / semua lengkap / tersuai) → **PILIH MURID**. Atau pilih murid dengan checkbox di **Data Murid** (hanya murid lengkap boleh dipilih).
6. **PRATONTON SIJIL DIPILIH** → navigasi sebelum/seterusnya atau pilih nama (anak panah kiri/kanan juga berfungsi).
7. **CETAK SIJIL DIPILIH** atau **MUAT TURUN PDF DIPILIH**. Paparan *Pengesahan Cetakan Sijil* muncul dahulu (BATAL / PRATONTON / CETAK SEKARANG).

## Status murid
| Status | Maksud |
|---|---|
| Belum Lengkap | Ada medan wajib kosong (lihat tooltip) |
| Lengkap | Semua medan wajib diisi |
| Sedia Cetak | Lengkap + lulus semakan format (tarikh sah, No. KP bukan format saintifik) |
| Dicetak | Pengguna mengesahkan sijil telah dicetak |
| Semakan Gagal | Lengkap tetapi format tidak sah — tidak boleh dicetak |

Medan wajib dan **nilai lalai** (cth. `TIADA`, `TIDAK BERKENAAN`, `BAIK`, `TAHUN ENAM`, `TAMAT TAHUN 6`) boleh diubah di **Tetapan Sekolah**. Nilai lalai diisi semasa import bagi lajur CSV yang kosong. Medan sumbangan dan jawatan kokurikulum sememangnya pilihan.

## Cetak A4
- Dialog cetakan Chrome: Kertas **A4**, Skala **Default/100%**, Margin **None/Default**, matikan **Headers and footers**.
- Satu sijil = satu halaman. Selepas dialog ditutup, sistem bertanya sama ada sijil benar-benar dicetak — hanya jika anda pilih *Ya* ia ditandakan "Dicetak" (sistem tidak dapat mengesan pencetak sendiri).
- Untuk PDF vektor yang tajam dan kecil: **CETAK SIJIL DIPILIH → Destination: Save as PDF** (ini dialog pelayar, bukan muat turun automatik).

## Muat turun PDF
**MUAT TURUN PDF DIPILIH** menjana satu fail PDF A4 sebenar (sijil dirasterkan ~170 dpi, ±250 KB/halaman; 100 sijil ≈ 25 MB, beberapa saat). Jika pustaka PDF tidak dapat dimuatkan (tiada internet), guna kaedah Save as PDF di atas.

## Edit, padam, eksport
- **Data Murid → Edit**: borang 31 medan + pratonton sijil langsung → **SIMPAN** / **BATAL** / **PRINT** (simpan dan cetak murid itu). Perubahan kekal selepas refresh dan masuk ke eksport CSV.
- **Padam** sentiasa meminta pengesahan. Padam semua data memerlukan menaip `PADAM`.
- **Eksport CSV** (Data Murid / Rekod Sijil) menggunakan skema 31 lajur yang sama dengan templat.

## Logo & tetapan
**Tetapan Sekolah** → UPLOAD LOGO SEKOLAH (PNG/JPG/WebP), laras saiz (mm), maklumat kepala surat, huruf besar, format tarikh. Logo lalai ialah logo yang dipotong daripada gambar rujukan — muat naik fail logo asal beresolusi tinggi untuk hasil cetakan lebih tajam.

## Sandaran & keselamatan data
- Semua data disimpan **hanya** dalam IndexedDB pelayar/peranti ini; tiada data dihantar ke mana-mana pelayan (hanya 3 pustaka dimuat turun daripada CDN).
- Buat **Eksport sandaran JSON** secara berkala. Memadam data pelayar, menukar pelayar/komputer atau mod peribadi akan menghilangkan data.
- Lapisan storan (`STORAN` dalam `script.js`: `dbGetAll/dbPut/dbPutMany/dbDelete/dbClear`) diasingkan supaya mudah diganti dengan Google Sheets + Apps Script kelak.

## Rujukan skema 31 lajur
`NO_SIJIL, NAMA_MURID, NAMA_BAPA_PENJAGA, NO_KAD_PENGENALAN, TARIKH_LAHIR, NO_SIJIL_LAHIR, TEMPAT_LAHIR, BIL_KEMASUKAN_SEKOLAH, TARIKH_MASUK_SEKOLAH, TAHUN_MULA_MULA_MASUK, TAHUN_TERTINGGI_AKHIR, TAHUN_PEPERIKSAAN_UPSR, PENCAPAIAN, KEDATANGAN, SEKOLAH_DAHULU, JAWATAN_KHAS, PASUKAN_BERUNIFORM, JAWATAN_BERUNIFORM, PERSATUAN, JAWATAN_PERSATUAN, SUKAN_PERMAINAN, JAWATAN_SUKAN, SUMBANGAN_1…SUMBANGAN_5, KELAKUAN, TARIKH_BERHENTI, SEBAB_BERHENTI, KELAS`

Rekod pendua dikesan melalui No. KP (atau nama + tarikh lahir jika No. KP kosong). Lajur `KELAS` digunakan untuk penapis/ringkasan dan tidak dicetak pada sijil.
