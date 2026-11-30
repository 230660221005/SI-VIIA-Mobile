# Tugas 12 — Security Checklist dan Validasi Project

**Nama:** Clara Desmiati  
**NIM:** 230660221005  
**Kelas:** SI-VIIA  
**Mata Kuliah:** Pemrograman Aplikasi Bergerak  
**Aplikasi:** SIAngkut

## 1. Deskripsi Project

Tugas ini merupakan pengembangan aplikasi SIAngkut dengan fokus pada penerapan validasi input dan pemeriksaan keamanan aplikasi mobile.

SIAngkut merupakan aplikasi informasi dan pelaporan pengangkutan sampah di lingkungan Tanggulun, Cimalaka. Aplikasi ini menyediakan informasi jadwal pengangkutan sampah serta formulir pelaporan yang dilengkapi dengan fitur pemilihan foto sebagai bukti laporan.

Pada tugas ini, validasi diterapkan pada tiga input utama, yaitu nama pelapor, alamat, dan keterangan laporan. Selain itu, dilakukan pemeriksaan terhadap aspek keamanan aplikasi, termasuk pengelolaan izin akses galeri dan keterbatasan keamanan yang belum diterapkan.

## 2. Struktur Project

```text
230660221005-ClaraDesmiati/
├── kode-project/
│   ├── lib/
│   │   ├── main.dart
│   │   └── services/
│   │       ├── foto_service.dart
│   │       └── validasi_input.dart
│   ├── web/
│   │   ├── icons/
│   │   ├── favicon.png
│   │   ├── index.html
│   │   └── manifest.json
│   ├── .gitignore
│   ├── .metadata
│   ├── analysis_options.yaml
│   ├── pubspec.yaml
│   ├── pubspec.lock
│   └── README.md
├── jawaban-quiz-pertemuan-12.md
├── README.md
├── refleksi.md
├── security-checklist.md
└── validasi-input.md
```

## 3. Dependency

Dependency yang digunakan dalam project ini:

- Flutter SDK sebagai framework pengembangan aplikasi.
- `image_picker: ^1.1.2` untuk memilih foto bukti laporan dari galeri perangkat.

Dependency dikelola melalui file `pubspec.yaml` dan `pubspec.lock`.

## 4. Cara Menjalankan Aplikasi

1. Buka terminal pada folder `kode-project`.
2. Jalankan perintah berikut untuk mengunduh dependency:

   ```bash
   flutter pub get
   ```

3. Jalankan aplikasi menggunakan Chrome:

   ```bash
   flutter run -d chrome
   ```

4. Buka halaman formulir laporan.
5. Masukkan nama pelapor, alamat, dan keterangan laporan.
6. Coba validasi dengan mengosongkan input atau memasukkan teks yang tidak sesuai aturan.
7. Coba fitur pemilihan foto dari galeri.

## 5. Implementasi Validasi Input

Validasi input dibuat pada file:

`lib/services/validasi_input.dart`

Terdapat tiga fungsi validasi yang diterapkan pada formulir laporan, yaitu:

- **Nama pelapor:** wajib diisi dengan panjang 3–50 karakter.
- **Alamat:** wajib diisi dengan panjang 5–120 karakter.
- **Keterangan laporan:** wajib diisi dengan panjang 10–500 karakter.

Setiap input menampilkan pesan kesalahan apabila tidak memenuhi aturan validasi.

## 6. Target Pengujian

Pengujian dilakukan untuk memastikan:

1. Nama pelapor tidak boleh kosong.
2. Nama pelapor harus memiliki panjang 3–50 karakter.
3. Alamat tidak boleh kosong dan harus memiliki panjang 5–120 karakter.
4. Keterangan laporan tidak boleh kosong dan harus memiliki panjang 10–500 karakter.
5. Fitur pemilihan foto dapat dijalankan.
6. Pembatalan pemilihan foto dan kesalahan saat memilih foto ditangani oleh aplikasi.

Pemeriksaan kode dilakukan menggunakan perintah:

```bash
flutter analyze
```

Hasil pemeriksaan: **No issues found!**

## 7. Keterbatasan Keamanan

Aplikasi SIAngkut pada tugas ini masih berupa aplikasi demonstrasi dan belum terhubung dengan backend atau server.

Beberapa aspek keamanan yang belum diterapkan antara lain:

- Validasi server belum tersedia karena belum terdapat backend.
- HTTPS untuk komunikasi data dengan server belum diterapkan.
- Autentikasi dan pengelolaan token belum tersedia.
- Penyimpanan token secara aman dan penghapusan token saat logout belum diterapkan.
- Pengiriman laporan masih berupa simulasi pada sisi aplikasi.

Validasi yang diterapkan saat ini merupakan validasi client-side sehingga belum dapat menggantikan pemeriksaan keamanan pada sisi server.

## 8. Deklarasi Penggunaan AI

Dalam pengerjaan tugas ini, saya menggunakan bantuan ChatGPT dari OpenAI sebagai alat bantu untuk memahami materi validasi input, pemeriksaan keamanan aplikasi, penyusunan dokumentasi, dan pemeriksaan kode. Implementasi serta pemeriksaan hasil akhir dilakukan kembali oleh saya sebagai mahasiswa.