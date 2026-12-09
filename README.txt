FINTRACK — WEBSITE DEMONSTRASI
==============================

CARA MENJALANKAN DI WINDOWS + VS CODE
1. Ekstrak folder FinTrack_Website jika kamu menerima file ZIP.
2. Buka VS Code.
3. Pilih File > Open Folder, lalu pilih folder FinTrack_Website.
4. Buka file index.html.
5. Klik kanan di area kode lalu pilih "Open with Live Server" jika ekstensi Live Server sudah dipasang.
   Jika belum, kamu juga bisa klik dua kali index.html dari File Explorer untuk membukanya di browser.

AKUN DEMO
Email      : sarah@fintrack.demo
Kata sandi : fintrack123

FITUR APLIKASI
- Login dan daftar akun terhubung ke Supabase Authentication.
- Dashboard: total saldo otomatis, total pemasukan, total pengeluaran, transaksi terbaru.
- Tambah transaksi pemasukan/pengeluaran (maksimal 3 langkah).
- Ubah dan hapus transaksi.
- Daftar transaksi dengan pencarian, filter bulan/tanggal spesifik, jenis, dan kategori.
- Rekap bulanan dan target batas pengeluaran per bulan.
- Ekspor transaksi bulanan ke berkas Excel (.xlsx).
- Tampilan responsif untuk laptop dan HP.

PENYIMPANAN DATA & PRIVASI (KNF-01)
Aplikasi ini terhubung ke Supabase (Authentication + PostgreSQL) dengan Row Level Security (RLS) aktif pada tabel `transactions` dan `monthly_budgets`, sehingga setiap pengguna hanya dapat mengakses, mengubah, dan menghapus data miliknya sendiri secara tersinkronisasi di laptop maupun HP.

CATATAN RUANG LINGKUP
Fitur Transfer, Insight, pembayaran online, dan koneksi rekening bank tidak dibuat karena belum termasuk kebutuhan final yang disetujui dalam SRS/brief.
