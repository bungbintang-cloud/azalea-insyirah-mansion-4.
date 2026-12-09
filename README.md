# AZALEA & INSYIRAH: MY DREAM MANSION
## Complete Playable Edition — GitHub Pages

Game HTML5 3D untuk browser desktop dan Android landscape. Tidak membutuhkan backend, akun, atau API berbayar. Three.js dimuat melalui CDN.

### Deploy ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `azalea-insyirah-mansion`.
2. Upload `index.html` ke root repository.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch** → branch `main` → folder `/(root)` → **Save**.
5. Tunggu deployment selesai, lalu buka `https://USERNAME.github.io/azalea-insyirah-mansion/`.

### Kontrol
- Joystick kiri: gerakkan AZALEA.
- Geser area dunia: putar kamera.
- LARI / LOMPAT: gerakan karakter; gunakan tangga di sisi kanan mansion untuk naik/turun lantai.
- AKSI: lakukan aktivitas saat dekat tanda bercahaya.
- PANGGIL: panggil INSYIRAH.
- PETA: teleportasi antar lokasi/lantai.
- OUTFIT: ganti outfit.
- TAS: lihat koleksi dan beli dekorasi.
- MISI: lihat progres dan album kenangan.

### Sistem yang tersedia
- Mansion 3 lantai dengan ruang bertema berbeda dan area outdoor/kolam.
- AZALEA playable dan INSYIRAH companion otomatis.
- 18 titik aktivitas: friendship, cooking, dining, library, karaoke, bedrooms, fashion, makeup, playroom, cinema, gaming, music, art, rooftop, swimming, garden, gazebo/photo.
- Misi utama, koin, bintang, koleksi kenangan, outfit, dekorasi, jam permainan, pergantian hari.
- Simpan progres di localStorage.

### Pembaruan perbaikan
- Karakter diperhalus dengan siluet stylized, rambut panjang, wajah, mata, aksesori, dan detail pakaian berbasis mesh prosedural.
- Tombol AKSI memberi respons aktivitas berdasarkan kategori, reward koin, progres misi, dan catatan kenangan.
- Furnitur memiliki area collision sederhana agar karakter tidak berjalan menembusnya.
- Tangga dibuat sebagai pijakan bertingkat dan memiliki transisi elevasi untuk naik/turun lantai.
- Marker aktivitas diposisikan berdasarkan koordinat lokasi dan lantai yang benar.

### Catatan jujur tentang cakupan
Game ini masih memakai karakter dan properti 3D prosedural, bukan model manusia GLB realistis atau animasi motion-capture. Aktivitas menghasilkan respons dan reward, tetapi belum memiliki animasi sinematik unik untuk setiap kegiatan. Collision furnitur menggunakan kotak pembatas sederhana, bukan collision mesh presisi. Belum ada pathfinding kompleks atau multiplayer. Game memerlukan browser yang mendukung WebGL dan koneksi internet untuk mengambil Three.js dari CDN. Progres tersimpan lokal pada browser/perangkat yang digunakan.
