# Security Checklist — Tugas 12

**Nama:** Clara Desmiati  
**NIM:** 230660221005  
**Kelas:** SI-VIIA  
**Aplikasi:** SIAngkut

| No. | Pemeriksaan Keamanan | Status | Bukti/Keterangan |
|---|---|---|---|
| 1 | Input wajib sudah divalidasi | Selesai | Validasi nama, alamat, dan keterangan pada `lib/services/validasi_input.dart`. |
| 2 | Format dan panjang input diperiksa | Selesai | Setiap validator memeriksa input kosong serta batas panjang karakter. |
| 3 | HTTPS digunakan untuk pengiriman data sensitif | Belum | Aplikasi belum terhubung ke backend atau server. |
| 4 | Token tidak ditulis langsung di source code | Belum | Aplikasi belum memiliki autentikasi dan penggunaan token. |
| 5 | Token tidak ditampilkan di log | Belum | Belum terdapat pengelolaan token maupun proses autentikasi. |
| 6 | Token dihapus saat logout | Belum | Aplikasi belum memiliki fitur login dan logout. |
| 7 | Permission sesuai dengan fitur aplikasi | Selesai | Akses galeri digunakan ketika pengguna memilih foto bukti laporan. |
| 8 | Penolakan permission ditangani | Sebagian | Layanan pemilihan foto memiliki penanganan kesalahan permission. Pengujian penolakan permission pada perangkat masih perlu dilakukan. |
| 9 | Pesan error tidak membocorkan data sensitif | Selesai | Pesan validasi hanya menampilkan informasi kesalahan input. |
| 10 | Dependency dan keterbatasan keamanan didokumentasikan | Selesai | Dependency dan keterbatasan keamanan dijelaskan pada `README.md`. |

## Kesimpulan

Aplikasi SIAngkut telah menerapkan validasi dasar pada input nama, alamat, dan keterangan laporan. Penggunaan akses galeri disesuaikan dengan kebutuhan fitur pemilihan foto bukti laporan. Namun, beberapa aspek keamanan seperti HTTPS, autentikasi, dan pengelolaan token belum diterapkan karena aplikasi belum terhubung dengan backend atau server.