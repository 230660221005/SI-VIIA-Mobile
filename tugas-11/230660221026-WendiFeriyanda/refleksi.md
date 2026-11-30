# Refleksi — Tugas 11 SI RAKUS

Fitur perangkat yang saya pilih adalah pemindai barcode buku menggunakan kamera. Saya memilih fitur ini karena berhubungan dengan proses pencarian buku pada SI RAKUS. Dengan pemindai barcode, pengguna bisa memasukkan kode buku ke kolom pencarian tanpa mengetiknya secara manual.

Kesulitan yang saya temui adalah mengatur izin kamera pada browser dan memastikan kode yang berhasil dipindai benar-benar cocok dengan data buku di katalog. Saya mengetahui bahwa keberhasilan membaca barcode belum tentu berarti buku langsung ditemukan. Data katalog juga harus memiliki kode barcode yang sama.

Saya menangani pembatalan dengan mengembalikan nilai `null` agar pencarian sebelumnya tidak berubah. Ketika izin kamera ditolak atau pemindai mengalami kendala, aplikasi menampilkan pesan yang sesuai dan menyediakan tombol untuk mencoba lagi. Saya juga menguji kondisi kode tidak ditemukan dan kondisi kode berhasil menemukan data buku.

## Deklarasi penggunaan AI

ChatGPT digunakan sebagai alat bantu untuk memahami package `mobile_scanner`, menyusun pemisahan service dan halaman, membantu menghubungkan hasil scan ke pencarian katalog, serta menyusun dokumentasi dan skenario pengujian. Saya menjalankan aplikasi pada Chrome, mencoba pemindaian, pembatalan, kondisi izin kamera, dan pencarian barcode. Kode serta hasil pengujian tetap saya periksa sebelum dikumpulkan.

