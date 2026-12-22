<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Catatku: notes app with SQLite storage

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](#tech-stack)

Catatku saves notes on the phone in SQLite. Notes appear in a staggered grid, open in a detail page, and can be added, edited and deleted.

**Product form:** a mobile app for Android and iOS that works offline. It is a learning project.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |   |
|---|---|
| <img src="https://i.postimg.cc/KcTcjhqy/Jepretan-Layar-2023-06-16-pukul-21-38-06.png" alt="Catatku 1" width="200" /> | <img src="https://i.postimg.cc/kgTqzJ4W/Jepretan-Layar-2023-06-16-pukul-21-38-15.png" alt="Catatku 2" width="200" /> |

Demo video: [Instagram](https://www.instagram.com/p/CtjhIVQhPDl/)

## Background

A notes app is the classic first CRUD project with a real database. This one uses sqflite directly, so the table, queries and migrations are written by hand.

## Features

**Notes**
- Staggered grid of notes.
- Add and edit page with title and body.
- Detail page with delete.
- Stored offline in SQLite.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter pages"]
    S --> D["NotesDatabase helper"]
    D --> Q[("SQLite on the phone")]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=2.17.6 <3.0.0`) |
| On-device storage | sqflite (SQLite) |
| Interface | flutter_staggered_grid_view, intl |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A learning project that works offline. There is no sync or backup.

## Getting started

### Requirements

- Flutter 3.0 (Dart SDK `>=2.17.6 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/catatku.git
cd catatku
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
