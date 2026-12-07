# MyKandang

MyKandang adalah web katalog dan pemesanan ternak yang membantu pengunjung menemukan hewan, membandingkan pilihan, dan mengatur pemesanan secara daring. Web dirancang agar nyaman digunakan melalui laptop maupun ponsel.

## Fitur Customer

- **Katalog hewan:** mencari hewan, memilih kategori, memakai filter dan pengurutan, lalu melihat informasi seperti harga, stok, ras, umur, dan kondisi kesehatan.
- **Detail dan perbandingan:** melihat foto serta ulasan hewan, lalu membandingkan hingga tiga hewan berdampingan.
- **Wishlist dan keranjang:** menyimpan hewan favorit, menambahkan hewan ke keranjang, mengubah jumlah, atau menghapus item.
- **Pemesanan:** memesan langsung atau melalui keranjang; memilih kirim kurir atau ambil di kandang; memilih alamat dan jadwal serah-terima; serta menentukan metode pembayaran.
- **Pesanan dan ulasan:** melihat status pesanan, membatalkan pesanan yang masih menunggu, menyelesaikan pesanan yang sudah dibayar, dan memberi ulasan setelah pesanan selesai.
- **Akun dan bantuan:** memperbarui profil dan kata sandi, menyimpan beberapa alamat, dan melihat notifikasi. Customer dapat menghubungi tim MyKandang melalui chat bantuan atau mengirim pertanyaan lewat chat penjual pada halaman detail hewan.

## Fitur Admin

- **Dashboard:** melihat ringkasan jumlah pengguna, data hewan, pesanan yang menunggu, dan pembayaran yang belum dibayar.
- **Kelola kategori:** menambah, mengubah, dan menghapus kategori. Kategori yang masih dipakai tidak dapat dihapus.
- **Kelola katalog:** menambah dan mengubah data hewan, termasuk kategori, detail, harga, stok, status, deskripsi, dan foto. Data hewan yang sudah memiliki transaksi atau ulasan dipertahankan untuk menjaga riwayat.
- **Kelola pesanan:** melihat pesanan pelanggan dan memperbarui status pesanan maupun status pembayaran.
- **Kelola akun:** melihat daftar pengguna dan menghapus akun pelanggan. Akun admin dilindungi dari penghapusan.
- **Kelola percakapan:** membaca dan membalas pesan pelanggan, serta menghapus percakapan.

## Alur pemesanan

Pilih hewan dari katalog, lanjutkan ke pemesanan, tentukan cara dan jadwal serah-terima, lalu pantau statusnya melalui halaman pesanan.

## Coba web

Buka **[MyKandang](https://mykandang-app.vercel.app/)**. Gunakan akun berikut untuk mencoba web:

- **Admin:** `adminmykandang@gmail.com` · Kata sandi: `admin123*`
- **Pelanggan:** `fardhanalbiansya10@gmail.com` · Kata sandi: `fardhan123`

Kamu juga dapat membuat akun pelanggan sendiri melalui halaman daftar.

## Teknologi

- **Frontend:** HTML, CSS, dan JavaScript untuk halaman katalog, akun, pemesanan, chat, dan panel admin.
- **Backend:** Node.js dan Express untuk menjalankan logika aplikasi, memproses permintaan, dan mengatur akses berdasarkan role.
- **API:** endpoint berbasis JSON yang menghubungkan frontend dengan backend. Di web publik, API diakses melalui HTTPS pada domain MyKandang; saat dijalankan lokal, API menggunakan alamat localhost.
- **Database:** PostgreSQL di Supabase untuk menyimpan data pengguna, hewan, kategori, keranjang, pesanan, ulasan, dan percakapan.
- **Penyimpanan foto:** Supabase Storage untuk foto hewan yang diunggah melalui panel admin.
- **Hosting:** Vercel untuk menyediakan web agar dapat diakses secara online.

> **Catatan:** Pembayaran pada web ini masih berupa simulasi. Pesanan ditandai berhasil secara otomatis dan belum terhubung ke bank atau payment gateway.
