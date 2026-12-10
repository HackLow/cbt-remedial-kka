# Sistem CBT Evaluasi Remedial — Koding dan Kecerdasan Artifisial (KKA) Kelas X

Aplikasi web *Computer-Based Test* (CBT) mandiri satu file (`index.html`) untuk pelaksanaan evaluasi remedial mata pelajaran **Koding dan Kecerdasan Artifisial (KKA) Kelas X**. Dirancang ringan untuk di-*hosting* secara gratis melalui **GitHub Pages** serta dilengkapi sistem keamanan berlapis untuk perangkat seluler (Android/iOS) maupun komputer/laptop.

🌐 **Tautan Ujian:** [https://hacklow.github.io/cbt-remedial-kka/](https://hacklow.github.io/cbt-remedial-kka/)

---

## Fitur Utama

### 1. Proteksi Keamanan Ujian (*Anti-Cheat*)
* **Fullscreen Lock & Deteksi Minimize:** Memaksa mode layar penuh saat ujian dimulai dan mendeteksi upaya keluar layar penuh, berpindah tab, atau *minimize* aplikasi (maksimal 3 kali pelanggaran sebelum ujian otomatis dikunci dan dikirim).
* **Mobile Blackout Privacy Shield:** Layar otomatis tertutup hitam pekat ketika terdeteksi sentuhan 3 jari atau lebih (gestur *screenshot* HP), usapan tepi layar (*notification/control center*), penekanan tombol *hardware* (`Volume`/`Power`), atau mode *split-screen*/*floating window*.
* **Anti-Copy & Anti-Paste:** Teks soal tidak dapat diseleksi/disalin, dan kolom jawaban memblokir perintah *paste* dari *clipboard* maupun *clipboard bar* pada *keyboard* virtual HP.
* **Forensic Watermark Dinamis:** Menampilkan *watermark* identitas siswa (Nama, Kelas, dan Waktu) yang bergerak di seluruh layar sebagai penanda visual apabila layar difoto menggunakan perangkat lain.

### 2. Alur Pengerjaan Siswa
* Validasi identitas siswa dengan format kelas standar (`X-TJKT ...`).
* Penghitung waktu mundur (*timer*) pengerjaan otomatis (30 menit).
* Soal uraian studi kasus penerapan berpikir komputasional pada dasar HTML, CSS, dan JavaScript yang dijawab dalam bentuk **Pseudocode**.

### 3. Dashboard Guru & Pengawasan
* **Autentikasi Terproteksi:** Dilengkapi verifikasi *hash* SHA-256 dan penguncian otomatis sementara (*anti-brute force*) setelah 3 kali kesalahan input PIN.
* **Pemantauan Langsung (*Live Monitoring*):** Menampilkan daftar siswa yang sedang mengerjakan beserta status pelanggaran, dan daftar siswa yang telah menyelesaikan ujian.
* **Penilaian Otomatis & Koreksi Manual:** Skor awal dihitung otomatis berdasarkan struktur logika *pseudocode*, dilengkapi fitur **Cek Jawaban** untuk meninjau teks asli siswa dan menyesuaikan nilai secara manual.
* **Deduplikasi Otomatis & Hapus Data:** Otomatis menghapus hasil pengerjaan pertama apabila siswa yang sama mengirimkan jawaban lebih dari satu kali, serta menyediakan fitur hapus satuan maupun massal untuk keperluan uji coba (*testing*).
* **Ekspor & Integrasi Spreadsheet:** Mendukung unduh rekap nilai ke format `.csv` (Excel) dan integrasi langsung ke **Google Sheets** melalui Google Apps Script.

---

## Struktur Repositori

```text
cbt-remedial-kka/
├── index.html          # Aplikasi utama CBT (Frontend + Security Engine + Dashboard Guru)
└── README.md           # Dokumentasi proyek
