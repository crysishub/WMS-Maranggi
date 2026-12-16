# Gudang – Sate Maranggi Pa Nur & Kopi Jaya

Aplikasi manajemen gudang (satu file HTML + Supabase).

## Cara upload ke GitHub dan menjalankannya sebagai aplikasi

1. Buka github.com, klik **New repository**. Beri nama, misalnya `gudang`.
2. Klik **uploading an existing file**, lalu seret SEMUA isi folder ini
   (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `.nojekyll`).
   Klik **Commit changes**.
3. Buka **Settings → Pages**. Pada *Build and deployment* pilih
   **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1–2 menit. Alamatnya muncul di halaman itu:
   `https://NAMA-GITHUB-ANDA.github.io/gudang/`
5. Buka alamat itu di Chrome atau Edge, lalu klik tombol **Install** di pojok kanan atas
   aplikasi (atau ikon install di kolom alamat). Aplikasi punya ikon di Desktop dan Start Menu.

## Memperbarui aplikasi
Buka repository → **Add file → Upload files** → unggah `index.html` yang baru
(nama file harus `index.html`) → **Commit changes**. Muat ulang aplikasi setelah 1–2 menit.

## Penting
- Isi file `index.html` memuat daftar barang dan data contoh untuk Mode Coba.
  Repository gratis di GitHub Pages bersifat **publik**, jadi orang yang tahu alamatnya
  bisa melihat daftar barang itu. Kunci Supabase dan password TIDAK ada di file ini;
  keduanya diketik di layar login dan hanya disimpan di browser Anda.
- Jangan unggah file `.sql` atau cadangan data ke repository ini.

## Membuat akun untuk masuk aplikasi (Supabase)
Aplikasi tidak punya tombol "daftar". Akun dibuat sekali oleh pemilik di Supabase:
1. Supabase → project Anda → **Authentication → Users → Add user → Create new user**.
2. Isi email dan password, **centang Auto Confirm User**, lalu **Create user**.
3. Supabase → **SQL Editor**, jalankan (ganti emailnya):
   `insert into public.pemilik select id from auth.users where email = 'email-anda@contoh.com' on conflict do nothing;`
4. Ambil alamat dan kunci di **Project Settings → API**: *Project URL* dan *anon / publishable key*
   (JANGAN pakai service_role).
5. Buka aplikasi, isi URL, key, email, dan password, lalu klik **Masuk**.
Hanya akun yang terdaftar di tabel `pemilik` yang bisa membaca dan menyimpan data.
