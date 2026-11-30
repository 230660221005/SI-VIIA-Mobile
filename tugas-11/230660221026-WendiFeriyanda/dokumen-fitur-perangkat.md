# Dokumen Fitur Perangkat — Tugas 11 SI RAKUS

## 1. Fitur yang dipilih

Fitur yang dipilih adalah **kamera untuk memindai barcode/ISBN buku**. Fitur ini mendukung kebutuhan F-02, yaitu pencarian buku. Mahasiswa dapat memindai barcode untuk mendapatkan kode, kemudian memakai kode tersebut sebagai kata kunci pencarian pada katalog.

## 2. Analisis kebutuhan

| Elemen | Penjelasan |
|:--|:--|
| Aktor | Mahasiswa/pengguna SI RAKUS |
| Tujuan | Mempermudah pencarian buku tanpa mengetik kode secara manual |
| Proses bisnis | Membuka katalog, memilih tombol pindai, memindai barcode, lalu menggunakan kode untuk mencari buku |
| Data keluaran | Teks nilai barcode/ISBN yang dibaca kamera |
| Kebutuhan terkait | F-02 — pencarian buku |
| Dependency | `mobile_scanner: ^7.5.0` |
| Platform pengujian | Flutter Web pada Chrome melalui `localhost` |

## 3. Alur dan penanganan kondisi

| Kondisi | Perilaku aplikasi |
|:--|:--|
| Izin kamera diberikan | Pemindai membuka kamera dan menunggu barcode |
| Izin kamera ditolak | Aplikasi menampilkan pesan izin ditolak dan petunjuk untuk mengizinkan kamera |
| Kamera/perangkat mengalami kendala | Aplikasi menampilkan pesan kendala dan menyediakan tombol Coba Lagi |
| Barcode berhasil dibaca | Kode ditampilkan dan dapat digunakan untuk pencarian katalog |
| Pengguna membatalkan | Halaman pemindai ditutup dengan nilai `null`; kata kunci lama tidak ditimpa |
| Kode tidak ada pada katalog | Pencarian menampilkan data tidak ditemukan; kondisi ini bukan error pemindai |
| Kode cocok dengan data katalog | Data buku yang sesuai ditampilkan |

## 4. Data dan integrasi

Pemindai menghasilkan nilai barcode dalam bentuk teks. Agar pencarian dapat menemukan buku, model `DataBuku` dan data katalog perlu memiliki field `kodeBarcode`. Pencarian membandingkan kode yang dibaca kamera dengan nilai `kodeBarcode` pada data buku.

QR untuk pengujian berisi `DEMO-RAKUS-BOOK-001`. Kode tersebut hanya kode demo, bukan ISBN resmi. Saat diuji, pencarian pertama menunjukkan belum ada data yang cocok. Setelah data buku dengan kode tersebut tersedia, hasil pencarian menampilkan buku yang sesuai.

## 5. Batasan

1. Pemindai tidak otomatis memperoleh judul, penulis, atau detail buku dari barcode.
2. Buku hanya ditemukan bila data katalog memiliki `kodeBarcode` yang sama.
3. Pengujian web membutuhkan kamera dan izin browser. Pengujian dilakukan melalui `localhost`.
4. Fitur belum terhubung dengan sistem barcode/Libsys perpustakaan yang sebenarnya.
