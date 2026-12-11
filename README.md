# AZALEA & INSYIRAH — Puzzle Play

Game puzzle browser sederhana bertema pastel, bunga, dan karakter Azalea & Insyirah. **Ini bukan RPG**: tidak ada role-playing, eksplorasi quest, atau sistem karakter. Fokusnya adalah aktivitas puzzle singkat dan menyenangkan yang sesuai untuk anak sekitar usia 8 tahun.

## Tujuan pembelajaran

Aktivitas dirancang untuk memberi kesempatan berlatih:
- **Koordinasi mata–tangan dan motorik halus:** memilih serta menggeser ubin/kartu melalui klik atau sentuhan.
- **Memori visual:** mengingat letak dan pasangan kartu.
- **Fokus dan perhatian:** mengikuti aturan serta mengamati perubahan.
- **Penalaran dan pemecahan masalah:** merencanakan urutan ubin dan memakai umpan balik saat menebak kode.
- **Perencanaan dan fleksibilitas:** mencoba strategi lain ketika langkah sebelumnya belum berhasil.

> Catatan: permainan ini dapat menjadi stimulasi dan latihan, tetapi tidak menjamin peningkatan IQ, tidak mengukur kecerdasan, dan bukan pengganti terapi atau penilaian profesional.

## Permainan

### 1. Puzzle Geser
- Ukuran 3×3 (mudah), 4×4 (sedang), dan 5×5 (tantangan).
- Susun angka berurutan dengan memindahkan ubin yang bersebelahan dengan ruang kosong.
- Pengacakan dibuat solvable; tersedia hint, restart, timer, langkah, dan kontrol keyboard.
- Untuk anak yang baru mulai, pilih **3×3** dan abaikan timer bila terasa menekan.

### 2. Memori Pasangan
- 8 pasang kartu bergambar emoji.
- Buka dua kartu tiap giliran, ingat posisi, lalu temukan pasangan.
- Mengasah latihan memori visual dan perhatian melalui pengulangan yang santai.

### 3. Tebak Kode
- Tebak kode tiga digit yang tidak berulang.
- Feedback memberi tahu digit yang tepat posisi dan digit benar tetapi posisinya berbeda.
- Sampai 8 tebakan per ronde.
- Mendukung strategi, eliminasi kemungkinan, dan penalaran deduktif.

## Penguatan positif

Poin, bintang, dan lencana merupakan reward ringan untuk merayakan usaha. Jangan gunakan skor sebagai perbandingan kemampuan anak. Beri pujian pada strategi, ketekunan, dan keberanian mencoba ulang.

## Cara menjalankan

1. Download `index.html`.
2. Buka dengan Chrome, Edge, Firefox, atau Safari versi modern.
3. Tidak perlu instalasi, server, atau build tool.

Game berjalan secara lokal di browser. Progres tersimpan pada `localStorage` perangkat/browser tersebut dan tidak tersinkron ke perangkat lain. Menghapus data browser dapat menghapus progres.

## Kontrol

- **Puzzle Geser:** klik/tap ubin yang bersebelahan dengan ruang kosong; tombol panah juga tersedia.
- **Memori Pasangan:** klik/tap kartu untuk membukanya.
- **Tebak Kode:** pilih digit pada keypad, kemudian tekan `CEK KODE`.
- **Hint:** gunakan bantuan bila buntu; hint dapat mengurangi bonus reward.
- **Pengaturan:** pilih ukuran puzzle dan efek suara.

## Rekomendasi penggunaan untuk anak

- Sesi singkat sekitar 10–15 menit, diselingi istirahat dan aktivitas fisik.
- Mulai dari puzzle 3×3, lalu naikkan tantangan hanya jika anak nyaman.
- Dampingi anak, khususnya saat pertama bermain; bantu dengan pertanyaan (“ubin mana yang bisa masuk ruang kosong?”), bukan langsung memberi jawaban.
- Tidak perlu mengejar kecepatan. Fokus pada proses, kesenangan, dan strategi.
- Game tidak meminta nama, lokasi, atau data pribadi anak; jangan menambahkan analytics/iklan yang mengumpulkan data tanpa pertimbangan privasi orang tua.

## Catatan teknis

- Satu file HTML berisi CSS dan JavaScript vanilla.
- Tidak menggunakan framework atau asset eksternal.
- Efek suara dibuat secara sintetis melalui Web Audio API.
- Save key lokal: `azaleaInsyirahPuzzleMansion_v1` (dipertahankan agar save lama kompatibel).

## Struktur

```text
Puzzle-Play/
├── index.html   # Game lengkap
└── README.md   # Dokumentasi
```

## Lisensi

Tidak ada asset pihak ketiga yang disertakan. Kode dapat dimodifikasi sesuai kebutuhan. Tentukan dan cantumkan atribusi author/proyek bila mendistribusikannya.
