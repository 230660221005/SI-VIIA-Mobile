# Integrasi Pemindai Barcode ke Katalog SI RAKUS

Pemindai mengembalikan nilai barcode sebagai teks. Agar kode tersebut digunakan oleh fitur pencarian buku, pastikan model `DataBuku` mempunyai field `kodeBarcode` dan logika pencarian membandingkan field tersebut.

Contoh penambahan field pada model:

```dart
final String kodeBarcode;
```

Pada pembacaan JSON, gunakan nilai kosong sebagai nilai bawaan jika field belum tersedia:

```dart
kodeBarcode: data['kodeBarcode'] as String? ?? '',
```

Pastikan payload data buku juga membawa `kodeBarcode`:

```dart
'kodeBarcode': kodeBarcode,
```

Pada logika pencarian, sertakan pencocokan kode barcode bersama judul dan penulis:

```dart
final kataKunci = _kataKunci.toLowerCase();
final cocokKataKunci =
    buku.judul.toLowerCase().contains(kataKunci) ||
    buku.penulis.toLowerCase().contains(kataKunci) ||
    buku.kodeBarcode.toLowerCase().contains(kataKunci);
```

Setelah halaman pemindai mengembalikan kode, isi kolom pencarian yang sudah ada:

```dart
final kode = await Navigator.push<String>(
  context,
  MaterialPageRoute(builder: (_) => const HalamanPindaiBuku()),
);

if (!mounted || kode == null || kode.trim().isEmpty) return;

_pencarianController.text = kode.trim();
setState(() => _kataKunci = kode.trim());
```

Sesuaikan nama controller, state, konstruktor, dan lokasi import dengan struktur project SI RAKUS yang digunakan. Jangan membuat kolom pencarian kedua bila kolom pencarian katalog yang lama dapat dipakai.

## Hasil uji

QR contoh `assets/qr-uji-demo.png` berisi `DEMO-RAKUS-BOOK-001`. Saat belum ada data dengan kode tersebut, katalog menampilkan kondisi data tidak ditemukan. Setelah data buku contoh ditambahkan dengan kode yang sama, pencarian menampilkan data buku yang cocok.

QR tersebut adalah kode demo, bukan ISBN resmi. Backend yang dipakai dalam latihan merupakan API simulasi, bukan Libsys.
