# Skenario Pengujian — Tugas 11 SI RAKUS

**Tanggal pengujian:** 30 November 2026  
**Platform:** Flutter Web pada Google Chrome (`localhost`)  
**Status umum:** Skenario utama dikonfirmasi berhasil. Kolom bukti membedakan screenshot yang tersedia dan hasil yang dikonfirmasi tanpa screenshot terpisah.

| No. | Skenario | Langkah pengujian | Expected Result | Hasil Aktual | Status/Bukti |
|:--:|:--|:--|:--|:--|:--|
| 1 | Pemindaian berhasil | Izinkan kamera dan arahkan kamera ke QR/barcode yang dikenal | Kode terbaca dan ditampilkan; tersedia tindakan untuk menggunakan kode | Kode `DEMO-RAKUS-BOOK-001` berhasil dibaca dan dapat diteruskan ke pencarian katalog | **Berhasil** — `screenshot-scan-berhasil.png` |
| 2 | Pengguna membatalkan | Buka halaman pemindai lalu tekan tombol kembali/batalkan | Halaman pemindai tertutup; tidak ada kode baru yang dikirim dan kata kunci sebelumnya tidak ditimpa | Pembatalan berjalan dan pengguna kembali ke halaman sebelumnya tanpa mengirim kode hasil scan | **Berhasil menurut konfirmasi pengujian** — screenshot khusus tidak disertakan |
| 3 | Izin kamera ditolak | Blokir/tolak izin kamera dari pengaturan Chrome, lalu buka pemindai | Pesan izin kamera ditolak dan petunjuk pengaturan izin ditampilkan | Aplikasi menampilkan “Izin kamera ditolak”, petunjuk untuk mengizinkan kamera, dan tombol Coba Lagi | **Berhasil** — `screenshot-izin-kamera-ditolak.png` |
| 4 | Kamera/perangkat mengalami kendala | Jalankan pemindai ketika kamera tidak tersedia/akses kamera mengalami kendala | Aplikasi menampilkan pesan kendala dan menyediakan tindakan pemulihan atau kembali | Kondisi kendala pemindai berhasil diuji dan aplikasi menampilkan penanganan error sesuai alur yang disediakan | **Berhasil menurut konfirmasi pengujian** — screenshot khusus kamera tidak tersedia belum disertakan |
| 5 | Kode belum ditemukan di katalog | Masukkan/pindai kode demo ketika belum ada data buku dengan `kodeBarcode` yang sama | Pencarian menampilkan kondisi data tidak ditemukan, bukan error scanner | Katalog menampilkan pesan belum ada data buku yang sesuai | **Berhasil** — `screenshot-barcode-tidak-ditemukan.png` |
| 6 | Kode ditemukan di katalog | Tambahkan data buku dengan `kodeBarcode` yang sama, lalu cari kembali kode tersebut | Data buku yang sesuai muncul pada hasil pencarian | Setelah data contoh dengan kode yang sama tersedia, buku “Dasar Pemrograman” tampil pada hasil pencarian | **Berhasil** — `screenshot-barcode-ditemukan.png` |
| 7 | Coba lagi setelah izin dipulihkan | Izinkan kembali kamera dari pengaturan browser dan jalankan pemindai lagi | Kamera dapat digunakan kembali bila perangkat tersedia dan izin telah diberikan | Pemindaian kembali dapat digunakan setelah akses kamera diizinkan | **Berhasil menurut konfirmasi pengujian** — screenshot khusus percobaan ulang tidak disertakan |

## Catatan bukti

Screenshot di folder `assets/bukti-pengujian/` merupakan hasil tangkapan layar aplikasi yang diberikan saat pengujian. Tidak dibuat screenshot pengganti untuk skenario yang belum memiliki bukti visual. Bila dosen meminta satu screenshot untuk setiap skenario, ambil screenshot tambahan untuk skenario pembatalan, kamera/perangkat tidak tersedia, dan coba lagi setelah izin dipulihkan.
