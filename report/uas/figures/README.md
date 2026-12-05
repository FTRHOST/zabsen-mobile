# Petunjuk Tangkapan Layar — Laporan UAS Z-Absen

Folder ini menampung seluruh gambar yang dipakai oleh
`laporan-uas-zabsen.tex`. Dokumen memakai perintah `\screenshot` dan
`\shotsmall`, yang akan menampilkan **kotak placeholder** selama berkas dengan
nama yang diminta belum ada. Setelah Anda menyimpan berkas dengan nama yang
tepat di folder ini, kompilasi ulang akan otomatis menampilkan gambar asli.

## Cara Mengisi

1. Ambil tangkapan layar dari aplikasi yang **benar-benar berjalan**
   (mobile Android/iOS atau dashboard web). Jangan memakai mockup/rekaan.
2. Simpan sebagai PNG (disarankan) dengan nama **persis** seperti tabel di bawah.
3. Tempatkan langsung di folder `report/uas/figures/` (bukan di subfolder).
4. Kompilasi ulang dari `report/uas/`:
   `latexmk -pdf laporan-uas-zabsen.tex`
5. Bila gambar terlalu besar/kecil, atur opsi lebar pada pemanggilan di
   `sections/02-bab2.tex`, misalnya `\shotsmall[0.42\linewidth]{...}`.

## Daftar Berkas

| No | Nama berkas | Isi yang diambil | Letak di laporan |
|----|-------------|------------------|------------------|
| 00 | `00-hero.png` | Tangkapan layar utama aplikasi (halaman Absen) untuk sampul | Sampul |
| 01 | `01-splash.png` | Splash screen / video pembuka | Bab 2 — Splash |
| 02 | `02-login.png` | Halaman login dengan nama pengguna, kata sandi, teks bantuan | Bab 2 — Login |
| 03 | `03-dashboard-absen.png` | Halaman Absen: sapaan, jam, status radius, peta, riwayat hari ini | Bab 2 — Dashboard Absen |
| 04 | `04-gps-radius.png` | Dialog/indikator saat berada di luar radius kantor | Bab 2 — Validasi GPS |
| 05 | `05-face-scan.png` | Dialog pemindaian wajah (kamera + panduan posisi) | Bab 2 — Wajah |
| 06 | `06-tipe-absen.png` | Bottom sheet pilihan tipe absen | Bab 2 — Tipe Absen |
| 07 | `07-form-cuti.png` | Formulir pengajuan cuti/izin/sakit | Bab 2 — Form Cuti |
| 08 | `08-riwayat-cuti.png` | Riwayat pengajuan dan status/pembatalan | Bab 2 — Riwayat Cuti |
| 09 | `09-kalender.png` | Kalender kehadiran bulanan + ringkasan | Bab 2 — Kalender |
| 10 | `10-profil.png` | Halaman profil, ubah sandi, daftar ulang wajah | Bab 2 — Profil |
| 11 | `11-admin-dashboard.png` | Dashboard web HR/Admin (kartu + grafik tren) | Bab 2 — Dashboard Web |
| 12 | `12-admin-kantor.png` | Kelola kantor: peta, radius, tipe absen | Bab 2 — Kelola Kantor |
| 13 | `13-admin-karyawan.png` | Data karyawan: filter, kartu, aksi | Bab 2 — Data Karyawan |
| 14 | `14-admin-rekap-absensi.png` | Rekap absensi per tanggal / detail harian | Bab 2 — Rekap Absensi |
| 15 | `15-admin-tipe-absen.png` | Master tipe absen (jam mulai, terlambat, tutup) | Bab 2 — Master Tipe |
| 16 | `16-admin-cuti.png` | Rekap cuti, master jenis cuti, form builder | Bab 2 — Rekap Cuti |
| 17 | `17-admin-export.png` | Halaman ekspor data dan opsi media | Bab 2 — Ekspor |
| 18 | `18-admin-cetak-gaji.png` | Cetak form gaji mingguan (timesheet) | Bab 2 — Cetak Gaji |
| 19 | `19-admin-pengaturan.png` | Pengaturan aplikasi: identitas, pengumuman, toggle | Bab 2 — Pengaturan |
| 20 | `20-admin-backup.png` | Panel backup modular / backup penuh / restore | Bab 2 — Backup |
| 21 | `21-telegram.png` | Notifikasi pengajuan yang diterima di grup Telegram | Bab 2 — Telegram |

## Saran Pengambilan Gambar

- Gunakan orientasi dan resolusi yang konsisten. Tangkapan layar ponsel
  portrait (misalnya 1080×2340) cocok untuk kolom `\shotsmall`.
- Untuk dashboard web, ambil area konten utama saja (browser chrome boleh
  dipotong) agar tabel tetap terbaca saat dicetak.
- Jangan menampilkan kata sandi, token, atau data pribadi sensitif. Ganti nama
  atau nomor HP bila perlu.
- Pastikan teks pada gambar tidak terlalu kecil. Bila perlu, ambil per panel
  daripada seluruh halaman.
- Format `PNG`, `JPG/JPEG`, atau `PDF` didukung oleh `graphicx`.
- Bila sebuah gambar belum tersedia, biarkan placeholder. Jangan menambahkan
  gambar dari aplikasi lain karena akan menyesatkan pembaca.

## Catatan Teknis

- Perintah di dokumen: `\screenshot[lebar]{figures/nama.png}{keterangan}{label}`
  dan `\shotsmall[lebar]{...}{...}{...}`.
- `\shotsmall` memakai lebar default `0.38\linewidth` agar dua gambar bisa
  berdampingan secara visual, tetapi tetap ditampilkan satu per satu.
- `\screenshot` memakai lebar default `0.90\linewidth` dan tinggi maksimum
  `12.2cm`, dengan rasio dipertahankan (`keepaspectratio`).
- Semua gambar masuk ke Daftar Gambar otomatis melalui `\caption`.
