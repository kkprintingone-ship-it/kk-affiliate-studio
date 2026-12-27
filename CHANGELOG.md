# Changelog

## [1.0.0] - 2026-12-27
### Added
- Dashboard ringkasan produk, konten, jadwal, dan pesanan yang dicatat.
- Database produk affiliate TikTok Shop dan Shopee dengan tambah, edit, hapus, dan pencarian.
- Generator template untuk naskah video, hook, caption, CTA, dan hashtag.
- Generator ide konten harian.
- Unggah, kompresi, dan hapus foto produk.
- Kalender bulanan dan manajemen jadwal posting.
- Riwayat draf konten, tampilan detail hasil, dan penanda status sudah posting.
- Laporan performa berdasarkan input manual dengan grafik tayangan.
- Layout responsif untuk desktop dan ponsel.

### Notes
- Penyimpanan lokal browser; belum ada sinkronisasi cloud.
- Generator menggunakan template lokal, bukan AI eksternal.
- API marketplace belum dihubungkan; metrik dimasukkan manual.

## [1.1.0] - 2026-12-27
### Added
- Storyboard Studio dengan alur hook, masalah, pengenalan produk, demonstrasi, manfaat, dan CTA.
- Setiap adegan dilengkapi durasi, arahan visual, gerakan kamera, teks layar, voice-over, dan prompt visual AI.
- Storyboard tersimpan dalam LocalStorage dan dapat disalin atau dijadwalkan.
- Struktur penyimpanan lama tetap dipertahankan; properti storyboard ditambahkan dengan fallback untuk data lama.
### Notes
- Storyboard dibuat menggunakan template lokal; prompt visual dapat digunakan pada layanan pembuat gambar/video AI pilihan pengguna.
- Belum ada pembuatan video atau gambar otomatis dari prompt.


## [1.2.0] - 2026-12-27
### Added
- Alur terhubung dari Generator Konten ke Storyboard Studio melalui tombol Buat Storyboard.
- Brief storyboard otomatis diisi dari topik, platform, gaya, dan naskah/caption konten yang sudah dibuat.
### Notes
- Pengguna tetap dapat meninjau dan melengkapi brief sebelum membuat storyboard.
- Integrasi AI gambar/video/voice-over eksternal belum diaktifkan; memerlukan backend aman dan API key layanan terkait.


## [1.3.0] - 2026-12-27
### Added
- Generator Konten kini otomatis membuat storyboard sesuai topik, platform, gaya, dan durasi yang dipilih.
- Tombol Salin Paket Lengkap menggabungkan naskah, caption, CTA, hashtag, dan seluruh adegan storyboard.
- Setiap paket konten menyimpan hubungan ke storyboard yang dibuat bersamanya.
### Notes
- Storyboard tetap berbasis template lokal dan prompt visual; belum menghasilkan file video atau audio secara otomatis.
- Data tetap disimpan secara lokal pada browser pengguna.


## [1.4.0] - 2026-12-27
### Added
- AI Visual Studio untuk membuat prompt gambar per adegan dari storyboard tersimpan.
- Pilihan gaya visual dan rasio gambar 9:16, 1:1, 4:5, dan 16:9.
- Salin prompt per adegan atau seluruh prompt dalam satu paket.
### Notes
- Fitur ini merupakan prompt studio; belum mengirim permintaan ke API pembuat gambar eksternal.
- API key tidak disimpan di frontend. Integrasi generasi gambar otomatis membutuhkan backend aman dan penyedia layanan yang dipilih.


## [1.5.0] - 2026-12-27
### Added
- ChatGPT Content Studio untuk menyusun prompt terarah dari brief dan data produk affiliate.
- Prompt meminta ChatGPT membuat konsep, pilihan hook, naskah, storyboard rinci, caption TikTok dan Shopee Video, CTA, hashtag, cover, serta checklist verifikasi.
- Area untuk menempel hasil ChatGPT dan menyimpan paket konten secara lokal di browser.
- Daftar paket tersimpan dengan fitur lihat, salin, dan hapus.
### Notes
- Tidak menggunakan API berbayar atau terhubung otomatis ke ChatGPT. Pengguna menyalin prompt ke ChatGPT dan menempel hasilnya kembali.
- Semua data paket disimpan di LocalStorage browser pengguna.
