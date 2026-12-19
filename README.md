# 📊 BenchMarkDB (BMDB-V1.0)

> **Aplikasi Monitoring Telemetri & Database Komparasi Performa PC Berbasis Real-World Condition**

Repositori dokumentasi dan desain untuk **Tugas Kelompok – Capstone Project** mata kuliah **Analisis dan Desain Perangkat Lunak (INF.62.0025)**.

---

## 👥 Identitas Kelompok (Kelompok 3)

| Nama | NIM |
|---|---|
| Bakthi Ananda Harisona | 24343085 |
| Ganeza Pratama | 24343116 |
| Muhammad Lintang Azhuri | 24343062 |

- **Dosen Pengampu:** Randi Proska Sandra, S.Pd, M.Sc
- **Program Studi / Departemen:** Informatika, Departemen Teknik Elektronika
- **Institusi:** Fakultas Teknik, Universitas Negeri Padang (2026)

---

## 📝 Ringkasan Latar Belakang

Hasil benchmark game di YouTube atau Reddit umumnya diuji pada kondisi yang terlalu ideal: ruangan ber-AC, komponen kelas atas, dan *cooler* mahal. CPU yang dipakai pun sering *top-of-the-line*, padahal gamer sehari-hari jarang memasangkannya dengan GPU yang sedang diuji. Akibatnya, gamer sulit menilai apakah FPS dan suhu PC-nya sudah wajar. Aplikasi pemantau yang ada, seperti MSI Afterburner dan AMD Adrenaline, hanya menyimpan log secara lokal tanpa pembanding otomatis dari pengguna lain.

**BenchMarkDB** menjawab masalah tersebut dengan merekam FPS dan suhu per judul game, menyimpannya ke database bersama (atas persetujuan pengguna), lalu membandingkan sesi pengguna dengan sesi pengguna lain yang memakai **game, kombinasi CPU/GPU, dan preset grafis yang sama**.

**Pengguna sasaran:**
- **Pengguna biasa**, yaitu gamer yang membandingkan hasil sesinya dengan data pengguna lain.
- **Partisipan/kontributor**, yaitu pengguna yang menyetujui datanya dimasukkan ke database sebagai data pembanding.

## ⚙️ Fungsi Sistem

| Fungsi | Deskripsi |
|---|---|
| Deteksi hardware otomatis | Membaca CPU, GPU, RAM, dan sistem operasi |
| Overlay in-game real-time | Menampilkan FPS saat ini, Average FPS, 1% Low, serta suhu CPU/GPU beserta hotspot; dapat ditampilkan atau disembunyikan dengan hotkey |
| Perekaman telemetri | Merekam metrik performa dan preset grafis per sesi game |
| Penyimpanan hasil | Pengguna memutuskan apakah hasil disimpan ke database publik; data divalidasi sebelum dikirim |
| Komparasi performa | Mencari data pembanding berdasarkan CPU, GPU, game, dan preset yang sama, lalu menampilkan selisih serta indikator *Normal* atau *Thermal Throttling* |
| Riwayat lokal & sinkronisasi | Menyimpan riwayat di perangkat dan mengirim ulang otomatis saat koneksi pulih |

**Batasan v1.0:** hanya untuk Windows 10/11 64-bit, tanpa fitur overclock, dan data dikumpulkan secara anonim tanpa akun pada sisi database.

## 🏗️ Arsitektur Singkat

- **Gaya arsitektur:** Hybrid Client-Server (Local-First) dengan Layered & Modular Architecture pada sisi klien.
- **Client (Windows Desktop):** UI utama, modul overlay native C++, Session Controller, Hardware Scanner, Telemetry Processor, Local Data Manager (SQLite), dan API Communicator.
- **Server (BenchMarkDB Cloud):** Backend REST API & Comparison Engine dengan database PostgreSQL ber-*composite index*.
- **Komunikasi:** HTTPS (TLS 1.2+) dengan format JSON.

Detail keputusan arsitektur (ADR-001 sampai ADR-003) ada di laporan akhir pada folder `Dokumen/`.

---

## 🎨 Prototipe

> ℹ️ Prototipe BenchMarkDB dibuat di **Figma** dan **tidak dikembangkan dengan kode**, sehingga repositori ini tidak berisi kode sumber aplikasi. Versi yang dinilai adalah prototipe pada tautan di bawah.

### Tautan

| Jenis | Tautan |
|---|---|
| **Desain Figma** | [Buka desain](https://www.figma.com/design/jf6XMZNQXmH77sv4TJwCvx/BenchMarkDB---ADPL---Kelompok-3?node-id=0-1&t=RuPjvooIGcGesTeV-1) |
| **Prototipe interaktif (versi yang dinilai)** | [Buka prototipe](https://www.figma.com/proto/jf6XMZNQXmH77sv4TJwCvx/BenchMarkDB---ADPL---Kelompok-3?node-id=6-592&p=f&t=8upc8VFgs3NcGBgx-1&scaling=contain&content-scaling=fixed&page-id=0%3A1) |

### Langkah Membuka Versi yang Dinilai

1. Buka tautan **Prototipe interaktif** di atas melalui peramban (akun Figma tidak wajib untuk melihat prototipe).
2. Prototipe langsung terbuka pada alur utama (frame awal, `node-id=6-592`). Gunakan desktop atau layar lebar agar tampilan sesuai.
3. Klik elemen interaktif pada layar untuk berpindah halaman. Jika alur terhenti, tekan tombol **Restart** pada menu prototipe Figma.
4. Untuk melihat seluruh frame dan komponen desain, buka tautan **Desain Figma**.

### Alur yang Dapat Dicoba

1. **Halaman utama / Login:** pengguna yang ingin menjadi kontributor mengisi email. Pengguna yang tidak ingin menjadi kontributor dapat masuk tanpa login. Menekan *masuk* dengan kolom kosong akan menampilkan halaman error. Pada prototipe, mengklik kolom email atau password akan mengisinya otomatis.
2. **Beranda:** menampilkan game yang pernah dimainkan beserta data umum, dengan pilihan menu pada navbar.
3. **Options / Pengaturan:** menampilkan spesifikasi PC, toggle telemetry overlay, dan tombol *consent* untuk berbagi data ke database komunitas. Jika telemetry dimatikan, data tidak terekam dan tidak dapat dibandingkan. Jika consent ditolak, pengguna tetap dapat membandingkan datanya selama telemetry aktif.
4. **Your Library:** daftar sesi game yang direkam. Tombol **Lihat** membuka halaman rata-rata performa yang dibandingkan dengan data komunitas, disertai sinopsis game.
5. **Overlay in-game:** aplikasi berjalan di latar belakang (Windows tray). Saat game dijalankan dari menu start-up pada prototipe, overlay muncul di kanan atas layar seperti MSI Afterburner atau Adrenaline.

**Tingkat kedetailan:** prototipe berada di antara *low-fidelity* dan *high-fidelity*. Tampilan lebih detail daripada *wireframe*, tetapi belum final.

---

## 📂 Struktur Repository

```text
BenchmarkDB-Design/
├── Diagram/
│   ├── APLB - Kelompok 3 - BenchMarkDB - BPMN.png
│   ├── APLB - Kelompok 3 - BenchMarkDB - Persona.png
│   ├── APLB - Kelompok 3 - BenchMarkDB - UML.png
│   ├── Architecture Style & Pattern Diagram.svg
│   ├── Sequence Diagram.svg
│   ├── ERD Diagram.png
│   └── C4 Diagram/
│       ├── System Context Diagram.png
│       ├── Container Diagram.png
│       └── Component Diagram.svg
├── Dokumen/
│   ├── SRS_Kelompok 3_APLB.pdf
│   ├── Use Case Specification_Kelompok 3_APLB.pdf
│   ├── RTM_BenchMarkDB_Kelompok 3.pdf
│   └── Analisis dan Desain Perangkat Lunak - Capstone Project - Final Report - BenchMarkDB - Kelompok 3.pdf
└── README.md
```

## 📑 Daftar Artefak

| Artefak | Lokasi |
|---|---|
| BPMN As-Is dan To-Be | `Diagram/APLB - Kelompok 3 - BenchMarkDB - BPMN.png` |
| User Persona (Dimas Pratama & Ahmad Fauzi) | `Diagram/APLB - Kelompok 3 - BenchMarkDB - Persona.png` |
| UML (Use Case, Activity, Class) | `Diagram/APLB - Kelompok 3 - BenchMarkDB - UML.png` |
| C4 (System Context, Container, Component) | `Diagram/C4 Diagram/` |
| Architecture Style & Pattern | `Diagram/Architecture Style & Pattern Diagram.svg` |
| Sequence Diagram | `Diagram/Sequence Diagram.svg` |
| ERD (SQLite lokal & PostgreSQL server) | `Diagram/ERD Diagram.png` |
| SRS (20 kebutuhan fungsional, FR-01 s.d. FR-20) | `Dokumen/SRS_Kelompok 3_APLB.pdf` |
| Use Case Specification (UC-1 s.d. UC-5) | `Dokumen/Use Case Specification_Kelompok 3_APLB.pdf` |
| Requirements Traceability Matrix | `Dokumen/RTM_BenchMarkDB_Kelompok 3.pdf` |
| Laporan Akhir Capstone | `Dokumen/Analisis dan Desain Perangkat Lunak - Capstone Project - Final Report - BenchMarkDB - Kelompok 3.pdf` |

---

## 🔗 Repository

https://github.com/bakthiananda/BenchmarkDB-Design
