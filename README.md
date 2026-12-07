# MyKandang

MyKandang adalah aplikasi web katalog dan pemesanan ternak. Pengunjung dapat mencari, membandingkan, dan memesan hewan; staff admin dapat mengelola katalog, pesanan, akun, serta percakapan. Tampilan mendukung layar laptop dan ponsel.

## Teknologi

- Frontend: HTML, CSS, dan JavaScript.
- Backend: Node.js dan Express.
- Database: PostgreSQL.
- Penyimpanan foto katalog: Supabase Storage (opsional, diperlukan untuk mengunggah foto dari panel admin).
- Deployment: Vercel.

## Fitur

**Pelanggan:** katalog dengan pencarian, kategori, filter, pengurutan, dan perbandingan maksimal tiga hewan; detail dan ulasan; wishlist dan keranjang; profil dan alamat tersimpan; pemesanan dengan pilihan kirim kurir atau ambil di kandang serta jadwal serah-terima; riwayat pesanan; notifikasi; dan chat bantuan.

**Staff admin:** ringkasan dashboard; pengelolaan kategori dan data hewan; unggah foto hewan; pengelolaan pesanan, akun pelanggan, dan percakapan. Akun admin dilindungi dari penghapusan. Kategori yang masih digunakan tidak dapat dihapus, dan data hewan yang terkait transaksi atau ulasan dipertahankan untuk menjaga riwayat.

## Menjalankan secara lokal

Siapkan Node.js, npm, dan PostgreSQL.

1. Buat database bernama `my_kandang`, lalu jalankan [`my_kandang.sql`](my_kandang.sql) satu kali pada database kosong. SQL ini membuat tabel utama dan data contoh.
2. Salin `backend/.env.example` menjadi `backend/.env`, lalu isi konfigurasi database. Contoh di PowerShell:

   ```powershell
   Copy-Item backend/.env.example backend/.env
   ```

3. Dari folder utama proyek, pasang dependensi backend dan jalankan server:

   ```sh
   npm install --prefix backend
   npm start --prefix backend
   ```

4. Buka <http://localhost:3000>.

### Variabel environment

| Variabel | Kegunaan |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Koneksi PostgreSQL lokal. Untuk proyek ini, `DB_NAME` umumnya `my_kandang`. |
| `DATABASE_URL` | Connection string PostgreSQL; digunakan jika diisi, sebagai pengganti variabel `DB_*`. `POSTGRES_URL` juga didukung. |
| `DB_SSL` | Atur ke `true` jika database memerlukan SSL di luar Vercel. |
| `PORT` | Port server lokal; nilai bawaan `3000`. |
| `AUTH_SECRET` | Secret untuk menandatangani sesi login. Gunakan nilai acak yang panjang; wajib diatur saat deployment ke Vercel. |
| `SUPABASE_URL`, `SUPABASE_SECRET_KEY` | Kredensial server untuk unggah foto ke Supabase Storage. Nama lama `SUPABASE_SERVICE_ROLE_KEY` juga didukung. |

Gunakan nilai lokal di `backend/.env`. Jangan commit file `.env` atau menaruh secret pada frontend.

## Deployment ke Vercel

1. Impor repository GitHub di [Vercel](https://vercel.com/new) dan gunakan folder utama proyek sebagai **Root Directory**.
2. Siapkan PostgreSQL yang dapat diakses oleh Vercel. Jalankan `my_kandang.sql` pada database itu terlebih dahulu; database `localhost` di komputer sendiri tidak dapat diakses deployment publik.
3. Tambahkan `DATABASE_URL` dan `AUTH_SECRET` di **Project Settings → Environment Variables**. Tambahkan `SUPABASE_URL` dan `SUPABASE_SECRET_KEY` bila fitur unggah foto admin digunakan.
4. Deploy proyek. Perubahan pada branch GitHub yang terhubung dapat memicu deployment baru. Perubahan variabel environment berlaku setelah deployment baru.

**Link publik:** <https://mykandang-app.vercel.app/>

## Penyimpanan foto di Supabase

Endpoint unggah foto menyimpan berkas ke Supabase Storage, bukan ke filesystem aplikasi.

1. Buat bucket bernama `hewan` dan aktifkan **Public bucket** agar foto katalog dapat dibuka melalui URL.
2. Atur batas ukuran berkas 5 MB dan izinkan MIME type `image/jpeg`, `image/png`, serta `image/webp`.
3. Isi `SUPABASE_URL` dan `SUPABASE_SECRET_KEY` pada `backend/.env` untuk lokal, atau pada environment Vercel untuk deployment.
4. Simpan secret key hanya pada environment backend. Jangan masukkan key asli ke frontend atau commit ke Git.

## Catatan data dan proses pemesanan

- Backend menerapkan tabel tambahan untuk alamat, jadwal serah-terima, dan notifikasi dari bagian `APP FEATURE SCHEMA` pada `my_kandang.sql` saat fitur tersebut digunakan.
- Pembayaran saat ini disimulasikan: pesanan langsung ditandai berhasil tanpa Virtual Account atau transaksi ke bank/payment gateway.
- Biaya kurir belum termasuk dalam total pesanan.
- Kolom umur pada SQL bertipe angka. Aplikasi menafsirkan nilainya sebagai bulan, mengikuti data contoh proyek.
- Akun pada SQL contoh tidak memiliki password yang dapat dipakai karena nilainya berupa placeholder (`hash_password_1`, `hash_admin`). Daftar akun melalui aplikasi. Untuk memberi role admin pada akun yang sudah terdaftar, jalankan perintah berikut di PostgreSQL:

  ```sql
  UPDATE pengguna
  SET role = 'staff_admin'
  WHERE email = 'email-akun-yang-didaftarkan@example.com';
  ```

  Keluar lalu masuk kembali agar role terbaru dimuat, kemudian buka menu **Admin**.

## Struktur proyek

```text
.
├── backend/                 # Express API, koneksi PostgreSQL, dan .env.example
├── public/                  # HTML, CSS, JavaScript, serta aset aplikasi
│   └── js/hewan/            # Model dan katalog hewan
├── my_kandang.sql           # Skema database dan data contoh
├── server.js                # Entry point Vercel
└── arsitektur-jaringan-mykandang.svg
```

`HewanUnggas` dan `HewanRuminansia` mengoverride method `kataKunciPencarianTambahan` dari kelas `Hewan`, getter `kelasTampilan`, dan getter `ikon` untuk mendukung pencarian kelompok serta tampilan kartu katalog.
