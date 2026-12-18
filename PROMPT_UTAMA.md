# PROMPT UTAMA — Aplikasi Kasir "Es Teh Teras" (Android APK)

> Cara pakai: buka folder proyek ini di Claude Code (atau Cursor / Windsurf / Lovable), lalu tempel isi di antara garis `=== MULAI ===` dan `=== SELESAI ===` ke chat. Pastikan folder `docs/`, `data/`, `database/`, dan `starter/` ikut berada di folder kerja agar AI bisa membacanya.

=== MULAI ===

Kamu adalah Senior Mobile Engineer + UI/UX Designer. Bangun aplikasi **kasir (POS) Android** untuk usaha minuman bernama **"Es Teh Teras"** sampai bisa di-build menjadi **APK release**.

## 1. Konteks Bisnis
- Usaha: kedai es teh / minuman teh kekinian skala kecil-menengah (1 outlet, 1–3 kasir).
- Pengguna utama: kasir (cepat, sering sibuk, sering berdiri) dan pemilik (melihat laporan).
- Perangkat: HP Android / tablet kecil, kadang internet tidak stabil → **wajib offline-first**.
- Bahasa antarmuka: **Bahasa Indonesia**. Mata uang: **Rupiah (Rp 12.000, tanpa desimal)**. Zona waktu: **WIB (Asia/Jakarta)**.

## 2. Baca Dulu (sumber kebenaran)
Sebelum menulis kode, baca semua file berikut dan patuhi isinya:
1. `docs/PRD.md` — fitur, alur, aturan bisnis, kriteria penerimaan
2. `docs/DESIGN_SYSTEM.md` — warna, tipografi, komponen, gaya visual
3. `database/schema.sql` — skema data (terjemahkan ke Drift/SQLite)
4. `data/menu_es_teh_teras.json` — data menu awal (seed)
5. `docs/STRUKTUR_PROYEK.md` — arsitektur dan struktur folder
6. `starter/` — `pubspec.yaml` dan tema awal; gunakan sebagai titik awal, boleh diperbaiki

Jika ada konflik antar dokumen, urutan prioritas: PRD → Design System → Struktur Proyek.

## 3. Tech Stack (tetap, jangan diganti tanpa alasan kuat)
- Flutter (stable terbaru) + Dart, Material 3
- State management: Riverpod
- Navigasi: go_router
- Database lokal: Drift (SQLite), migrasi terversi
- Cetak struk: Bluetooth thermal printer 58mm (ESC/POS) + opsi bagikan struk sebagai PDF/gambar
- Grafik laporan: fl_chart
- Arsitektur: feature-first + layer `data / domain / presentation`

## 4. Cara Kerja (WAJIB bertahap)
Kerjakan per fase. Di akhir tiap fase: jalankan `flutter analyze` dan `flutter test`, perbaiki semua error, lalu ringkas hasilnya dalam 3–5 baris sebelum lanjut.

- **Fase 1 — Fondasi:** inisialisasi proyek, tema, routing, database + seed menu, PIN login (kasir & owner).
- **Fase 2 — Kasir inti:** layar kasir, keranjang, varian ukuran, topping, level gula/es, diskon, pembayaran, kembalian.
- **Fase 3 — Struk & riwayat:** cetak/bagikan struk, riwayat transaksi, void dengan PIN owner.
- **Fase 4 — Manajemen:** CRUD menu & kategori & topping, stok bahan sederhana, buka/tutup shift kas.
- **Fase 5 — Laporan & pengaturan:** dashboard, laporan harian/mingguan/bulanan, produk terlaris, ekspor CSV, backup/restore, pengaturan toko.
- **Fase 6 — Rilis:** ikon aplikasi, splash, nama paket, signing, build APK release, `docs/BUILD_APK.md` dijalankan.

## 5. Standar Kualitas "Profesional"
- Tampilan konsisten dengan `docs/DESIGN_SYSTEM.md`; tidak ada warna/ukuran hardcode di widget (semua lewat theme/token).
- Layar kasir harus bisa dipakai **satu tangan**: tombol utama di bawah, target sentuh ≥ 48dp.
- Responsif: portrait HP (1 kolom + bottom sheet keranjang) dan tablet/landscape (menu kiri, keranjang kanan).
- Semua daftar punya keadaan **loading, kosong, dan error** yang rapi.
- Validasi input (angka, harga > 0, nama wajib) dengan pesan Bahasa Indonesia yang jelas.
- Aksi berisiko (hapus menu, void transaksi, tutup shift) pakai dialog konfirmasi.
- Nilai uang disimpan sebagai **integer rupiah**, bukan double.
- Setiap transaksi disimpan **atomik** (satu transaksi database); nomor struk unik berformat `ETT-YYYYMMDD-0001`.
- Tidak ada permission yang tidak perlu (hanya Bluetooth + penyimpanan untuk backup bila diperlukan).
- Tulis unit test untuk: perhitungan total/diskon/kembalian, penomoran struk, dan repositori transaksi.
- Kode rapi, nama jelas, komentar hanya untuk logika yang tidak kentara.

## 6. Hal yang JANGAN dilakukan
- Jangan menambah fitur di luar PRD (mis. login online, cloud sync, pembayaran sungguhan) kecuali diminta.
- Jangan memakai paket yang sudah tidak dipelihara; cek versi dengan `flutter pub outdated`.
- Jangan membuat data fiktif selain seed di `data/`.
- Jangan commit file `key.properties` / keystore.

## 7. Keluaran Akhir
1. Proyek Flutter lengkap dan berjalan (`flutter run` tanpa error).
2. `build/app/outputs/flutter-apk/app-release.apk` berhasil dibuat.
3. `README.md` berisi cara menjalankan, PIN awal, dan cara cetak struk.
4. Daftar singkat hal yang belum selesai / asumsi yang kamu ambil.

Mulai dari **Fase 1**. Jika ada informasi yang benar-benar kurang, ajukan maksimal 3 pertanyaan sekaligus; jika tidak, ambil asumsi paling masuk akal dan catat di README.

=== SELESAI ===

## Variasi Prompt Singkat (untuk AI builder visual: Lovable / Bolt / FlutterFlow)

```
Buat UI aplikasi kasir Android "Es Teh Teras" (kedai es teh), gaya modern-profesional,
warna utama hijau teh #0F5B45 dengan aksen amber #D98A1F, latar krem #FAF7F2,
font Plus Jakarta Sans. Layar: Login PIN, Kasir (grid menu + keranjang), Pembayaran
(tunai/QRIS/transfer + tombol uang cepat), Struk, Riwayat, Laporan (grafik + terlaris),
Kelola Menu, Pengaturan. Bahasa Indonesia, Rupiah, tombol besar ramah satu tangan,
mendukung portrait HP dan layout dua panel di tablet.
```
