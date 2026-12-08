# MP 2 CLASS MANAGEMENT SYSTEM (2026–2029)

Starter project website administrasi kelas dengan login username, role-based access, Supabase database online, dan hosting GitHub Pages.

## Isi proyek
- `index.html` — antarmuka web responsif dan modul administrasi.
- `supabase/schema.sql` — tabel, trigger, dan Row Level Security (RLS).
- `supabase/functions/admin-create-user/index.ts` — Edge Function untuk membuat akun dengan aman.

## 1. Siapkan Supabase
1. Buat project di https://supabase.com.
2. Buka SQL Editor dan jalankan seluruh isi `supabase/schema.sql`.
3. Buka Project Settings > API, salin Project URL dan anon/public key.
4. Di `index.html`, ganti:
   - `GANTI_DENGAN_SUPABASE_PROJECT_URL`
   - `GANTI_DENGAN_SUPABASE_ANON_KEY`
   Gunakan hanya anon/public key. JANGAN pernah menaruh `service_role` key di HTML atau GitHub.

## 2. Aktifkan pembuatan akun admin
Edge Function memakai Supabase service role di sisi server (aman, bukan di browser).
1. Install Supabase CLI dan login, lalu hubungkan folder proyek dengan project Supabase.
2. Set secret:
   `supabase secrets set SUPABASE_SERVICE_ROLE_KEY=ISI_SERVICE_ROLE_KEY`
   (Jalankan di terminal lokal; jangan kirim key ini ke siapa pun.)
3. Deploy:
   `supabase functions deploy admin-create-user`
4. Pastikan fungsi berjalan dan variabel standar `SUPABASE_URL` serta `SUPABASE_ANON_KEY` tersedia pada Edge Function.

## 3. Buat akun ketua pertama
Agar tidak ada akun admin bawaan dengan password publik:
1. Buat user pertama melalui Supabase Dashboard > Authentication > Users > Add user.
2. Gunakan email sementara berformat `ketua@mp2.class.invalid`, tetapkan password kuat, dan konfirmasi user.
3. Buka SQL Editor, cari UUID user tersebut lalu jalankan:
   `update public.profiles set username='ketua', full_name='Nama Ketua', role='ketua' where id='UUID_USER';`
4. Login di website menggunakan username `ketua` dan password yang dibuat.
5. Dari menu Kelola Akun, buat akun siswa dan pengurus lainnya. Bagikan password sementara secara pribadi.

## 4. Hosting di GitHub Pages
1. Upload `index.html` ke repository GitHub.
2. Repository > Settings > Pages > Deploy from a branch.
3. Pilih branch `main` dan folder `/root`, lalu Save.
4. Buka URL Pages setelah deployment selesai.

## Hak akses awal
- Ketua/Wakil: semua modul dan pengelolaan akun.
- Sekretaris: anggota, absensi, jadwal, pengumuman, program, voting, notulen, dokumen, inventaris.
- Bendahara: keuangan.
- Pengurus bidang: jadwal, pengumuman, program, inventaris, voting, notulen.
- Anggota: membaca data.

## Catatan penting sebelum dipakai seluruh kelas
- Ini adalah starter versi awal. Uji dengan akun contoh untuk setiap jabatan sebelum dipakai.
- Fitur lampiran file dokumen belum mengunggah file ke Storage; modul dokumen saat ini menyimpan tautan arsip.
- Absensi, voting, dan data anggota pada versi ini masih berupa catatan administrasi; alur absensi mandiri dan voting per-siswa dapat dikembangkan sebagai tahap berikutnya.
- Pertimbangkan menambahkan mekanisme ganti password, pemulihan akun admin, dan pembatasan akses data sensitif sebelum penggunaan produksi.
- Pastikan pengurus memahami aturan privasi: jangan menyimpan data pribadi yang tidak diperlukan.
