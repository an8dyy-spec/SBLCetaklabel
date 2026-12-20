# Cetak Label SBL (Android) — versi 1.6 (build 42)

Nama aplikasi di HP: **Cetak Label SBL** (sejak v1.6; package tetap `com.sambabylaundry.labelprinter`).

Tanggal rilis: 14 Desember 2026

Aplikasi Android untuk Sambabylaundry. Fungsinya: melihat transaksi **Belum Bayar** dan
**Lunas di Depan** dari server Kasir Sambabylaundry (Cloudflare, kasir.sambabylaundry.com), lalu
mencetak label pelanggan ke printer thermal Bluetooth 58 mm (mis. Kassen BTP-299).

Aplikasi ini membaca data (`?api=monitor`, dilindungi kunci API). Satu-satunya yang diubah di server:
setiap label yang berhasil dicetak dilaporkan ke server (`?api=packing`), dan transaksi dicentang
**Packing** di web Kasir setelah semua labelnya tercetak.
Tambah/edit transaksi lainnya tetap lewat web Kasir.

## Fitur

- **Tampilan mengikuti web app**: header biru tua, kartu putih membulat dengan bayangan,
  badge status berbentuk pil, dan kotak peringatan bergaris tebal di kiri.
- **Kolom cari** nama / No. HP / nomor order di atas daftar.
- **Daftar transaksi**, terbaru di atas. Tarik layar ke bawah untuk memuat ulang.
- **Warna kartu** mengikuti web app:
  - putih bergaris abu-abu tipis: transaksi reguler
  - merah muda bergaris merah: Express
  - biru: sudah dicentang Packing
  - biru bergaris merah: Express yang sudah Packing
- **Isi kartu**: nama, nomor order · tanggal · No. HP, alamat, badge status bayar /
  EXPRESS / PACKING, rincian barang, total, lama proses, catatan (kotak kuning), dan
  tombol **Print** kecil di pojok kiri bawah.
- **Centang Packing otomatis** (v1.5): Print harus ditekan sebanyak **jumlah barang** di transaksi
  (mis. Stroller + Car Seat = 2 kali). Tombol kartu menampilkan *Print 1/2*, *Print 2/2*, dst.
  Begitu label terakhir tercetak, transaksi dicentang *Sudah Packing* di web Kasir dan kartunya
  berubah biru. Kalau printer gagal, cetakan itu tidak dihitung. Kalau centang Packing dihapus di
  web Kasir, hitungan mulai lagi dari 0. Butuh Worker Kasir **v8.7** atau lebih baru.
- **Kotak peringatan di atas daftar**, sama dengan web app:
  - ⚠️ PERHATIAN: EXPRESS — 24 JAM (48 jam untuk transaksi hari Sabtu)
  - 📝 CATATAN TRANSAKSI
- **Pop-up peringatan** berisi dua kotak di atas setiap aplikasi dibuka, atau dibuka lagi
  setelah ditinggal 1 jam atau lebih. Pop-up harus ditutup dengan **OK**.
- **Label cetak**: logo, NAMA, ALAMAT, dan NO. HP (huruf besar, tebal), dan footer *sambabylaundry.com* rata tengah (v1.6).
  Nama dan alamat selalu 1 baris (v1.6). Nama yang panjang dikecilkan dulu (paling kecil 26 px);
  kalau masih terlalu panjang, nama dan alamat dipotong dengan "…" supaya kertas hemat.

## Persiapan

1. Worker Cloudflare **sbl-kasir** v8.7 atau lebih baru sudah ter-deploy di kasir.sambabylaundry.com.
2. Alamat server (https://kasir.sambabylaundry.com) dan kunci API sudah tertanam di
   `Config.kt`. Tidak ada menu untuk mengubahnya; kalau kunci API diganti di Cloudflare,
   ubah `Config.API_KEY` lalu build ulang.
3. Pairing printer lewat menu Bluetooth HP, lalu pilih di menu ⋮ → **Pilih Printer**
   (atau otomatis ditanya saat pertama kali menekan Print).

## Build

1. Ekstrak zip, buka folder `SambabylaundryLabel` di **Android Studio** (File → Open).
2. Tunggu Gradle sync selesai (butuh internet saat pertama kali).
3. **Build → Generate Signed App Bundle / APK → APK**, pakai **keystore yang sama** setiap rilis.

Catatan versi: `versionName` = 1.6, `versionCode` = 42 (di `app/build.gradle`).
Setiap rilis baru: naikkan keduanya dan tambahkan baris di *Riwayat versi*.
Server mengunci versi lama: begitu versi baru dibuka di satu HP, HP yang masih memakai versi
lama menampilkan pesan *Perlu Update Aplikasi* sampai APK terbaru di-install.

## Struktur kode

| File | Isi |
|---|---|
| `MainActivity.kt` | Layar utama, menu, pop-up peringatan, cetak label |
| `ApiClient.kt` | Ambil data `?api=monitor`, centang packing `?api=packing` |
| `Models.kt` | Model data transaksi, alerts Express & catatan |
| `TransaksiAdapter.kt` | Kartu transaksi |
| `RingkasanAdapter.kt` | Kotak Express & Catatan di atas daftar |
| `LamaProses.kt` | Teks lama proses (cadangan bila backend tidak mengirim) |
| `ThermalPrinter.kt` | Gambar label & kirim ke printer (ESC/POS) |
| `Config.kt` | Alamat server & kunci API (tetap) |
| `Prefs.kt` | Simpan printer terpilih & status kunci versi |

## Riwayat versi
| Versi | Build | Perubahan |
|---|---|---|
| 1.6 | 42 | Nama dan alamat di label dibatasi 1 baris; yang kepanjangan dipotong dengan "…" (hemat kertas thermal); footer *sambabylaundry.com* rata tengah; nama aplikasi jadi *Cetak Label SBL*. |
| 1.5 | 41 | Packing dicentang setelah Print ditekan sebanyak jumlah barang; tombol *Print x/y* (perlu Worker v8.7). |
| 1.4 | 40 | Centang *Packing* otomatis di web Kasir setelah label berhasil dicetak (perlu Worker v8.5). |
| 1.3 | 39 | Kunci versi dari server (pesan *Perlu Update Aplikasi*). |
| 1.2 | 38 | Pindah ke server Kasir Cloudflare; kunci API tertanam; menu *Atur URL Server* dihapus. |
| 1.1 | 37 | Versi terakhir yang memakai Google Sheets + Apps Script. |
