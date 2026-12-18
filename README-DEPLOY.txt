DESY RIYANTI PORTFOLIO — UPDATE MANUAL

FILE:
- index.html: website publik dengan desain dark/neon yang dipertahankan dari file yang kamu kirim.
- admin.html: login Supabase + editor JSON konten + upload foto ke Storage.
- portfolio-content.json: data master berdasarkan PDF portofolio (28 pengalaman event).
- supabase-setup.sql: tabel, RLS, admin policies, dan bucket media.
- config.example.js: template konfigurasi Supabase (salin menjadi config.js).
- vercel.json: rewrite /admin ke admin.html.

LANGKAH:
1. Di Supabase SQL Editor, jalankan supabase-setup.sql. Script tidak menghapus isi data yang sudah ada.
2. Buat akun di Authentication > Users (jika belum ada), lalu masukkan UUID akun ke public.portfolio_admins:
   insert into public.portfolio_admins(user_id) values ('UUID-AKUN-ADMIN') on conflict do nothing;
3. Buat file config.js dari config.example.js. Isi Project URL dan anon/publishable key dari Supabase Settings > API. Jangan gunakan service_role.
4. Upload file berikut ke root repository GitHub dan replace file yang bersesuaian: index.html, admin.html, config.js, vercel.json, portfolio-content.json.
5. Tunggu deployment Vercel selesai.
6. Buka /admin, login dengan email/password Supabase.
7. Klik "ISI DATA MASTER PORTOFOLIO", lalu "SIMPAN KE SUPABASE".
8. Website publik membaca data pengalaman, profil, dan kontak dari portfolio_content saat halaman dibuka.

CATATAN:
- Konten pengalaman sudah disiapkan 28 item berdasarkan PDF yang diberikan.
- Editor admin menggunakan JSON agar semua bagian bisa dikelola tanpa deploy ulang. Edit JSON dengan hati-hati; format harus valid.
- Untuk gambar, upload melalui panel Storage pada admin, lalu masukkan URL publik ke properti image di gallery/projects.
- HTML ini mempertahankan desain dari index.html yang dikirim. Asset gambar yang tidak ada dalam ZIP awal tetap perlu diunggah secara terpisah jika dirujuk oleh halaman.
- Setelah simpan data CMS, refresh halaman publik untuk melihat perubahan.
