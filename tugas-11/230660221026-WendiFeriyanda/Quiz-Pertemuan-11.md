# Quiz Pertemuan 11 — Fitur Perangkat Sesuai Kebutuhan

**Mata Kuliah:** Pemrograman Aplikasi Bergerak  
**Pertemuan:** 11  
**CPMK:** CPMK-3  
**Studi Kasus:** SI RAKUS (Sistem Rak Kampus)
**Nama:** Wendi Feriyanda (230660221026)
---

## Soal 1 — Pemilihan Fitur

Pemilihan fitur perangkat harus disesuaikan dengan kebutuhan pengguna dan proses bisnis aplikasi, bukan hanya karena perangkat menyediakan fitur tersebut.

Contoh pada SI RAKUS adalah penggunaan **kamera untuk memindai barcode atau ISBN buku**.

Alasannya, mahasiswa terkadang kesulitan mencari buku dengan mengetik judul secara lengkap. Dengan kamera, mahasiswa dapat memindai barcode buku dan sistem menggunakan kode ISBN untuk mencari informasi buku di katalog.

Fitur ini mendukung F-02, yaitu pencarian buku. Namun, penerapannya memerlukan data ISBN pada katalog dan mekanisme pembacaan barcode. Kedua hal tersebut belum termasuk implementasi SI RAKUS yang sudah dibuat.

## Soal 2 — Permission

Permission adalah izin yang diminta aplikasi kepada pengguna untuk mengakses fitur atau sumber daya tertentu pada perangkat, seperti kamera, lokasi, atau penyimpanan.

Permission diperlukan karena tidak semua aplikasi boleh mengakses fitur perangkat tanpa persetujuan pengguna.

Contoh pada SI RAKUS adalah ketika mahasiswa ingin menggunakan kamera untuk memindai barcode buku.

Kondisi yang harus ditangani:

1. **Permission diminta:** Aplikasi menjelaskan tujuan penggunaan kamera dan meminta izin kepada pengguna.
2. **Permission diberikan:** Aplikasi dapat membuka kamera dan melanjutkan proses pemindaian.
3. **Permission ditolak:** Aplikasi tidak memaksakan penggunaan kamera. Mahasiswa tetap dapat mencari buku secara manual menggunakan kolom pencarian.
4. **Permission tidak tersedia:** Apabila perangkat tidak mendukung kamera atau fitur tidak dapat digunakan, aplikasi memberikan pemberitahuan dan menyediakan alternatif pencarian manual.

Dengan penanganan tersebut, mahasiswa tetap dapat menggunakan fungsi utama SI RAKUS meskipun tidak memberikan izin kamera.

## Soal 3 — Pembatalan Pemilihan

`XFile?` merupakan tipe data yang digunakan untuk menyimpan informasi file yang dipilih, misalnya gambar dari kamera atau galeri menggunakan package `image_picker`.

Tanda `?` menunjukkan bahwa variabel tersebut boleh memiliki nilai `null`.

Apabila `XFile?` bernilai `null`, artinya pengguna membatalkan proses pemilihan gambar dan tidak memilih file apa pun.

Contoh:

```dart
final XFile? gambar = await picker.pickImage(
  source: ImageSource.gallery,
);

if (gambar == null) {
  return;
}
```

Pada contoh tersebut, apabila pengguna membatalkan pemilihan gambar, program berhenti menjalankan proses selanjutnya.

Dalam SI RAKUS, apabila mahasiswa membatalkan pemilihan gambar sampul buku, aplikasi sebaiknya tetap berada pada halaman sebelumnya dan tidak menampilkan pesan bahwa terjadi kesalahan.

**Penting:** Pembatalan oleh pengguna bukan berarti aplikasi mengalami error. Aplikasi hanya perlu mempertahankan kondisi sebelumnya.

## Soal 4 — Service Layer

Service layer merupakan bagian aplikasi yang bertugas mengelola proses penggunaan fitur perangkat, seperti membuka kamera, memilih gambar dari galeri, dan menangani hasil pemilihan file.

Contohnya, pada SI RAKUS kita dapat membuat service khusus bernama `KameraService` untuk menangani proses pemindaian barcode buku.

Perbedaan tanggung jawabnya:

| Service Layer | Widget |
|---|---|
| Memanggil package kamera | Menampilkan tombol scan |
| Mengelola proses permission | Menampilkan pesan izin |
| Mengambil hasil gambar atau pemindaian | Menampilkan hasil pada layar |
| Menangani kegagalan fitur perangkat | Menampilkan pesan error |
| Mengembalikan hasil ke halaman | Memperbarui tampilan menggunakan state |

Mengapa harus dipisahkan?

Jika seluruh pemanggilan package dan pengelolaan permission ditulis langsung di widget, kode halaman menjadi terlalu panjang dan sulit dikelola.

Dengan service layer, kode lebih terstruktur, mudah digunakan kembali, dan lebih mudah diperbaiki apabila terjadi kesalahan pada fitur perangkat.

## Soal 5 — State Fitur Perangkat

Ketika menggunakan fitur perangkat, aplikasi perlu menangani beberapa kondisi agar pengguna memahami proses yang sedang berlangsung.

State minimal yang dapat diterapkan:

| State | Penjelasan | Respons aplikasi |
|---|---|---|
| Idle | Belum ada aktivitas | Menampilkan tombol scan |
| Loading | Kamera atau proses pemindaian sedang berjalan | Menampilkan indikator proses |
| Success | Pemindaian berhasil | Menampilkan hasil ISBN atau data buku |
| Cancelled | Pengguna membatalkan pemilihan | Kembali ke kondisi sebelumnya |
| Permission Denied | Pengguna menolak izin | Memberikan informasi dan alternatif |
| Error | Terjadi kegagalan teknis | Menampilkan pesan kesalahan |

Perbedaan penanganannya:

- **Berhasil:** Sistem menerima hasil pemindaian dan menggunakannya untuk mencari buku.
- **Dibatalkan:** Sistem tidak perlu menampilkan pesan error karena pengguna memang memilih untuk membatalkan tindakan.
- **Permission ditolak:** Sistem tidak melanjutkan penggunaan kamera dan menyediakan pencarian buku secara manual.

Dengan membedakan setiap state, aplikasi SI RAKUS dapat memberikan pengalaman penggunaan yang lebih baik dan tidak membingungkan mahasiswa.

---

## Ringkasan Konsep

| Istilah | Makna sederhana |
|---|---|
| Device Feature | Fitur bawaan perangkat seperti kamera, GPS, dan sensor. |
| Permission | Izin untuk mengakses fitur perangkat. |
| `XFile` | Objek yang mewakili file gambar atau berkas yang dipilih. |
| `null` | Tidak ada file yang dipilih, misalnya karena pengguna membatalkan. |
| Service Layer | Tempat mengelola logika penggunaan fitur perangkat. |
| State | Kondisi aplikasi ketika fitur perangkat digunakan. |

**Catatan ruang lingkup SI RAKUS:** Kamera pemindai barcode di atas merupakan usulan pengembangan untuk mendukung pencarian buku, bukan fitur yang sudah ada di aplikasi. Implementasinya membutuhkan tambahan field ISBN dan package pemindai barcode.
