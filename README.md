# KK Affiliate Studio

Aplikasi web responsif untuk mengelola pekerjaan TikTok Affiliate dan Shopee Affiliate.

## Fitur versi 1.0.0
- Database produk affiliate: tambah, edit, hapus, pencarian, platform, kategori, harga, komisi, tautan, dan catatan.
- Generator skrip video berdasarkan brief produk, durasi, platform, gaya, dan keunggulan yang diinput.
- Generator hook, caption, CTA, dan hashtag; hasil dapat disalin.
- Ide konten harian yang dapat diacak ulang.
- Manajemen foto produk: unggah, kompresi gambar di browser, dan hapus.
- Kalender bulanan dan daftar jadwal posting.
- Riwayat paket konten yang dibuat.
- Laporan metrik manual: tayangan, klik, pesanan, dan komisi.
- Desain responsif untuk desktop dan perangkat seluler.

## Menjalankan aplikasi
Buka `index.html` di browser modern. Untuk menghosting gratis di GitHub:
1. Buka Settings → Pages.
2. Pilih Deploy from a branch.
3. Pilih branch `main` dan folder `/ (root)`.
4. Simpan dan tunggu GitHub Pages menerbitkan situs.

## Struktur proyek
- `index.html`: struktur halaman dan dialog.
- `styles.css`: desain responsif.
- `app.js`: logika produk, generator, kalender, foto, riwayat, dan laporan.
- `README.md`: dokumentasi ini.
- `CHANGELOG.md`: riwayat perubahan.

## Penyimpanan dan integrasi
Saat ini data disimpan di browser menggunakan LocalStorage dengan key `kkAffiliateStudio.v1`. Data tidak tersinkron otomatis antarperangkat dan dapat hilang bila data situs/browser dihapus. Foto diubah menjadi JPEG berukuran lebih ringan sebelum disimpan sebagai data URL. Perhatikan kapasitas penyimpanan browser; simpan hanya foto yang diperlukan.

Generator saat ini menggunakan template lokal dan input pengguna, bukan model AI eksternal. Data performa affiliate diinput manual, bukan diambil langsung dari API TikTok/Shopee. Integrasi resmi memerlukan persetujuan API, kredensial, dan backend server; jangan pernah menaruh secret API di JavaScript frontend.

## Prinsip pengembangan
- Jangan menghapus fitur yang sudah berjalan saat menambah modul.
- Pertahankan kompatibilitas skema penyimpanan atau buat migrasi ketika skema berubah.
- Uji alur tambah/edit/hapus serta tampilan mobile setelah setiap perubahan.
- Catat perubahan pada `CHANGELOG.md`.
