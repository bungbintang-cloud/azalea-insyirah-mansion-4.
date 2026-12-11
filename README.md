# AZALEA & INSYIRAH — Puzzle Play v2

Game puzzle edukatif berbasis HTML/CSS/JavaScript untuk anak sekitar usia 8 tahun. **Bukan RPG**: tidak ada level karakter, pertarungan, atau eksplorasi cerita. Fokusnya adalah permainan singkat untuk latihan koordinasi mata-tangan, perhatian, memori, logika, bahasa, numerasi, dan perencanaan.

## Menjalankan
1. Unduh `index.html`.
2. Buka di Chrome, Edge, Firefox, atau browser modern.
3. Tidak memerlukan instalasi, server, akun, maupun koneksi internet.
4. Skor dan progres tersimpan di localStorage browser/perangkat. File ini dapat dibuka secara lokal.

## 12 mini-game

1. **Puzzle Geser** — geser ubin angka ke susunan akhir; ukuran 3×3, 4×4, 5×5.
2. **Memori Pasangan** — buka kartu dan temukan pasangan.
3. **Tebak Kode** — deduksi kode tiga digit berbeda berdasarkan petunjuk posisi.
4. **Ikuti Urutan** — amati lalu tirukan urutan simbol yang makin panjang.
5. **Lanjutkan Pola** — tentukan bentuk/angka yang melengkapi pola.
6. **Hitung Ceria** — latihan tambah dan kurang sederhana.
7. **Sentuh Berurutan** — temukan angka 1–9 pada posisi acak.
8. **Mana yang Berbeda?** — pilih objek yang tidak termasuk kategori.
9. **Ingat Kotaknya** — memori spasial: ingat kotak bercahaya dan pilih kembali, tiga ronde.
10. **Kata Berantakan** — kenali kata dari susunan huruf acak.
11. **Labirin Mini** — navigasi kotak demi kotak melalui jalur tanpa menembus dinding.
12. **Hitung Benda** — hitung objek target di antara kumpulan gambar.

## Main bergantian Aza & Insyi
- Azalea (Aza) memulai; setelah satu tantangan berhasil, giliran berpindah ke Insyirah (Insyi).
- Skor bintang individual ditampilkan di banner dan game header.
- Poin, bintang, jumlah kemenangan, rekor mode, dan giliran disimpan lokal.
- Lencana “Pemain Serba Bisa” akan terbuka setelah setiap mode berhasil dimenangkan setidaknya sekali.

## Fitur
- Dua belas mode permainan yang dapat dipilih langsung dari kartu menu.
- Bantuan/hint di mode yang mendukung, restart, pengaturan ukuran sliding, efek bunyi sintetis, pencapaian dan reset progres.
- Layout responsif untuk desktop, tablet, dan ponsel.
- Tidak memakai framework, font, gambar, atau aset eksternal.
- Migrasi pembacaan progres lama dari key localStorage versi sebelumnya; penyimpanan selanjutnya menggunakan key Puzzle Play v2.

## Catatan pendamping
Gunakan sebagai aktivitas bermain santai (misalnya 10–15 menit), beri jeda dan dampingi bila perlu. Utamakan proses mencoba dan strategi daripada kecepatan. Ini merupakan latihan/stimulasi sederhana, bukan tes IQ, diagnosis, terapi, atau jaminan peningkatan kecerdasan maupun kemampuan motorik.

## Validasi
JavaScript inline diperiksa dengan `node --check`. Pengujian visual penuh di browser belum dilakukan pada sesi ini.
