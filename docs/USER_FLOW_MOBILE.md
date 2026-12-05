# Analisis User Flow — Aplikasi Mobile Zabsen (Zieda Absen)

> **Cakupan:** hanya aplikasi mobile Flutter di folder `lib/`.
> Web admin (`web-references-zabsen/`) tidak dibahas sebagai flow internal, hanya sebagai tujuan tautan.
>
> **Sumber analisis:** `lib/main.dart`, `lib/SplashScreen.dart`, `lib/login_page.dart`,
> `lib/auth_session.dart`, `lib/session_actions.dart`, `lib/absen_page.dart`,
> `lib/face_capture_dialog.dart`, `lib/izin_page.dart`, `lib/kalender_page.dart`,
> `lib/profile_page.dart`, `lib/app_config.dart`.

---

## 1. Ringkasan Aplikasi

Zabsen mobile adalah aplikasi presensi karyawan berbasis Flutter yang terhubung langsung
ke Supabase (Auth, Database, Storage, Edge Function). Aplikasi memiliki satu alur utama
setelah login, yaitu **shell dengan 4 tab**:

| Tab | Halaman | Fungsi utama |
|---|---|---|
| Absen | `AbsenPage` (tab internal) | Presensi harian berbasis GPS + face recognition |
| Izin | `IzinPage` | Pengajuan cuti/izin/sakit + riwayat |
| Kalender | `KalenderPage` | Rekap kehadiran bulanan & detail per tanggal |
| Profil | `ProfilePage` | Data akun, ubah password, daftar ulang wajah |

Poin penting:

- Login hanya sekali. Sesi disimpan di `SharedPreferences` dengan key `userLogin`
  dan dipulihkan saat aplikasi dibuka kembali sampai pengguna logout.
- Presensi hanya bisa dilakukan jika **berada di dalam radius kantor** dan
  **wajah sudah terdaftar**.
- Absensi memakai kamera depan melalui `WebView` + `face-api.js` (deteksi wajah,
  countdown 3 detik, perbandingan descriptor 128 dimensi).
- Pengajuan cuti/izin memakai **form dinamis** dari tabel `form_cuti_config`,
  sehingga field dapat berubah tanpa update aplikasi.
- HR/Super Admin hanya mendapat tombol tambahan **Admin** yang membuka dashboard web
  di browser eksternal. Tidak ada fitur admin native di mobile.

---

## 2. Aktor dan Hak Akses

| Aktor | Role di `users.role` | Yang bisa dilakukan di mobile |
|---|---|---|
| Karyawan | `Karyawan` (default) | Absen, ajukan izin/cuti, lihat kalender, ubah profil/wajah |
| HR | `HR` | Semua fitur karyawan + tombol Admin |
| Super Admin | `Super Admin` | Semua fitur karyawan + tombol Admin |

Deteksi admin (case-insensitive):

```dart
role == 'hr' || role == 'super admin'
```

---

## 3. Peta Layar (Screen Map)

```mermaid
flowchart TD
    A["App start<br/>main.dart"] --> B["SplashScreen<br/>video splash"]
    B --> C{"Sesi userLogin<br/>tersedia?"}
    C -- "Tidak" --> D["LoginPage"]
    C -- "Ya" --> E["AbsenPage<br/>shell 4 tab"]

    D -->|"login berhasil"| E
    D -->|"lupa password"| W["WhatsApp Admin<br/>eksternal"]

    E --> T1["Tab 1: Absen"]
    E --> T2["Tab 2: Izin"]
    E --> T3["Tab 3: Kalender"]
    E --> T4["Tab 4: Profil"]

    T1 --> F1["Peta & radius kantor"]
    T1 --> F2["Bottom sheet pilih tipe absen"]
    F2 --> F3["FaceCaptureDialog<br/>kamera + face-api.js"]
    F3 --> F4["Simpan absensi<br/>Supabase"]

    T2 --> I1["Formulir pengajuan dinamis"]
    T2 --> I2["Riwayat pengajuan<br/>bottom sheet"]
    I1 --> I3["Kirim ke tabel cuti"]
    I2 --> I4["Batalkan pengajuan<br/>status Menunggu"]

    T3 --> K1["Kalender bulanan"]
    K1 --> K2["Detail tanggal<br/>bottom sheet"]

    T4 --> P1["Info akun"]
    T4 --> P2["Ubah password"]
    T4 --> P3["Daftar ulang wajah"]

    E -.->|"role HR / Super Admin"| AD["Panel Admin Web<br/>browser eksternal"]
    E -->|"Logout"| D
```

---

## 4. Flow Splash Screen dan Restore Sesi

Splash menampilkan video `assets/video/splash_white.mp4` satu kali. Sambil video
berjalan, aplikasi melakukan dua hal paralel:

1. **Prefetch `app_settings`** (nama aplikasi, logo, subteks login) lalu menyimpannya
   ke cache `cached_app_settings`.
2. **Restore sesi** dari `AuthSession.restore()` dengan timeout 8 detik.

```mermaid
flowchart TD
    S["SplashScreen init"] --> V["Putar video splash"]
    S --> P["Prefetch app_settings<br/>Supabase"]
    P --> PC["Simpan cache<br/>cached_app_settings"]
    S --> R["Restore sesi<br/>AuthSession.restore()"]
    R --> RC{"Ada cache<br/>userLogin?"}
    RC -- "Tidak" --> RN["Return null"]
    RC -- "Ya" --> RS{"Supabase Auth<br/>currentSession ada?"}
    RS -- "Ya" --> RA["Query users by auth_id"]
    RS -- "Tidak" --> RI["Query users by id"]
    RA --> RF{"Profil ditemukan?"}
    RI --> RF
    RF -- "Ya" --> RSV["Simpan ulang cache<br/>return user"]
    RF -- "Tidak, tapi sesi Auth ada" --> RCACHE["Pakai cache lama"]
    RF -- "Tidak, sesi Auth juga tidak ada" --> RCLR["Hapus cache<br/>return null"]
    R --> RERR["Error / offline"] --> RCACHE
    V --> VE{"Video selesai?"}
    VE -- "Ya" --> N["Tunggu 300 ms<br/>+ session future selesai"]
    N --> D{"_restoredUser != null?"}
    D -- "Ya" --> AP["pushReplacement ke AbsenPage"]
    D -- "Tidak" --> LP["pushReplacement ke LoginPage"]
```

Catatan perilaku:

- Restore sesi bersifat **optimistic**: jika jaringan gagal tetapi cache ada,
  pengguna tetap masuk memakai data cache.
- Jika akun sudah dihapus admin dan tidak ada sesi Auth aktif, cache dibersihkan
  dan pengguna diarahkan ke login.
- Self-repair: jika profil ditemukan lewat `id` padahal sesi Auth aktif, aplikasi
  menautkan ulang `auth_id`.

---

## 5. Flow Login

Login memakai **nama pengguna + password**, bukan email. Aplikasi tetap membuat
akun Supabase Auth dengan email dummy agar RLS dan sesi Auth valid.

```mermaid
flowchart TD
    A["Isi Nama Pengguna + Password"] --> B{"Validasi form<br/>kosong?"}
    B -- "Ya" --> B1["Tampilkan error validasi"]
    B -- "Tidak" --> C["Sign out sesi lama"]

    C --> D["Validasi akun"]
    D --> D1["1. RPC link_my_account"]
    D1 --> D2{"Dapat user?"}
    D2 -- "Ya" --> OK["validUser"]
    D2 -- "Tidak" --> D3["2. Query tabel users<br/>ilike nama + eq password"]
    D3 --> D4{"Dapat user?"}
    D4 -- "Ya" --> OK
    D4 -- "Tidak" --> D5{"nama == super admin<br/>dan password == admin123?"}
    D5 -- "Ya" --> D6["Auto-seed Super Admin"] --> OK
    D5 -- "Tidak" --> ERR1["Dialog: Nama Pengguna<br/>atau Password salah"]

    OK --> E["Buat email dummy<br/>namabersih@zieabsen.com"]
    E --> F["signInWithPassword"]
    F --> F1{"Berhasil?"}
    F1 -- "Ya" --> G
    F1 -- "Tidak" --> F2["signUp lalu signIn"]
    F2 --> F3{"Berhasil?"}
    F3 -- "Ya" --> G
    F3 -- "Tidak" --> F4["Coba email unik<br/>nama_id@zieabsen.com"]
    F4 --> G

    G["Update users.auth_id"] --> H["Simpan user ke<br/>SharedPreferences userLogin"]
    H --> I["Dialog Berhasil Login<br/>1,4 detik"]
    I --> J["pushReplacement AbsenPage"]
```

Detail penting:

| Tahap | Perilaku |
|---|---|
| Validasi akun | Prioritas RPC `link_my_account`; fallback query tabel `users` |
| Auto-seed | Akun `Super Admin` / `admin123` dibuat otomatis jika belum ada |
| Supabase Auth | Email dummy dari nama; jika bentrok memakai `nama_id@zieabsen.com` |
| Penyimpanan sesi | Password dihapus dari cache sebelum disimpan |
| Gagal | Dialog "Login Gagal" dengan pesan dari exception |
| Lupa password | Membuka `https://wa.me/+6285293392559` di aplikasi eksternal |
| Loading | Form diganti skeleton berdenyut selama `app_settings` dimuat |

Sumber `app_settings` berlapis: data prefetch splash → cache lokal → network.

---

## 6. Navigasi Utama

`AbsenPage` adalah shell yang menampung 4 halaman memakai `IndexedStack`, sehingga
state tiap tab dipertahankan saat berpindah.

```mermaid
flowchart LR
    Shell["AbsenPage<br/>IndexedStack"] --> Absen
    Shell --> Izin
    Shell --> Kalender
    Shell --> Profil
    Nav["BottomNavigationBar"] -->|"index 0"| Absen
    Nav -->|"index 1 + reload()"| Izin
    Nav -->|"index 2 + reload()"| Kalender
    Nav -->|"index 3 + reload()"| Profil
```

| Aksi | Efek |
|---|---|
| Buka tab Izin | `IzinPageState.reload()` |
| Buka tab Kalender | `KalenderPageState.reload()` |
| Buka tab Profil | `ProfilePageState.reload()` + sinkronisasi nama/role ke header |
| Pull to refresh | Tersedia di Izin, Kalender, Profil |

Header tiap tab (selain tab Absen yang memakai hero header) menampilkan
`ZIEDA ABSEN`, sapaan pengguna, tombol **Admin** (kondisional), dan **Logout**.

---

## 7. Flow Absensi

### 7.1 Inisialisasi Tab Absen

```mermaid
flowchart TD
    A["AbsenPage initState"] --> B["Baca userLogin dari cache"]
    B --> C["Set userId, nama, cabang, role"]
    C --> D["Load riwayat absensi hari ini"]
    A --> E["Query tabel kantor"]
    E --> F["Pilih kantor yang namanya<br/>sama dengan cabang user"]
    F --> G["Set lat, lng, radius, nama kantor"]
    E --> H["Deteksi GPS pengguna"]
    H --> I{"GPS aktif &<br/>izin diberikan?"}
    I -- "Tidak" --> J["Snackbar / berhenti"]
    I -- "Ya" --> K["Hitung jarak<br/>Geolocator.distanceBetween"]
    K --> L["_isInsideRadius =<br/>jarak <= radius"]
    G --> M["Peta digeser ke kantor"]
    L --> N["Peta digeser ke posisi user"]
```

Jika daftar `kantor` kosong atau gagal dimuat, aplikasi tetap menampilkan peta
dengan koordinat default dan radius 100 m.

### 7.2 Aturan Tipe Absen (State Machine)

Urutan absen ditentukan dari riwayat `absensi` hari ini.

```mermaid
stateDiagram-v2
    [*] --> BelumMasuk
    BelumMasuk --> SudahMasuk: Absen Masuk
    SudahMasuk --> Istirahat: Istirahat
    Istirahat --> SudahMasuk: Istirahat Masuk
    SudahMasuk --> IzinKeluar: Izin Keluar
    IzinKeluar --> SudahMasuk: Izin Masuk
    SudahMasuk --> Selesai: Absen Pulang
    Istirahat --> Selesai: Absen Pulang
    IzinKeluar --> Selesai: Absen Pulang
    Selesai --> [*]

    note right of BelumMasuk
        Bottom sheet hanya menampilkan
        tombol Absen Masuk
    end note

    note right of Selesai
        Bottom sheet menampilkan
        status Absensi Selesai
    end note
```

Aturan yang diterapkan kode:

| Kondisi riwayat hari ini | Pilihan di bottom sheet |
|---|---|
| Sudah ada absen pulang/checkout | **Absensi Selesai** (tidak ada aksi) |
| Belum ada absen masuk | **Absen Masuk** saja |
| Sudah masuk, tidak sedang istirahat/izin | Absen Masuk (disabled), Istirahat, Izin Keluar, Absen Pulang |
| Sedang istirahat | Absen Masuk (disabled), Absen Pulang |
| Sedang izin keluar | Absen Masuk (disabled), Absen Pulang |

Tipe pulang menyesuaikan shift masuk:

| Shift masuk hari ini | Tipe pulang yang dikirim |
|---|---|
| Masuk Pagi | `Absen Pulang Pagi` |
| Masuk Siang | `Absen Pulang Siang` |
| Masuk Malam | `Absen Pulang Malam` |
| Tidak terdeteksi | `Absen Pulang / Checkout` |

### 7.3 Alur Klik "Catat Kehadiran Sekarang"

```mermaid
flowchart TD
    A["Tap Catat Kehadiran Sekarang"] --> B{"Masih mendeteksi GPS?"}
    B -- "Ya" --> B1["Snackbar: sedang deteksi GPS"]
    B -- "Tidak" --> C{"Posisi user null?"}
    C -- "Ya" --> C1["Minta GPS ulang<br/>+ snackbar"]
    C -- "Tidak" --> D{"Dalam radius kantor?"}
    D -- "Tidak" --> D1["Dialog Di Luar Jangkauan<br/>jarak vs radius"]
    D -- "Ya" --> E["Bottom sheet<br/>Pilih Kategori Absen"]
    E --> F["Pilih tipe absen"]
    F --> G["_startFaceAbsen(tipe)"]
    G --> H{"face_descriptor<br/>terdaftar?"}
    H -- "Tidak" --> H1["Dialog Wajah Wajib Terdaftar"]
    H1 --> H2{"Daftar sekarang?"}
    H2 -- "Tidak" --> X["Batal"]
    H2 -- "Ya" --> H3["FaceCaptureDialog mode register"]
    H3 --> H4{"Registrasi berhasil?"}
    H4 -- "Tidak" --> X
    H4 -- "Ya" --> I
    H -- "Ya" --> I["FaceCaptureDialog mode absen"]
    I --> J{"Hasil capture?"}
    J -- "Batal/null" --> X
    J -- "Ada" --> K["Upload foto ke<br/>absensi-bucket"]
    K --> L["Insert tabel absensi"]
    L --> M["Snackbar berhasil<br/>+ refresh riwayat"]
    L --> N{"Gagal?"}
    N -- "Ya" --> N1["Snackbar gagal mencatat absen"]
```

### 7.4 Flow Face Capture

`FaceCaptureDialog` hanya tersedia di Android/iOS. Di platform lain muncul dialog
"Kamera Tidak Tersedia".

```mermaid
sequenceDiagram
    autonumber
    participant U as Pengguna
    participant A as AbsenPage
    participant D as FaceCaptureDialog
    participant W as WebView face-api.js
    participant S as Supabase

    U->>A: Tap tipe absen
    A->>A: Cek face_descriptor di users
    alt Belum terdaftar
        A->>U: Dialog wajib daftar wajah
        U->>D: Buka mode register
        D->>W: Minta izin kamera + load model
        W-->>U: Tampilkan kamera & bingkai
        U->>W: Posisikan wajah + tekan Simpan
        W->>W: Deteksi wajah + descriptor 128D
        W-->>D: photoBase64 + descriptor
        D-->>A: FaceCaptureResult
        A->>S: Update users.face_descriptor & foto_wajah
    end
    A->>D: Buka mode absen
    D->>W: Minta izin kamera + load model
    W-->>U: Tampilkan kamera
    W->>W: Deteksi wajah tiap ±320 ms
    W-->>U: Wajah terdeteksi, countdown 3 detik
    W->>W: Ambil foto + hitung descriptor
    W->>W: Bandingkan descriptor terdaftar
    Note over W: distance > 0.55 = Dicurigai<br/>distance <= 0.55 = Sesuai
    W-->>D: photoBase64 + statusWajah + distance
    D-->>A: FaceCaptureResult
    A->>S: Upload foto ke absensi-bucket
    A->>S: Insert absensi + status_wajah
```

Status wajah yang mungkin tersimpan:

| Status | Arti |
|---|---|
| `Sesuai (Sama)` | Descriptor cocok dengan data terdaftar |
| `Dicurigai (Tidak Sama)` | Jarak euclidean > 0.55 |
| `Wajah Tidak Terdeteksi` | Wajah gagal dideteksi saat capture |
| `Terdaftar` | Hanya untuk mode registrasi |

### 7.5 Data yang Disimpan Saat Absen

```json
{
  "user_id": 123,
  "tanggal": "2026-12-02",
  "waktu": "08:01:23",
  "tipe_absen": "Absen Masuk",
  "lokasi": "Jarak: 42 m dari Kantor Pusat",
  "status": "Hadir",
  "keterangan_waktu": "Tepat Waktu",
  "foto": "https://.../absensi-bucket/selfie-123-....jpg",
  "status_wajah": "Sesuai (Sama)"
}
```

Foto diunggah ke bucket **`absensi-bucket`**, lalu URL publiknya disimpan di kolom `foto`.

---

## 8. Flow Izin / Cuti

### 8.1 Pemuatan Data

```mermaid
flowchart TD
    A["Buka tab Izin"] --> B["Restore user / baca cache"]
    B --> C{"User valid?"}
    C -- "Tidak" --> C1["Tampilkan kartu error"]
    C -- "Ya" --> D["Future.wait 3 query"]
    D --> D1["form_cuti_config<br/>order urutan"]
    D --> D2["master_jenis_cuti"]
    D --> D3["cuti milik user<br/>order id desc"]
    D1 --> E["Bangun field dinamis"]
    D2 --> E
    D3 --> F["Hitung sisa cuti<br/>+ riwayat"]
    E --> G["Render form"]
    F --> G
```

Sisa cuti dihitung dari pengajuan berstatus **Disetujui** dan **Menunggu**,
mengikuti siklus master cuti (Tahunan / Bulanan / Sekali) dan `is_unlimited`.

### 8.2 Tipe Field Dinamis

| `form_cuti_config.tipe` | Widget | Contoh |
|---|---|---|
| `date` | Date picker | Tanggal mulai / selesai |
| `dropdown` | Pilihan dari `opsi` | Jenis pengajuan |
| `master_cuti` | Pilihan dari `master_jenis_cuti` | Jenis cuti |
| `file` | File picker + upload | Surat dokter |
| `keterangan` | Text field | Alasan |

Field dapat **kondisional**: `opsi` berisi aturan seperti `Jenis Pengajuan=Sakit`
atau `Jenis Pengajuan!=Cuti`. Field yang tidak terlihat akan dibersihkan otomatis.

### 8.3 Alur Submit Pengajuan

```mermaid
flowchart TD
    A["Tap Kirim Pengajuan"] --> B{"Validasi form"}
    B -- "Gagal" --> B1["Tampilkan error field"]
    B -- "Lolos" --> C["Kumpulkan nilai field terlihat"]
    C --> C1["Upload lampiran jika ada"]
    C1 --> C2{"Upload gagal?"}
    C2 -- "Ya" --> C3["Dialog Gagal Unggah Lampiran"]
    C2 -- "Tidak" --> D["Tentukan tanggal mulai/selesai"]
    D --> E{"Selesai < mulai?"}
    E -- "Ya" --> E1["Dialog Tanggal Tidak Valid"]
    E -- "Tidak" --> F["Hitung durasi kerja<br/>tanpa hari libur rutin"]
    F --> G{"Durasi 0?"}
    G -- "Ya" --> G1["Dialog Durasi 0 Hari"]
    G -- "Tidak" --> H{"Bentrok dengan<br/>pengajuan Disetujui/Menunggu?"}
    H -- "Ya" --> H1["Dialog Tanggal Bentrok"]
    H -- "Tidak" --> I{"Kuota cuti cukup?"}
    I -- "Tidak" --> I1["Dialog Kuota Habis /<br/>Melebihi Kuota"]
    I -- "Ya" --> J["Insert cuti<br/>status Menunggu"]
    J --> K["Kirim notifikasi Telegram<br/>fire-and-forget"]
    K --> L["Dialog Berhasil"]
    L --> M["Reset form + reload data"]
```

Aturan validasi:

| Validasi | Detail |
|---|---|
| Tanggal | Tanggal selesai tidak boleh sebelum tanggal mulai |
| Durasi | Menghitung hari kerja, mengecualikan `hari_libur` rutin user |
| Bentrok | Tidak boleh overlap dengan pengajuan `Disetujui`/`Menunggu` |
| Kuota | `durasi_hari` tidak boleh melebihi sisa cuti (kecuali unlimited) |
| Lampiran | File diunggah lebih dulu; jika gagal, pengajuan dibatalkan |

Data yang dikirim:

```json
{
  "user_id": 123,
  "tanggal_mulai": "2026-12-10",
  "tanggal_selesai": "2026-12-11",
  "alasan": "Keperluan keluarga",
  "durasi_hari": 2,
  "status_pengajuan": "Menunggu",
  "data_tambahan": {
    "Jenis Pengajuan": "Cuti",
    "Jenis Cuti": "Cuti Tahunan",
    "Tanggal Mulai": "2026-12-10",
    "Tanggal Selesai": "2026-12-11",
    "Alasan": "Keperluan keluarga",
    "Tanggal_Pengajuan_Sistem": "2026-12-02"
  }
}
```

### 8.4 Flow Riwayat dan Pembatalan

```mermaid
flowchart TD
    A["Tap kartu Riwayat"] --> B["Bottom sheet Riwayat Pengajuan"]
    B --> C["Render kartu per pengajuan"]
    C --> D{"Status Menunggu?"}
    D -- "Tidak" --> E["Hanya baca detail"]
    D -- "Ya" --> F["Tombol Batalkan"]
    F --> G["Dialog konfirmasi"]
    G -- "Tidak" --> E
    G -- "Ya" --> H["Delete cuti by id"]
    H --> I["Tutup sheet + reload"]
    I --> J["Snackbar berhasil dibatalkan"]
    H --> K{"Gagal?"}
    K -- "Ya" --> K1["Dialog Gagal Membatalkan"]
```

Status pengajuan yang ditampilkan: `Menunggu`, `Disetujui`, `Ditolak`, atau status
lain dari database. Hanya `Menunggu` yang bisa dibatalkan dari mobile.

Lampiran berupa URL akan menampilkan tombol **Lihat file** dan dibuka di browser
eksternal.

---

## 9. Flow Kalender

```mermaid
flowchart TD
    A["Buka tab Kalender"] --> B["Restore user"]
    B --> C["Query paralel"]
    C --> C1["absensi bulan aktif"]
    C --> C2["cuti Disetujui"]
    C --> C3["app_settings.format_waktu"]
    C1 --> D["Render ringkasan bulan<br/>Hadir / Terlambat / Cuti-Libur"]
    C2 --> D
    C3 --> D
    D --> E["Grid kalender + legenda"]
    E --> F["Tap panah kiri/kanan"]
    F --> G["_changeMonth(delta)<br/>reload absensi bulan itu"]
    E --> H["Tap tanggal"]
    H --> I["Bottom sheet detail tanggal"]
    I --> J["Tampilkan info cuti<br/>jika tanggal masuk cuti"]
    I --> K["Daftar tile absensi<br/>atau empty state"]
    E --> L["Pull to refresh"]
    L --> M["reload seluruh data"]
```

Ringkasan bulanan:

| Angka | Sumber |
|---|---|
| Hadir | Absensi dengan `status == 'Hadir'` |
| Terlambat | Absensi dengan `status == 'Terlambat'` |
| Cuti/Libur | Tanggal cuti disetujui atau hari libur rutin user |

Hari libur rutin diambil dari `users.hari_libur` dan dipetakan per index hari.
Detail tanggal menampilkan seluruh baris absensi tanggal tersebut beserta
jam, tipe, status, dan lokasi.

---

## 10. Flow Profil

```mermaid
flowchart TD
    A["Buka tab Profil"] --> B["AuthSession.restore()<br/>fallback cache"]
    B --> C{"User ada?"}
    C -- "Tidak" --> C1["Kartu profil kosong"]
    C -- "Ya" --> D["Tampilkan identitas<br/>+ info akun"]
    D --> E["Ubah password"]
    D --> F["Daftar / perbarui wajah"]
    D --> G["Logout"]

    E --> E1["Validasi password baru<br/>+ konfirmasi"]
    E1 --> E2["auth.updateUser(password)"]
    E2 --> E3["Update users.password"]
    E3 --> E4["Dialog berhasil"]
    E4 --> E5["Logout paksa ke LoginPage"]
    E2 --> E6{"AuthException?"}
    E6 -- "Ya" --> E7["Dialog gagal<br/>sesi mungkin berakhir"]

    F --> F1["FaceCaptureDialog mode register"]
    F1 --> F2["Update face_descriptor<br/>+ foto_wajah"]
    F2 --> F3["Refresh profil + snackbar"]

    G --> G1["Dialog konfirmasi Logout"]
    G1 --> G2["AuthSession.clear()"]
    G2 --> G3["Hapus cache userLogin"]
    G3 --> G4["pushAndRemoveUntil LoginPage"]
```

Catatan:

- Ubah password memperbarui **dua tempat**: Supabase Auth dan tabel `public.users`.
- Setelah password berubah, pengguna dipaksa logout agar login ulang dengan
  password baru.
- Kartu wajah menampilkan status sudah/belum terdaftar dan tombol untuk
  mendaftarkan ulang.
- `reload()` memanggil `AuthSession.restore()` lalu menyinkronkan nama/role
  kembali ke header shell melalui `onUserUpdated`.

---

## 11. Flow Logout

```mermaid
flowchart LR
    A["Tap Logout"] --> B["Dialog konfirmasi"]
    B -- "Batal" --> C["Tetap di halaman"]
    B -- "Logout" --> D["supabase.auth.signOut()"]
    D --> E["Hapus userLogin dari<br/>SharedPreferences"]
    E --> F["pushAndRemoveUntil<br/>LoginPage"]
```

Logout juga dipanggil otomatis tanpa konfirmasi pada dua kasus:

1. Setelah berhasil mengubah password.
2. Saat sesi Supabase Auth sudah tidak ada ketika pengguna mencoba absen.

---

## 12. Pemetaan Data Supabase yang Digunakan Mobile

| Tabel / Bucket | Operasi mobile | Dipakai di |
|---|---|---|
| `app_settings` | Read (`id = 1`) | Splash, Login, Kalender |
| `users` | Read, update `auth_id`, `password`, `face_descriptor`, `foto_wajah` | Login, AuthSession, Absen, Profil |
| `kantor` | Read semua | Absen |
| `absensi` | Insert, read hari ini / per bulan | Absen, Kalender |
| `cuti` | Insert, read, delete (Menunggu) | Izin, Kalender |
| `form_cuti_config` | Read | Izin |
| `master_jenis_cuti` | Read | Izin |
| `absensi-bucket` | Upload foto selfie | Absen |
| Edge Function `telegram-notif` | Invoke | Izin |

---

## 13. Edge Case dan Penanganan Error

| Skenario | Perilaku aplikasi |
|---|---|
| Video splash gagal dimuat | Layar putih tanpa konten; navigasi tidak berjalan |
| `app_settings` gagal | Memakai cache; jika tidak ada, memakai nilai default |
| Restore sesi timeout 8 detik | Memakai cache `userLogin` |
| Offline saat restore | Memakai cache |
| Akun dihapus admin | Cache dibersihkan jika tidak ada sesi Auth |
| GPS mati | Snackbar "GPS tidak aktif" |
| Izin lokasi ditolak permanen | Deteksi berhenti tanpa dialog pengaturan |
| Di luar radius | Dialog "Di Luar Jangkauan" + jarak aktual |
| Wajah belum terdaftar | Dialog wajib daftar, bisa dibatalkan |
| Kamera ditolak | Dialog izin kamera, capture dibatalkan |
| Model face-api gagal dimuat | Status error di WebView, dialog hasil null |
| Wajah tidak terdeteksi | Countdown tidak mulai / status error |
| Sesi Auth hilang saat absen | Dialog "Sesi Login Berakhir" → login ulang |
| Upload foto gagal | Snackbar gagal, absensi tidak tersimpan |
| Form cuti belum dikonfigurasi | Info box "Hubungi Admin/HRD" |
| Kuota/bentrok/tanggal invalid | Dialog validasi spesifik, submit dibatalkan |
| Batalkan pengajuan gagal | Dialog gagal, data tidak berubah |
| Panel admin belum dikonfigurasi | Dialog informasi URL belum diisi |

---

## 14. Temuan dan Rekomendasi

Beberapa hal ditemukan saat analisis kode dan perlu dikonfirmasi ke developer:

1. **Cabang "Istirahat Masuk" dan "Izin Masuk" tidak pernah tampil.**
   Pada `_showPilihTipeAbsenSheet()`, tile istirahat dibungkus
   `if (!_sedangIstirahat)` tetapi judulnya memilih `Istirahat Masuk` ketika
   `_sedangIstirahat == true`. Akibatnya pengguna yang sedang istirahat atau
   izin keluar tidak melihat tombol untuk kembali. Perlu dicek apakah ini bug
   logika atau memang alur yang diinginkan.

2. **Status absensi selalu `Hadir` dan `Tepat Waktu`.**
   Mobile tidak menghitung keterlambatan, padahal kalender memiliki kategori
   `Terlambat`. Jika aturan jam masuk diperlukan, logika status harus ditambahkan
   di mobile atau diserahkan ke trigger/RPC database.

3. **Hasil face recognition tidak memblokir absensi.**
   Status `Dicurigai (Tidak Sama)` atau `Wajah Tidak Terdeteksi` tetap disimpan
   sebagai absensi. Jika tujuannya mencegah titip absen, perlu keputusan bisnis:
   blokir, tandai untuk review, atau tetap izinkan dengan flag.

4. **Password disimpan dan dibandingkan dalam bentuk plaintext.**
   Login mobile dan web sama-sama mencocokkan `users.password` langsung. Ini
   warisan desain web referensi dan perlu dipertimbangkan untuk dimigrasikan ke
   Supabase Auth/hash.

5. **Auto-seed akun `Super Admin` / `admin123`.**
   Kredensial default ini berisiko jika tidak segera diganti setelah instalasi.

6. **Tombol Admin belum aktif secara default.**
   `kAdminPanelUrl` masih kosong di `lib/app_config.dart`, sehingga tombol Admin
   hanya menampilkan dialog informasi. Isi URL dashboard web agar flow admin
   berfungsi.

7. **Waktu absensi memakai jam perangkat.**
   `DateTime.now()` dipakai untuk `tanggal` dan `waktu`, sementara label UI
   hardcoded "WIB". Perangkat dengan zona waktu salah dapat mencatat waktu yang
   keliru. Pertimbangkan waktu server/database.

8. **Tidak ada antrean offline untuk absensi.**
   Absensi membutuhkan koneksi ke Supabase dan Storage. Jika sinyal lemah di
   lokasi kantor, pengguna tidak bisa absen. Antrean lokal + sinkronisasi ulang
   bisa menjadi peningkatan berikutnya.

9. **Face recognition bergantung pada internet.**
   Model `face-api.js` dimuat di WebView (CDN). Jika model tidak ter-cache,
   absensi wajah gagal saat koneksi buruk.

---

## 15. Ringkasan Flow End-to-End

```mermaid
flowchart LR
    A["Buka aplikasi"] --> B["Splash + restore sesi"]
    B --> C{"Sudah login?"}
    C -- "Belum" --> D["Login"]
    D --> E["Shell 4 tab"]
    C -- "Sudah" --> E
    E --> F["Absen<br/>GPS + wajah"]
    E --> G["Izin<br/>form dinamis"]
    E --> H["Kalender<br/>rekap"]
    E --> I["Profil<br/>akun & keamanan"]
    F --> J["Tabel absensi"]
    G --> K["Tabel cuti"]
    H --> L["Baca absensi + cuti"]
    I --> M["Tabel users"]
    E --> N["Logout"]
    N --> D
```
