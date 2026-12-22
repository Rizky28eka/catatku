<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Catatku: aplikasi catatan dengan penyimpanan SQLite

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](#tech-stack)

Catatku menyimpan catatan di ponsel dengan SQLite. Catatan tampil dalam kisi bertingkat, dibuka di halaman detail, dan bisa ditambah, diubah, serta dihapus.

**Bentuk produk:** aplikasi seluler Android dan iOS yang berjalan offline. Ini proyek belajar.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |   |
|---|---|
| <img src="https://i.postimg.cc/KcTcjhqy/Jepretan-Layar-2023-06-16-pukul-21-38-06.png" alt="Catatku 1" width="200" /> | <img src="https://i.postimg.cc/kgTqzJ4W/Jepretan-Layar-2023-06-16-pukul-21-38-15.png" alt="Catatku 2" width="200" /> |

Video demo: [Instagram](https://www.instagram.com/p/CtjhIVQhPDl/)

## Latar belakang

Aplikasi catatan adalah proyek CRUD pertama yang klasik dengan database sungguhan. Proyek ini memakai sqflite langsung, sehingga tabel, query, dan migrasi ditulis manual.

## Fitur

**Catatan**
- Kisi bertingkat berisi catatan.
- Halaman tambah dan ubah dengan judul dan isi.
- Halaman detail dengan hapus.
- Tersimpan offline di SQLite.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Halaman Flutter"]
    S --> D["Helper NotesDatabase"]
    D --> Q[("SQLite di ponsel")]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=2.17.6 <3.0.0`) |
| Penyimpanan di perangkat | sqflite (SQLite) |
| Antarmuka | flutter_staggered_grid_view, intl |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek belajar yang berjalan offline. Belum ada sinkronisasi atau cadangan.

## Memulai

### Prasyarat

- Flutter 3.0 (Dart SDK `>=2.17.6 <3.0.0`). Flutter 3.10 ke atas memakai Dart 3, jadi naikkan batas SDK di `pubspec.yaml` dulu bila memakai Flutter terbaru.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/catatku.git
cd catatku
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
