# Desy Riyanti Portfolio — GitHub + Supabase CMS

## Isi paket
- `index.html` — website portofolio (single-page HTML) dengan admin CMS Supabase.
- `config.js` — tempat URL project dan anon/public key Supabase.
- `supabase/schema.sql` — tabel, Row Level Security (RLS), admin allowlist, dan bucket foto.

## 1. Siapkan Supabase
1. Buat project di https://supabase.com/.
2. Buka **SQL Editor**, jalankan seluruh isi `supabase/schema.sql`.
3. Buka **Project Settings → API** (atau API Keys). Salin Project URL dan anon/public key. Jangan pernah memakai `service_role` key di website.
4. Isi `config.js`:
   - `url`: Project URL.
   - `anonKey`: anon/public key.
5. Simpan perubahan.

## 2. Buat akun admin
1. Di Supabase buka **Authentication → Users → Add user**.
2. Buat akun dengan email admin yang kamu inginkan dan password kuat. (Email kontak publik tidak otomatis menjadi akun login.)
3. Salin UUID user tersebut dari daftar Users.
4. Jalankan SQL berikut di SQL Editor, ganti UUID dengan milik akunmu:

```sql
insert into public.portfolio_admins (user_id)
values ('PASTE_AUTH_USER_UUID_HERE');
```

Hanya UUID yang terdaftar di `portfolio_admins` dapat menyimpan perubahan. Login lain yang tidak terdaftar akan ditolak.

## 3. Upload ke GitHub
1. Buat repository GitHub baru.
2. Upload `index.html`, `config.js`, dan folder `supabase/`.
3. Aktifkan GitHub Pages: **Settings → Pages → Deploy from a branch → main / root**.
4. Buka URL website yang terbit. Pastikan file `config.js` berada satu folder dengan `index.html`.

## 4. Masuk admin
Buka alamat website dengan hash `#admin`, contoh:
`https://USERNAME.github.io/REPOSITORY/#admin`
Masukkan email dan password yang dibuat di Supabase. Setelah login, editor JSON akan tampil.

## 5. Mengedit konten
Editor menyimpan satu objek JSON dengan bagian utama:
- `profile`: hero, about, email, WhatsApp, LinkedIn.
- `experience`: daftar pengalaman kerja (array; bisa memuat 28 atau lebih entri). Setiap item memakai `date`, `title`, `company`, `en`, `id`.
- `projects`: daftar proyek. Pertahankan field `year`, `tag`, `role`, `en`, `id`, `descEn`, `descId`, `scope`, dan `image` sesuai data proyek yang ada.
- `gallery`: array pasangan `[imageKeyOrUrl, caption]`.

Tekan **SAVE CHANGES** untuk menyimpan ke Supabase. Pengunjung website akan memuat data terbaru dari database. Simpan cadangan JSON sebelum mengedit.

### Foto baru
Gunakan bagian **UPLOAD FOTO / DOKUMENTASI** di panel admin. Setelah upload, salin URL publik yang dihasilkan ke field `image` pada proyek atau pasangan pertama item `gallery`. Untuk gambar profil, gunakan URL sebagai nilai image asset yang sesuai di data website. Batas ukuran upload 10 MB; format JPEG, PNG, WebP, GIF.

## Keamanan penting
- `config.js` hanya berisi Project URL dan anon/public key; key ini memang untuk browser.
- Jangan pernah menaruh `service_role` key di HTML, JavaScript, GitHub, atau browser.
- RLS membolehkan publik membaca konten, tetapi hanya akun yang UUID-nya ada di `portfolio_admins` dapat menulis dan mengunggah.
- `#admin` hanya membuka layar login, bukan memberikan hak admin. Hak akses diverifikasi oleh Supabase Auth + tabel admin.
- Aktifkan konfirmasi email / kebijakan password di Supabase sesuai kebutuhan.

## Catatan
Website ini tetap berupa HTML statis agar mudah dipasang di GitHub Pages. Admin mengelola konten terstruktur melalui editor JSON. Perubahan konten teks, daftar pengalaman, proyek, galeri, dan kontak tersimpan di Supabase; file HTML tidak perlu diubah setiap kali konten diedit.
