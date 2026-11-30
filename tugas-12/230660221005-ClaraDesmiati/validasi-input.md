# Validasi Input — Tugas 12

**Nama:** Clara Desmiati  
**NIM:** 230660221005  
**Kelas:** SI-VIIA  
**Aplikasi:** SIAngkut

## 1. Aturan Validasi Input

| Input | Aturan Validasi Client | Pemeriksaan Server | Pesan Error |
|---|---|---|---|
| Nama pelapor | Wajib diisi, minimal 3 karakter, maksimal 50 karakter | Belum diterapkan karena belum ada backend | Nama harus diisi dan terdiri dari 3–50 karakter |
| Alamat | Wajib diisi, minimal 5 karakter, maksimal 120 karakter | Belum diterapkan karena belum ada backend | Alamat harus diisi dan terdiri dari 5–120 karakter |
| Keterangan laporan | Wajib diisi, minimal 10 karakter, maksimal 500 karakter | Belum diterapkan karena belum ada backend | Keterangan harus diisi dan terdiri dari 10–500 karakter |
| Foto bukti | Foto dipilih melalui galeri. Pembatasan ukuran dan format belum diterapkan | Belum diterapkan karena belum ada backend | Foto belum dipilih atau gagal dibaca |
| Data laporan | Formulir harus lolos validasi sebelum laporan diproses | Belum diterapkan karena belum ada backend | Periksa kembali data laporan yang dimasukkan |

**Catatan:** Baris foto bukti dan data laporan merupakan pemeriksaan fitur aplikasi, bukan fungsi validator tambahan. Aplikasi belum memiliki input tanggal laporan.

## 2. Implementasi Validator

Validator dibuat dalam file:

`kode-project/lib/services/validasi_input.dart`

Terdapat tiga fungsi validator yang diterapkan pada formulir laporan:

1. `ValidasiInput.nama()` untuk memeriksa nama pelapor.
2. `ValidasiInput.alamat()` untuk memeriksa alamat pelapor.
3. `ValidasiInput.keterangan()` untuk memeriksa keterangan laporan.

Ketiga fungsi memeriksa input kosong dan batas panjang karakter sesuai aturan yang ditentukan.

## 3. Cara Pengujian

Pengujian dilakukan dengan mencoba beberapa kondisi input pada formulir laporan.

| Validator | Input Pengujian | Hasil yang Diharapkan |
|---|---|---|
| Nama | Kosong | Menampilkan pesan nama harus diisi |
| Nama | `Clara` | Lolos validasi |
| Nama | `Al` | Menampilkan pesan minimal 3 karakter |
| Alamat | `Jl.` | Menampilkan pesan alamat minimal 5 karakter |
| Alamat | `Desa Cimalaka` | Lolos validasi |
| Keterangan | `Sampah` | Menampilkan pesan minimal 10 karakter |
| Keterangan | `Sampah belum diangkut sejak jadwal terakhir` | Lolos validasi |

## 4. Lokasi dan Pengujian Kode

File yang digunakan dalam implementasi:

- `kode-project/lib/services/validasi_input.dart` — berisi tiga fungsi validasi input.
- `kode-project/lib/main.dart` — menggunakan validator pada formulir laporan.
- `kode-project/lib/services/foto_service.dart` — menangani proses pemilihan foto bukti laporan.

Pemeriksaan kode dilakukan menggunakan perintah:

```bash
flutter analyze
```

Hasil pemeriksaan terakhir: **No issues found!**

Pengujian validator juga telah dilakukan terhadap 9 kasus dan seluruh pengujian berhasil.

## 5. Kesimpulan

Validasi input pada aplikasi SIAngkut diterapkan untuk memastikan nama pelapor, alamat, dan keterangan laporan diisi sesuai aturan. Pengujian dilakukan menggunakan beberapa kondisi input, termasuk input kosong, input terlalu pendek, dan input yang sesuai. Validasi client-side ini membantu mengurangi kesalahan pengisian, tetapi pemeriksaan server tetap diperlukan apabila aplikasi nantinya dikembangkan dengan backend.