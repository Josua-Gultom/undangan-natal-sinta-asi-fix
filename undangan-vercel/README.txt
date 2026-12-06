# The Christmas Film — Undangan Natal 2026

## Deploy ke Vercel
1. Ekstrak ZIP ini.
2. Pastikan `index.html` berada di folder utama dan folder `audio/` berada di sampingnya.
3. Buka https://vercel.com/new lalu login.
4. Pilih **Deploy** / **Import** jika menggunakan Git, atau gunakan **Vercel CLI** dari folder ini.
5. Untuk cara paling sederhana tanpa Git, install Vercel CLI lalu jalankan `vercel` di folder ini dan ikuti instruksi.

## Musik
Audio dipanggil dari `./audio/chrismas%20is%20jesus.mp3` dan mulai diputar ketika pengunjung menekan **BUKA UNDANGAN**. Tombol musik mengontrol play/pause.

## Catatan RSVP
Form RSVP tetap tampil dan melakukan validasi di browser, tetapi belum menyimpan/mengirim data karena integrasi Canva Data SDK sudah dilepas. Hubungkan ke layanan/form backend sebelum mengandalkan data konfirmasi kehadiran.

## Catatan konten
Tanggal, waktu, lokasi, dan tema acara masih berupa placeholder di bagian detail. Ganti teks `[ISI ...]` di `index.html` sebelum undangan dipublikasikan.
