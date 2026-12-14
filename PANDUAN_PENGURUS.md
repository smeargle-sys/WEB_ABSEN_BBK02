# Panduan Pengurus — Absensi Pengajian BBK02

Panduan memakai aplikasi absensi untuk **petugas** dan **admin**. Versi aplikasi: **46**.

> **Lebih suka melihat tampilan langsung?** Buka **tutorial interaktif** bergambar (langkah demi langkah, tombol ditandai):
> https://smeargle-sys.github.io/WEB_ABSEN_BBK02/tutorial.html

---

## Daftar isi

1. [Tautan penting](#1-tautan-penting)
2. [Peran & akun](#2-peran--akun)
3. [Masuk (login)](#3-masuk-login)
4. [Alur satu sesi pengajian](#4-alur-satu-sesi-pengajian)
5. [Mencatat kehadiran (petugas)](#5-mencatat-kehadiran-petugas)
6. [Kiosk presensi mandiri (tablet)](#6-kiosk-presensi-mandiri-tablet)
   - 6a. [Presensi mandiri dari HP jamaah](#6a-presensi-mandiri-dari-hp-jamaah)
7. [Menu Admin](#7-menu-admin)
8. [Susulan Penyampaian Tex](#8-susulan-penyampaian-tex)
9. [Dashboard Kehadiran](#9-dashboard-kehadiran)
10. [Kartu QR jamaah](#10-kartu-qr-jamaah)
11. [Pengaturan di Google Sheet](#11-pengaturan-di-google-sheet)
12. [Pertanyaan umum & kendala](#12-pertanyaan-umum--kendala)

---

## 1. Tautan penting

| Untuk | Tautan |
|---|---|
| Aplikasi petugas & admin | https://smeargle-sys.github.io/WEB_ABSEN_BBK02/ |
| Kiosk (tablet di pintu masuk) | https://smeargle-sys.github.io/WEB_ABSEN_BBK02/kiosk.html |
| Presensi mandiri (HP jamaah) | https://smeargle-sys.github.io/WEB_ABSEN_BBK02/presensi.html |
| Tutorial interaktif | https://smeargle-sys.github.io/WEB_ABSEN_BBK02/tutorial.html |
| Cadangan aplikasi (link Apps Script) | https://script.google.com/macros/s/AKfycbxRgdrSEDO7D76_F9ycuX3GvKa1hCdLbxfIn5C5yj-kt8vzVqb-rFa0pqU7C_CJ8zRT/exec |

> Gunakan link **GitHub Pages** (tiga baris pertama). Link Apps Script hanya cadangan; di Android, fitur **Bagikan** kartu QR tidak berjalan dari link itu.
>
> Buka dengan **Chrome** (Android) atau **Safari** (iPhone/iPad). Firefox tidak bisa membagikan gambar kartu QR.

---

## 2. Peran & akun

Akun diatur Admin di tab **Petugas** pada Google Sheet.

| Kolom | Isi |
|---|---|
| A · Nama | Nama yang tampil di aplikasi & tercatat sebagai "Petugas" |
| B · PIN | Angka rahasia untuk masuk |
| C · Bagian | `Semua` / `L` (pria saja) / `P` (wanita saja) |
| D · Peran | `Petugas`, `Admin`, atau `Kiosk` |
| E · Aktif | `Ya` / `Tidak` (Tidak = tidak bisa masuk) |
| F · Username | Nama pengguna untuk login (huruf besar/kecil tidak berpengaruh) |

- **Petugas** — mencatat kehadiran saat sesi terbuka.
- **Admin** — semua tugas petugas + Menu Admin (tutup sesi, koreksi, rekap, dashboard, kartu QR, susulan).
- **Kiosk** — khusus tablet presensi mandiri; login dengan PIN saja.

---

## 3. Masuk (login)

1. Buka aplikasi petugas & admin.
2. Isi **Username** dan **PIN** dari Admin, lalu tap **Masuk**.
   - Belum diberi username? **Kosongkan** kolom Username dan masuk dengan PIN saja.
   - Username diingat di HP; berikutnya cukup isi PIN. **PIN tidak pernah disimpan** di HP.
3. Login berlaku **6 jam**. Setelah itu aplikasi meminta PIN lagi.

Akses otomatis terputus (harus login ulang) bila Admin mengganti PIN/username atau menonaktifkan akun.

---

## 4. Alur satu sesi pengajian

```
Jam Buka Sesi  ──►  scan kartu QR (petugas / kiosk)  ──►  Jam Tutup Sesi
 sesi dibuka                                              sesi ditutup otomatis:
 otomatis                                                 yang tidak tercatat = ALPA
```

- Sesi dibuka & ditutup **otomatis** sesuai tab Pengaturan (dicek tiap ±5 menit). Admin juga bisa membuka sesi hari ini atau menutupnya lebih awal.
- Hadir setelah **Batas Tepat Waktu** tercatat **Terlambat** (tetap dihitung hadir).
- Satu hari hanya ada **satu sesi**.

---

## 5. Mencatat kehadiran (petugas)

**Scan QR (utama)**
1. Tap **Scan QR**, arahkan kamera ke kartu jamaah.
2. Hasil muncul besar di layar: nama + Hadir / Terlambat / Sudah tercatat.
3. Salah scan? Tap **Batalkan** pada hasil scan.

**Cara lain**
- **Dari Foto** — bila kamera live bermasalah: foto kartu, QR dibaca dari foto.
- **Cari nama** di daftar lalu tap **Hadir** atau **Izin** (jamaah lupa kartu).
- **Ketik ID** di kolom cari lalu tekan Enter.

**Arti warna di daftar jamaah**

| Warna | Status |
|---|---|
| Hijau | Hadir |
| Kuning | Hadir terlambat |
| Ungu | Izin |
| Merah lembut | Alpa (setelah sesi ditutup) |
| Polos | Belum datang (sesi masih terbuka) |

Data tersimpan otomatis dan tersinkron ke HP petugas lain & kiosk dalam **±3 detik** (dan langsung saat aplikasi dibuka kembali).

**Dua petugas mencatat jamaah yang sama** (sesi masih terbuka):

| Kejadian | Hasil |
|---|---|
| Jamaah sudah dicatat Hadir oleh petugas lain, Anda juga tap/scan Hadir | Catatan pertama dipertahankan. Muncul pesan *"… sudah dicatat hadir oleh Petugas A pukul 19:40"* dan baris jamaah disorot |
| Jamaah sudah dicatat petugas lain, Anda tap status **berbeda** (mis. Izin) sebelum layar Anda ter-update | **Ditolak** — pesan *"… — perubahan Anda tidak disimpan"*, layar langsung ter-update |
| Anda mengubah status **setelah** melihat status terbaru di layar | Diizinkan (perubahan disengaja) |
| Jamaah tercatat Izin, lalu datang dan **di-scan QR** | Berubah menjadi Hadir (scan = bukti hadir) |

Bila beberapa jamaah sekaligus terkena aturan ini, pesan tampil sebagai **kartu berdaftar** (dikelompokkan *Tidak disimpan* / *Sudah dicatat*, lengkap dengan petugas & jam), hilang sendiri ±8 detik atau tap ✕.

Aturan ini **tidak berlaku untuk koreksi Admin** pada sesi yang sudah ditutup.

---

## 6. Kiosk presensi mandiri (tablet)

**Menyiapkan (petugas)**
1. Buka link kiosk di tablet (Chrome), izinkan kamera.
2. Masukkan **PIN akun Kiosk**.
3. **Ketuk layar sekali** agar bunyi "beep" aktif.
4. Sebaiknya login **menjelang pengajian**. Login berlaku 6 jam; setelah itu kiosk menampilkan layar PIN lagi (scan yang sudah tercatat tidak hilang).

**Jamaah**
1. Tunjukkan kartu QR ke kamera, jarak **±25–30 cm**.
2. Tunggu bunyi "beep" & nama muncul → selesai.

**Yang perlu diketahui**
- Kiosk hanya melayani **sesi hari ini yang terbuka**. Di luar jam, kiosk menampilkan layar terkunci.
- Jika internet putus, scan tetap diterima dan **dikirim otomatis** saat koneksi kembali. Footer menampilkan badge:
  - kuning **"N data menunggu dikirim"** — masih antre, tunggu;
  - merah **"N gagal — lapor petugas"** — tap badge untuk melihat daftarnya, lalu catat manual oleh admin.
- HP/tablet boleh diputar; kamera menyesuaikan sendiri (berkedip sebentar).

---

## 6a. Presensi mandiri dari HP jamaah

Jamaah yang punya akun bisa absen sendiri dari HP-nya: **tap HADIR sekali** saat sudah berada di area masjid. Halaman jamaah (**Presensi Mandiri Kelompok Babakan Barat**): https://smeargle-sys.github.io/WEB_ABSEN_BBK02/presensi.html

> **Panduan bergambar untuk dibagikan ke jamaah:** https://smeargle-sys.github.io/WEB_ABSEN_BBK02/tutorial.html#jamaah-masuk (tab **Jamaah**). Untuk pengurus: tab **Admin** → topik *Presensi Mandiri*.

**Menyiapkan (admin) — Menu Admin → Presensi Mandiri (HP jamaah)**
1. Tab **Area presensi**: tap peta untuk menaruh titik sudut area secara berurutan mengelilingi masjid (halaman & parkir). Bisa juga berjalan ke tiap sudut lalu tap **Posisi saya**. Titik bisa digeser; tap titik untuk menghapusnya. Tombol **Satelit** membantu melihat batas lahan.
2. Isi **nama masjid** (tampil sebagai pin di peta HP jamaah) dan **Toleransi GPS** (bawaan **20 m**). *Opsional:* buka **Peta Google di HP jamaah** untuk mengisi **Google Maps API Key** dan **batas per hari** (bawaan 300). Kosong = peta OpenStreetMap. Lalu **Simpan area**.

**Peta Google (opsional)** — Peta di HP jamaah memakai OpenStreetMap (gratis). Bila API key Google Maps diisi, HP jamaah memakai Google Maps (nama jalan & tempat lebih lengkap). Setiap kali peta Google dibuka dihitung di server; setelah mencapai **Batas Peta Google per Hari**, atau bila key ditolak/gagal dimuat, peta otomatis kembali ke OpenStreetMap — presensi tetap berjalan. Jatah gratis Google ±10.000 peta/bulan; batas 300/hari menjaga pemakaian tetap di bawahnya. Key dibuat di Google Cloud Console (Maps JavaScript API) dan **wajib dibatasi** ke situs `https://smeargle-sys.github.io/*` serta hanya Maps JavaScript API.
3. Centang **Aktifkan presensi mandiri**.
4. Tab **Akun jamaah**: tap nama jamaah → periksa username (boleh diubah) → **Buat akun & PIN**. PIN awal **hanya tampil sekali** → tap **Kirim ke WhatsApp jamaah**.
5. Bagikan link halaman jamaah (tombol **Salin link** / **Kirim ke grup**).

**Toleransi GPS** — GPS HP biasanya meleset 5–30 m, lebih jauh di dalam gedung. Posisi yang terbaca sampai sejauh toleransi **di luar garis** area tetap dianggap di dalam. Jika banyak jamaah yang sudah di dalam masjid tetap ditolak, naikkan (mis. 30 m). Jika HP melaporkan akurasi lebih buruk dari 100 m, jamaah diminta mencoba lagi.

**Jamaah**
1. Buka link, masuk dengan **username & PIN dari pengurus**, lalu buat **PIN baru** (6 angka, bukan berurutan/sama semua).
2. Izinkan akses **lokasi**. Peta menampilkan area & nama masjid dan posisi jamaah (bisa digeser/di-zoom; tombol fokus mengembalikan tampilan). Di area masjid, tombol **HADIR** aktif → tap sekali → *Hadir tercatat* (terlambat dihitung sama seperti scan).
3. Tidak bisa hadir? **Ajukan izin** dengan alasan — hanya untuk sesi **hari ini**. Izin yang dikirim sebelum sesi dibuka diterapkan otomatis saat sesi dibuka. Ternyata bisa datang? Tap **Hadir** di area masjid; status berubah menjadi Hadir.
4. **Rekap saya** menampilkan % kehadiran per bulan (bulan berjalan lebih dulu) dan status tiap sesi.
5. Sesi login tersimpan selama **24 jam** setelah login terakhir.

**Aturan & keamanan**
- **1 akun = 1 HP.** HP pertama yang masuk terdaftar. Ganti HP → admin tap nama jamaah → **Reset HP**.
- Lupa PIN → **Reset PIN** (PIN awal baru, HP lama ikut dilepas). **Nonaktifkan akun** langsung mengeluarkan jamaah.
- Posisi dicek **di server**, bukan di HP. Yang disimpan hanya akurasi GPS (kolom Petugas, mis. `HP jamaah (±12 m)`), **bukan koordinat** jamaah.
- Di daftar petugas, catatan dari HP tampil dengan metode **Mandiri (HP)**; izin menampilkan alasannya (`HP jamaah — Sakit: demam`). Semua izin juga tercatat di tab **Izin Jamaah**.
- Akun tersimpan di tab **Akun Jamaah** (PIN terenkripsi). Kelola lewat aplikasi, jangan ubah kolom PIN/ID Perangkat/Rev manual.

---

## 7. Menu Admin

Ada di bawah pilihan sesi (hanya tampil untuk Admin).

| Tombol | Fungsi |
|---|---|
| **Dashboard Kehadiran** | Statistik & rekap — lihat [bagian 9](#9-dashboard-kehadiran) |
| **Catat Susulan** (angka merah = jumlah belum) | Lihat [bagian 8](#8-susulan-penyampaian-tex) |
| **Tutup Sesi Ini** | Menutup sesi sekarang (tap dua kali untuk konfirmasi). Yang belum tercatat → Alpa |
| **Cetak Kartu QR** | Lihat [bagian 10](#10-kartu-qr-jamaah) |
| **Presensi Mandiri (HP jamaah)** | Area presensi, akun & PIN jamaah — lihat [bagian 6a](#6a-presensi-mandiri-dari-hp-jamaah) |

**Memilih sesi**
Tap kotak **Sesi pengajian** → panel **Pilih sesi** muncul dari bawah, dikelompokkan per bulan, dengan status *terbuka*/*ditutup* dan kolom **cari** (mis. "26 Nov", "Agustus", "Tex"). Awalnya dimuat 20 sesi terbaru; tap **Muat bulan sebelumnya** untuk sesi yang lebih lama. Tutup panel dengan ✕, ketuk area gelap, atau tombol Back.

**Koreksi setelah sesi ditutup**
Pilih sesi yang sudah ditutup → cari nama jamaah → tap **Hadir** atau **Izin** (atau scan). Baris Alpa diubah, bukan ditambah; petugas tercatat atas nama admin dan koreksi masuk tab **Log**. Dashboard ikut diperbarui.

**Rekap untuk grup pengurus** (muncul setelah sesi ditutup)
- **Kirim ke WhatsApp** / **Salin teks**. Isinya: jumlah & % hadir (total, pria, wanita), daftar alpa & izin per jenis kelamin, daftar terlambat beserta **jam kedatangan**.
- Untuk sesi Penyampaian Tex, rekap menambahkan catatan bahwa jamaah alpa & izin wajib susulan.

---

## 8. Susulan Penyampaian Tex

**Aturan**
- Berlaku untuk sesi berketerangan **Penyampaian Tex** (diatur di Pengaturan → *Keterangan Wajib Susulan*) yang **sudah ditutup**.
- Jamaah **Alpa** dan **Izin** pada sesi itu **wajib mengikuti susulan**.
- Waktu susulan ditentukan pengurus; admin mencatatnya di aplikasi.
- Status kehadiran asli **tidak berubah** (tetap Alpa/Izin) — persentase kehadiran tetap apa adanya. Susulan dicatat terpisah.

**Mencatat susulan**
1. Menu Admin → **Catat Susulan**.
2. Pilih tampilan:
   - **Per sesi** — kartu ringkas per sesi (tanggal, "N belum", progres). **Ketuk kartu** untuk membuka daftar jamaah.
   - **Per jamaah** — urut dari tunggakan terbanyak (mis. *"belum 2 sesi"*).
3. Tap **Tandai sudah** pada jamaah yang telah mengikuti susulan. Tercatat tanggal, jam & nama admin.
4. Salah tandai? Tap **batal** (ada konfirmasi).

Baris yang baru ditandai tetap di tempatnya dengan tanda ✓; daftar dirapikan saat filter/pencarian/tab diganti.

**Memantau yang belum susulan**
- Filter **Belum susulan / Sudah / Semua** dan kolom **cari nama atau ID**.
- **Angka merah** di tombol Catat Susulan = jumlah yang belum.
- Kartu **"Susulan Penyampaian Tex"** di Dashboard (sesuai periode).
- Di kartu sesi yang dibuka: **Kirim ke WhatsApp** / **Salin teks** berisi daftar yang belum susulan di sesi tersebut (per pria/wanita, dengan keterangan alpa/izin).

Data tersimpan di tab **Absensi** kolom **M "Susulan"** dan **N "Petugas Susulan"**, serta tercatat di tab **Log**. Catatan susulan tidak ikut terbawa saat data diarsipkan ke tab `Arsip_<tahun>`.

---

## 9. Dashboard Kehadiran

Menu Admin → **Dashboard Kehadiran**. Hanya menghitung sesi yang **sudah ditutup**; angkanya sama dengan tab `Dashboard_Absensi` di Google Sheet.

- **Filter**: dari bulan – sampai bulan, Semua / Pria / Wanita.
- **Ringkasan**: rata-rata kehadiran (total, pria, wanita), jumlah sesi, jamaah kategori **Baik / Perlu perhatian / Kurang**.
- **Susulan Penyampaian Tex**: belum / sudah / wajib dalam periode.
- **Grafik % kehadiran per sesi** (Total, Pria, Wanita) dengan garis ambang. **Tap titik** untuk detail sesi.
- **Rekap per bulan** (bila periode > 1 bulan) dan **Tren per sesi**.
- **Rekap per jamaah** — urut dari kehadiran terendah; filter *Kurang & Perlu Perhatian* / *Dominan Alpa* / *Dominan Izin* / *Sering Terlambat*; cari nama.
  - Bar di bawah nama = porsi **hadir** (hijau) · **izin** (ungu) · **alpa** (koral/merah lembut). Jamaah *Kurang/Perlu Perhatian* mendapat chip penyebab: **Dominan izin** (izin ≥ 2/3 dari izin+alpa), **Dominan alpa** (alpa ≥ 2/3), atau **Izin & alpa**. Bila *Izin Dihitung Hadir = YA*, hanya alpa yang menurunkan %.
- **Export & bagikan PDF rekap jamaah** — membuat file PDF: Nama Jamaah · satu kolom per bulan dalam periode (*Hadir n (telat n), Izin n, Alpa n* + % bulan itu) · **Tidak hadir** (total izin & alpa, berwarna sesuai penyebab: ungu izin, koral alpa, merah muda campuran) · **% Kehadiran** periode. Sel berwarna sesuai ambang (hijau Baik, kuning Perlu perhatian, merah Kurang). Isinya mengikuti periode, Semua/Pria/Wanita, filter, dan pencarian yang sedang dipilih. Menu bagikan HP langsung terbuka (WhatsApp, Drive, dll.); bila tidak muncul, tampil tombol **Bagikan PDF** / **Unduh**. Periode > 1 bulan otomatis A4 lanskap. Bagikan langsung butuh Chrome (Android) / Safari (iPhone) dan link **GitHub Pages**.
- **Koreksi kehadiran per jamaah** — tap nama jamaah → gulir ke bawah → **Koreksi kehadiran** → pilih *Hadir / Izin / Alpa* yang benar di setiap sesi yang keliru (boleh banyak sesi sekaligus) → **Simpan N perubahan** → periksa rincian → OK. Berlaku untuk sesi yang sudah ditutup dalam periode Dashboard (sesi yang diarsipkan tidak bisa diubah). Dashboard & tab Dashboard_Absensi langsung diperbarui; setiap koreksi tercatat di tab **Log** (admin, tanggal sesi, status semula → baru).
  - **Tap nama jamaah** → panel riwayat: ringkasan, pola warna per sesi (terlama → terbaru), dan status tiap sesi.
  - Label **"pernah alpa N× berturut-turut"** = rangkaian alpa berturut-turut **terpanjang** dalam periode (hadir/izin memutus rangkaian). Muncul bila mencapai *Batas Alpa Beruntun* di Pengaturan. Sesi dalam rangkaian itu ditandai merah di panel riwayat.

Tutup panel dengan **✕**, ketuk area gelap, atau tombol **Back** HP.

---

## 10. Kartu QR jamaah

Menu Admin → **Cetak Kartu QR**.

- **Cari** nama / nama lengkap / ID, atau filter Pria/Wanita.
- **Cetak** — mencetak kartu **sesuai hasil pencarian** (bisa satu kartu saja).
- **Bagikan** — kartu menjadi gambar (QR besar, nama, ID) lalu menu bagikan HP terbuka → pilih WhatsApp.
  - Butuh **Chrome** (Android) / **Safari** (iPhone) dan link **GitHub Pages**.
  - Bila menu bagikan tidak muncul, tampil gambar kartu dengan tombol **Unduh**; di HP bisa juga tekan lama gambar → Simpan/Bagikan.

---

## 11. Pengaturan di Google Sheet

Tab **Pengaturan** (kolom A = nama pengaturan, B = nilai). Perubahan langsung berlaku tanpa memperbarui aplikasi.

| Pengaturan | Contoh | Arti |
|---|---|---|
| Hari Pengajian | Senin, Kamis | Sesi dibuka otomatis pada hari ini |
| Jam Buka Sesi | 19:30 | Jam sesi dibuka otomatis |
| Batas Tepat Waktu | 19:45 | Hadir setelah jam ini = Terlambat |
| Jam Tutup Sesi | 23:59 | Jam sesi ditutup otomatis (yang belum tercatat → Alpa) |
| Daftar Keterangan Sesi | Sambung Reguler, Penyampaian Tex, … | Pilihan keterangan sesi; yang pertama dipakai untuk sesi otomatis |
| Keterangan Wajib Susulan | Penyampaian Tex | Sesi berketerangan ini mewajibkan susulan bagi alpa & izin |
| Ambang Kurang (%) / Ambang Perhatian (%) | 50 / 75 | Batas kategori Kurang / Perlu Perhatian / Baik |
| Izin Dihitung Hadir | TIDAK | YA = izin dianggap hadir dalam persentase |
| Batas Sering Terlambat (%) | 50 | Filter "Sering Terlambat" di dashboard |
| Batas Alpa Beruntun | 3 | Minimal rangkaian alpa berturut-turut agar diberi label |
| Presensi Mandiri | TIDAK | YA = jamaah bisa absen dari HP (diatur dari aplikasi admin) |
| Area Presensi | (titik-titik) | Diisi otomatis dari editor area — jangan diubah manual |
| Toleransi GPS (m) | 20 | Jarak di luar garis area yang masih dianggap di dalam |
| Batas Akurasi GPS (m) | 100 | Akurasi GPS lebih buruk dari ini → jamaah diminta mencoba lagi |

> Pengaturan yang belum ada barisnya memakai nilai bawaan. Menu spreadsheet **Absensi → 3. Pasang otomatisasi (sesi & rekap)** menambahkan baris pengaturan yang belum ada.

**Menu "Absensi" di Google Sheet (khusus admin)**

| Menu | Kegunaan |
|---|---|
| 3. Pasang otomatisasi (sesi & rekap) | Memasang buka/tutup sesi otomatis & melengkapi baris Pengaturan |
| Buka sesi hari ini / Tutup sesi yang sudah lewat | Membuka/menutup sesi dari spreadsheet |
| Perbarui dashboard | Menghitung ulang tab `Dashboard_Absensi` |
| Hapus data satu sesi (mis. data uji)… | Menghapus sesi uji coba beserta data absensinya |
| Arsipkan data 1 tahun… | Setahun sekali (Januari): pindahkan data tahun lalu ke tab `Arsip_<tahun>` |
| Tampilkan link web app | Menampilkan tautan aplikasi |

**Membuka ulang sesi secara manual**: di tab **Sesi**, isi kolom Status dengan `Terbuka`. Sistem menutupnya lagi otomatis bila tanggalnya sudah lewat atau jam sekarang melewati *Jam Tutup Sesi* — untuk mencatat sesi yang sudah lewat, gunakan **koreksi admin** ([bagian 7](#7-menu-admin)).

---

## 12. Pertanyaan umum & kendala

| Kendala | Penyebab & solusi |
|---|---|
| Kiosk/aplikasi menampilkan layar PIN | Login berakhir (6 jam). Masukkan PIN lagi; data tidak hilang. |
| "Akun ini memakai username" | Akun sudah diberi username oleh Admin — isi username + PIN. |
| "Username atau PIN salah" | Periksa ejaan username & PIN, atau akun dinonaktifkan. Terlalu banyak salah → tunggu 10 menit. |
| Kamera kiosk hitam | Izinkan kamera di browser; tutup aplikasi lain yang memakai kamera; buka di Chrome (bukan dari dalam WhatsApp). |
| QR lama terbaca | Jarak ±25–30 cm, jangan terlalu dekat; pastikan cahaya cukup. |
| Bagikan kartu QR hanya memunculkan gambar | Gunakan Chrome + link GitHub Pages; atau Unduh lalu bagikan dari Galeri. |
| Sesi tertutup sendiri | Sudah melewati Jam Tutup Sesi atau tanggal sudah lewat (lihat [bagian 11](#11-pengaturan-di-google-sheet)). |
| Angka dashboard belum berubah | Dashboard hanya menghitung sesi yang sudah **ditutup**; tab `Dashboard_Absensi` diperbarui dengan mengganti pilihan di kolom kuning. |
| Jamaah: "Akun ini sudah terdaftar di HP lain" | Jamaah ganti HP / menghapus data browser. Admin → Presensi Mandiri → tap nama → **Reset HP**. |
| Jamaah: tombol HADIR abu-abu padahal di masjid | Lokasi belum diizinkan / GPS mati, atau sinyal GPS lemah di dalam gedung. Tap **Perbarui** / **Cek lagi**, dekati jendela. Bila sering terjadi, naikkan Toleransi GPS. |
| Jamaah: "Terlalu banyak PIN salah" | 5× salah dalam 15 menit. Tunggu 15 menit, atau admin **Reset PIN**. |
| Tampilan aplikasi terasa versi lama | Muat ulang halaman; aplikasi juga memperbarui diri otomatis saat versi server lebih baru. Versi tampil di bagian bawah halaman. |

Semua koreksi, tutup sesi, login gagal, dan pencatatan susulan tercatat di tab **Log** untuk keperluan audit.
