# AZALEA & INSYIRAH — Puzzle Mansion

Game puzzle browser bertema pastel, dreamy mansion, taman bunga, dan koleksi kenangan Azalea & Insyirah. Dibuat sebagai satu halaman HTML dengan CSS dan JavaScript vanilla.

## Fitur

- **Sliding Mansion**: puzzle geser 3×3, 4×4, dan 5×5; pengacakan tetap solvable; penghitung langkah dan waktu; hint; restart; input klik dan keyboard panah.
- **Memory Garden**: 8 pasang kartu emoji, pencocokan pasangan, langkah dan progress tracker.
- **Secret Room**: tebak kode 3 digit unik, maksimal 6 percobaan, feedback digit tepat posisi dan digit benar posisi salah.
- Sistem reward koin dan bintang, statistik kemenangan, badge pencapaian, dan rekor mode.
- Autosave menggunakan `localStorage` (progres tersimpan di browser/perangkat yang sama).
- Efek suara sintetis Web Audio dengan toggle, tanpa file audio eksternal.
- Hint, timer, progress bar, modal konfirmasi, pengaturan level/audio, reset progres.
- Responsive untuk desktop, tablet, dan layar ponsel.

## Cara menjalankan

1. Download `index.html`.
2. Buka file tersebut di browser modern (Chrome, Edge, Firefox, Safari).
3. Tidak perlu instalasi, server, atau build tool.

> Game ini berjalan secara lokal. Progres tidak otomatis tersinkron antar-browser/perangkat. Menghapus data situs/browser dapat menghapus save.

## Kontrol

- **Sliding puzzle**: klik ubin yang bersebelahan dengan kotak kosong. Tombol panah keyboard juga tersedia.
- **Memory Garden**: klik kartu untuk membuka; cari dua emoji yang sama.
- **Secret Room**: klik keypad angka, lalu `CEK KODE`; angka tidak boleh berulang.
- **Hint**: tersedia di panel bantuan setiap mini-game. Penggunaan hint menurunkan bonus bintang pada sliding dan Secret Room.

## Catatan teknis

- Tidak menggunakan framework atau asset eksternal.
- HTML, CSS, dan JavaScript dibundel dalam `index.html`.
- Save key: `azaleaInsyirahPuzzleMansion_v1`.
- Nama/tema **Azalea & Insyirah** merupakan branding proyek ini; silakan ubah teks dan warna pada file jika ingin melakukan modifikasi.

## Struktur

```text
Puzzle-Mansion/
├── index.html   # Game lengkap
└── README.md   # Dokumentasi
```

## Lisensi

Tidak ada asset pihak ketiga yang disertakan. Anda dapat menggunakan dan memodifikasi kode proyek ini sesuai kebutuhan; bila mendistribusikannya, cantumkan atribusi proyek/original author yang Anda tentukan.
