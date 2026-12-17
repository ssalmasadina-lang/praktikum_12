# Praktikum 12 - React Frontend

Aplikasi frontend React + Vite untuk mengakses REST API Laravel pada Praktikum 11.

## Persyaratan
- Node.js dan npm
- Backend Laravel Praktikum 11 aktif
- API Laravel tersedia di `http://localhost:8000/api` (sesuaikan jika berbeda)

## Menjalankan aplikasi
1. Buka folder project ini di VS Code.
2. Salin `.env.example` menjadi `.env`.
3. Pastikan `VITE_API_URL` mengarah ke alamat API Laravel.
4. Jalankan:
   ```bash
   npm install
   npm run dev
   ```
5. Buka alamat lokal yang ditampilkan Vite di terminal.

## Fitur
- Registrasi dan login.
- Penyimpanan token autentikasi di localStorage.
- Pemeriksaan sesi melalui endpoint `/auth/me`.
- Daftar artikel dan detail artikel.
- Membuat, mengedit, dan menghapus artikel.
- Upload dan unduh lampiran.
- Proteksi halaman pembuatan dan pengeditan artikel.
- Penanganan sesi kedaluwarsa dan pesan kesalahan API.

## Catatan
- Backend Laravel harus dijalankan secara terpisah.
- Jangan membagikan file `.env` atau token autentikasi.
- Folder `node_modules` dan hasil build `dist` tidak disertakan; keduanya dapat dibuat kembali.
- Build belum dapat diverifikasi pada lingkungan pemeriksaan karena paket native Vite/Rolldown yang tersedia di ZIP tidak cocok dengan sistem operasi pemeriksaan. Jalankan `npm install` pada komputer sendiri sebelum `npm run build`.
