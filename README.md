# Wisata Bandung – Farm House Lembang

Aplikasi mobile sederhana berbasis Flutter yang menampilkan informasi mengenai salah satu tempat wisata di Bandung, yaitu **Farm House Lembang**. Aplikasi ini dibuat sebagai bagian dari praktikum materi Flutter Layout dan Widget.

## 📌 Deskripsi Proyek

Wisata Bandung merupakan aplikasi yang dirancang untuk memberikan informasi singkat mengenai tempat wisata Farm House Lembang. Pengguna dapat melihat foto tempat wisata, informasi jam operasional, harga tiket, serta deskripsi mengenai lokasi wisata tersebut.

Aplikasi ini menerapkan beberapa widget Flutter untuk menyusun tampilan agar lebih menarik, terstruktur, dan mudah digunakan.

## 🎯 Tujuan

Tujuan pembuatan aplikasi ini adalah:
- Memahami penggunaan widget dalam Flutter.
- Mempelajari penyusunan layout menggunakan widget `Column` dan `Row`.
- Memahami penggunaan `Image.asset()` untuk menampilkan gambar lokal.
- Menerapkan scrolling menggunakan `SingleChildScrollView` dan `ListView`.
- Menggunakan `ClipRRect` untuk membuat sudut gambar menjadi melengkung.
- Membuat tampilan halaman detail tempat wisata menggunakan Flutter.

## ✨ Fitur Aplikasi

1. **Informasi Tempat Wisata**  
   Menampilkan nama dan deskripsi Farm House Lembang.

2. **Foto Utama**  
   Menampilkan gambar utama tempat wisata di bagian atas halaman.

3. **Informasi Wisata**  
   Menampilkan informasi hari operasional, jam buka, dan harga tiket.

4. **Galeri Foto**  
   Menampilkan beberapa foto tempat wisata dalam bentuk daftar horizontal yang dapat digeser.

5. **Tampilan Scrollable**  
   Menggunakan `SingleChildScrollView` agar halaman dapat digulir secara vertikal.

## 🛠️ Teknologi yang Digunakan

- **Flutter** – Framework untuk pengembangan aplikasi.
- **Dart** – Bahasa pemrograman.
- **Material UI** – Package yang digunakan dalam proyek.
- **Visual Studio Code** – Code editor.
- **Android Studio** – Android SDK dan perangkat pendukung pengembangan.

## 📂 Struktur Folder

```text
wisatabandung/
│
├── images/
│   ├── farm-house.jpg
│   ├── liburan-di-farmhouse.jpg
│   ├── photo3jpg.jpg
│   └── farmhouse-lembang.jpg
│
├── lib/
│   ├── main.dart
│   └── detail_screen.dart
│
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

## 📱 Dokumentasi

| Gambar utama, judul, info, dan deskripsi | Daftar gambar yang dapat digeser ke samping |
|:---:|:---:|
| ![Detail Wisata](screenshots/detail-wisata.png) | ![Galeri Foto](screenshots/galeri-foto.png) |

## ⚙️ Cara Menjalankan Aplikasi

Pastikan Flutter dan Dart sudah terpasang pada perangkat.

1. Clone repository:

```bash
git clone https://github.com/auliasdr24/wisatabandung.git
```

2. Masuk ke direktori proyek:

```bash
cd wisatabandung
```

3. Install dependencies:

```bash
flutter pub get
```

4. Jalankan aplikasi:

```bash
flutter run
```

## 📚 Materi yang Diterapkan

Proyek ini menerapkan beberapa materi Flutter Layout dan Widget, yaitu:

- `MaterialApp`
- `Scaffold`
- `SafeArea`
- `SingleChildScrollView`
- `Column`
- `Row`
- `Container`
- `Text`
- `Icon`
- `Image.asset`
- `ListView`
- `Padding`
- `SizedBox`
- `ClipRRect`

## 👩‍💻 Pengembang

**Aulia Safarina Dwi Rahayu**

Program Studi Teknik Informatika

Proyek Praktikum Flutter – Materi 14: Layout dan Widget

---

Dibuat untuk memenuhi tugas praktikum pengembangan aplikasi menggunakan Flutter.
