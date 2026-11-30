# Quiz Pertemuan 12 - Validasi dan Keamanan

**Nama:** Clara Desmiati  
**NIM:** 230660221005  
**Kelas:** SI-VIIA

### 1. Apa perbedaan validasi client dan validasi server? Mengapa validasi Flutter saja belum cukup?

Validasi client dilakukan langsung pada aplikasi sebelum data dikirim atau diproses. Validasi server dilakukan pada backend untuk memastikan data yang diterima benar dan sesuai aturan. Validasi Flutter saja belum cukup karena pengguna masih dapat memanipulasi request atau mengirim data tanpa melalui aplikasi. Oleh karena itu, keduanya diperlukan agar data lebih aman dan sesuai aturan.

### 2. Apa risiko mengirim token melalui HTTP dan bagaimana cara memperbaikinya?

Pengiriman token melalui HTTP berisiko karena data dapat disadap ketika dikirim melalui jaringan. Cara memperbaikinya adalah menggunakan HTTPS agar komunikasi antara aplikasi dan server terenkripsi sehingga token lebih terlindungi.

### 3. Mengapa token harus disimpan di secure storage dan tidak ditulis di source code atau log?

Token merupakan informasi rahasia yang dapat digunakan untuk mengakses akun atau layanan. Token sebaiknya disimpan menggunakan secure storage, tidak ditulis langsung di source code, dan tidak ditampilkan di log. Ketika pengguna logout, token juga harus dihapus dari penyimpanan agar tidak dapat digunakan kembali dari perangkat.

### 4. Apa masalah jika aplikasi meminta permission kamera saat pertama kali dibuka padahal fitur foto hanya digunakan ketika membuat laporan?

Permintaan permission terlalu awal dapat membuat pengguna merasa terganggu dan tidak memahami alasan aplikasi membutuhkan akses tersebut. Sebaiknya permission diminta ketika pengguna membuka fitur yang membutuhkan akses foto. Dengan begitu, pengguna mengetahui tujuan permintaan permission dan dapat memberikan izin sesuai kebutuhan.

### 5. Sebutkan lima pemeriksaan keamanan pada project mobile beserta buktinya.

1. **Validasi input wajib:** dilakukan menggunakan fungsi validator pada file `lib/services/validasi_input.dart` untuk memastikan nama, alamat, dan keterangan laporan tidak kosong.
2. **Pemeriksaan format dan panjang input:** dilakukan melalui validator yang membatasi panjang karakter nama, alamat, dan keterangan.
3. **Penggunaan HTTPS:** belum diterapkan karena aplikasi SIAngkut belum terhubung dengan backend atau server.
4. **Keamanan token:** belum diterapkan karena aplikasi belum memiliki fitur login dan autentikasi yang menggunakan token.
5. **Permission dan penanganan kesalahan:** pemilihan foto dilakukan melalui `lib/services/foto_service.dart`. Aplikasi juga memiliki penanganan ketika pengguna membatalkan pemilihan foto atau terjadi kesalahan saat memilih foto.

Berdasarkan pemeriksaan tersebut, validasi input dan fitur pemilihan foto sudah diterapkan pada aplikasi SIAngkut. Sementara itu, HTTPS dan pengelolaan token belum diterapkan karena aplikasi belum terhubung dengan backend.