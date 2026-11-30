# Tugas 11 — Integrasi Fitur Perangkat SI RAKUS

## 1. Fitur yang dikembangkan

Fitur yang dipilih adalah **pemindaian barcode/ISBN buku menggunakan kamera**. Mahasiswa dapat memindai barcode, lalu menggunakan hasilnya sebagai kata kunci pencarian pada katalog SI RAKUS. Fitur ini mendukung kebutuhan F-02 (pencarian buku).

Implementasi menggunakan package `mobile_scanner` dan memisahkan proses pemindaian ke service agar logika kamera tidak seluruhnya berada di dalam widget halaman.

## 2. Dependency

Pastikan dependency berikut terdapat satu kali pada bagian `dependencies` di `pubspec.yaml` proyek utama:

```yaml
mobile_scanner: ^7.5.0
```

Jalankan dari folder utama proyek:

```bash
flutter pub get
flutter run -d chrome
```

Akses kamera pada Chrome perlu diizinkan. Pengujian web dijalankan melalui `localhost`.

## 3. Isi paket

```text
Tugas-11-SI-RAKUS-Final/
├── README.md
├── dokumen-fitur-perangkat.md
├── skenario-pengujian.md
├── refleksi.md
├── INTEGRASI-KATALOG.md
├── lib/
│   ├── services/pemindai_barcode_service.dart
│   └── pages/halaman_pindai_buku.dart
└── assets/
    ├── qr-uji-demo.png
    └── bukti-pengujian/
```

Paket ini berisi dokumentasi, file pemindai, QR uji, dan screenshot yang tersedia. **Paket ini bukan keseluruhan project Flutter**: gabungkan file pemindai ke project SI RAKUS yang sudah berisi halaman katalog dan modul Tugas 10. Jangan mengganti `main.dart` project aktif dengan file contoh yang tidak menyertakan seluruh halaman project.

## 4. Alur kerja fitur

1. Pengguna membuka menu Pindai Barcode.
2. Aplikasi meminta atau menggunakan izin kamera.
3. Kamera membaca barcode/QR dan menghasilkan teks kode.
4. Pengguna memilih tombol untuk menggunakan kode pada pencarian.
5. Halaman katalog menerima kode dan mencari kecocokan pada field `kodeBarcode`.
6. Jika cocok, data buku ditampilkan. Jika tidak cocok, aplikasi menampilkan kondisi data tidak ditemukan.
7. Jika pengguna membatalkan pemindaian, halaman pemindai mengembalikan `null` sehingga kata kunci sebelumnya tidak ditimpa.

## 5. Hasil pengujian

Pengujian dilakukan pada Flutter Web melalui Chrome pada **30 November 2026**. Berdasarkan pengujian yang disampaikan, skenario utama berhasil. Rincian hasil aktual dan bukti yang tersedia dicatat pada `skenario-pengujian.md`.

Bukti screenshot yang tersedia:

- `screenshot-scan-berhasil.png` — kode QR berhasil dipindai.
- `screenshot-barcode-tidak-ditemukan.png` — kode pencarian belum memiliki data buku yang cocok.
- `screenshot-barcode-ditemukan.png` — data buku ditemukan setelah kode barcode yang cocok tersedia.
- `screenshot-izin-kamera-ditolak.png` — aplikasi menampilkan pesan izin kamera ditolak dan tombol Coba Lagi.
- `screenshot-beranda-modul.png` — halaman utama yang menampilkan modul Tugas 9, Tugas 10, dan Tugas 11.

Untuk skenario pembatalan dan kamera/perangkat tidak tersedia, hasil dicatat berdasarkan konfirmasi pengujian. Screenshot khusus untuk dua skenario tersebut belum disertakan dalam paket ini.

## 6. Batasan implementasi

- Pemindai hanya membaca teks barcode/QR; pemindai tidak otomatis mengambil informasi buku dari internet.
- Kode hasil scan harus sama dengan nilai `kodeBarcode` pada data katalog.
- `DEMO-RAKUS-BOOK-001` pada QR uji merupakan kode demo, bukan ISBN resmi.
- Backend yang digunakan dalam latihan merupakan REST API simulasi dan bukan sistem Libsys perpustakaan.
- Kesesuaian hasil pencarian bergantung pada ketersediaan kode barcode pada data buku.

## 7. Deklarasi penggunaan AI

ChatGPT digunakan sebagai alat bantu untuk memahami penggunaan package pemindai, memisahkan service dan halaman, menyusun alur integrasi barcode ke pencarian katalog, serta menyiapkan dokumentasi dan skenario pengujian. Implementasi dijalankan dan diuji sendiri pada aplikasi SI RAKUS. Penulis tetap bertanggung jawab memeriksa kode, hasil pengujian, dan isi laporan sebelum dikumpulkan.

## 8. Pemeriksaan sebelum dikumpulkan

- [ ] Pastikan dependency `mobile_scanner` tercantum satu kali di `pubspec.yaml`.
- [ ] Pastikan kedua file pada folder `lib/` sudah masuk ke project utama.
- [ ] Pastikan tombol pemindai tersambung ke pencarian katalog.
- [ ] Pastikan field `kodeBarcode` ikut dibaca dan dibandingkan dalam pencarian.
- [ ] Jalankan `flutter pub get` dan `flutter analyze` dari project utama.
- [ ] Periksa kembali nama, NIM, kelas, dan struktur folder repository sesuai ketentuan dosen.
- [ ] Lengkapi screenshot khusus pembatalan/kamera tidak tersedia bila dosen meminta bukti per skenario.
