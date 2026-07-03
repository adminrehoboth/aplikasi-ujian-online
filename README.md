# Aplikasi Ujian Online (Anti-Cheating)

Aplikasi Ujian Online berbasis **Google Apps Script** dan **Google Sheets** sebagai databasenya. Dilengkapi dengan fitur deteksi kecurangan jika siswa mencoba berpindah tab atau keluar dari layar ujian.

## Features
- **Anti-Tab Switching:** Mengunci akun siswa menjadi `Tidak Aktif` secara otomatis di database jika terdeteksi pindah tab.
- **Live Sync Database:** Mencatat waktu mulai dan status aktivitas secara langsung ke Google Sheets.
- **Responsive Design:** Tampilan antarmuka berbasis Bootstrap 5 yang ramah di perangkat *mobile* maupun laptop.

## Cara Pemasangan (Setup)
1. Buat Google Sheets baru dengan nama sheet utama `DATA`.
2. Pastikan struktur kolom pada sheet `DATA` adalah sebagai berikut:
   - Kolom B: NISN
   - Kolom F: Status Akun (`Aktif` / `Tidak Aktif`)
   - Kolom G: Status Aktivitas (`Sedang Mengerjakan` / `Curang (Keluar Tab)` / `Selesai`)
   - Kolom H: Waktu/Timestamp
3. Buka **Extensions** > **Apps Script** pada Google Sheets Anda.
4. Salin kode dari file `Kode.js` dan `index.html` di repositori ini ke dalam editor Apps Script Anda.
5. Klik **Deploy** > **New deployment** > Pilih tipe **Web app**.
6. Set pengaturannya: *Execute as:* `Me`, *Who has access:* `Anyone`.
7. Salin URL Web App yang diberikan dan bagikan ke siswa.
