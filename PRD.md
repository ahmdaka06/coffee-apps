# Product Requirements Document (PRD)

## 1. Deskripsi Produk

Sistem Point of Sales (POS) ini adalah aplikasi untuk operasional coffee shop skala menengah yang membantu proses penjualan, pengelolaan produk, stok, meja, promo, shift kasir, dan pelaporan bisnis dalam satu sistem terpusat. Sistem akan dibangun menggunakan Go sebagai backend dan MySQL sebagai database utama.

Produk ini ditujukan untuk:
- Owner coffee shop yang membutuhkan kontrol operasional dan visibilitas bisnis harian.
- Cashier yang membutuhkan alur transaksi cepat, akurat, dan mudah digunakan saat melayani pelanggan.

Tujuan utama produk:
- Mempercepat proses transaksi di outlet.
- Mengurangi kesalahan manual pada stok, promo, dan pencatatan kas.
- Memberikan laporan bisnis yang mudah dipahami untuk pengambilan keputusan.
- Menyediakan fondasi sistem yang stabil untuk operasional 1 sampai beberapa outlet pada tahap berikutnya.

## 2. User Roles

### Owner

Owner adalah pengguna dengan akses administratif dan pengawasan bisnis. Owner dapat mengelola data master, pengguna cashier, stok, meja, promo, serta melihat laporan performa penjualan.

Akses Owner:
- Login ke sistem sebagai admin utama.
- Melihat dan mengelola seluruh data produk, kategori, stok, meja, promo, diskon, dan user cashier.
- Melihat dashboard laporan dan melakukan export laporan ke CSV.
- Melihat histori pergerakan stok dan performa transaksi per cashier.

### Cashier

Cashier adalah pengguna operasional harian yang fokus pada pembukaan shift, transaksi penjualan, penerapan promo aktif, checkout, dan peninjauan histori transaksi pada shift berjalan.

Akses Cashier:
- Login ke sistem sesuai akun yang diberikan Owner.
- Membuka dan menutup shift kas.
- Membuat transaksi baru untuk pelanggan berdasarkan meja dan produk yang dipilih.
- Menerapkan promo aktif ke transaksi jika memenuhi syarat.
- Melakukan checkout menggunakan Midtrans Snap.
- Melihat riwayat transaksi pada shift hari ini miliknya.

## 3. Fitur Owner

### 3.1 Manajemen Produk

Owner dapat membuat, melihat, mengubah, dan melakukan soft delete produk menu. Setiap produk memiliki nama, kategori, harga, SKU atau kode internal opsional, deskripsi singkat opsional, foto produk, dan status aktif atau nonaktif.

Ruang lingkup:
- CRUD produk.
- Upload dan ubah foto produk.
- Soft delete agar data historis transaksi tetap aman.
- Status aktif atau nonaktif untuk menentukan apakah produk bisa dijual.

Acceptance Criteria:
- Owner dapat menambah produk baru dengan minimal nama, kategori, dan harga.
- Owner dapat mengubah data produk tanpa memengaruhi histori transaksi lama.
- Produk yang di-soft delete tidak muncul di daftar penjualan cashier, tetapi tetap tersimpan untuk kebutuhan histori.
- Produk nonaktif tidak dapat dipilih saat transaksi baru.
- Foto produk dapat diunggah dan ditampilkan pada detail atau daftar produk.

### 3.2 Manajemen Kategori Produk

Owner dapat mengelola kategori produk untuk mengelompokkan menu seperti Coffee, Non-Coffee, Snack, atau Dessert.

Ruang lingkup:
- CRUD kategori.
- Pengaitan kategori ke produk.

Acceptance Criteria:
- Owner dapat menambah, mengubah, dan menonaktifkan atau menghapus kategori yang tidak digunakan.
- Setiap produk harus terhubung ke satu kategori aktif.
- Sistem mencegah penghapusan kategori yang masih dipakai produk aktif tanpa tindakan pengalihan kategori terlebih dahulu.

### 3.3 Manajemen Stok dengan Riwayat Pergerakan Stok

Owner dapat memantau dan menyesuaikan stok produk atau bahan jual yang dilacak oleh sistem. Setiap perubahan stok harus memiliki histori agar dapat diaudit.

Ruang lingkup:
- Lihat stok saat ini per item.
- Penyesuaian stok masuk dan keluar.
- Riwayat pergerakan stok dengan alasan perubahan.
- Keterkaitan pengurangan stok dari transaksi penjualan jika item menggunakan stok.

Acceptance Criteria:
- Owner dapat menambah atau mengurangi stok secara manual dengan alasan yang tercatat.
- Setiap perubahan stok menghasilkan histori yang memuat waktu, user, item, jumlah perubahan, dan alasan.
- Sistem menampilkan stok terkini yang konsisten setelah transaksi penjualan dan penyesuaian manual.
- Sistem mencegah stok menjadi negatif jika aturan stok minimum diterapkan.

### 3.4 Manajemen Meja

Owner dapat mengelola daftar meja yang digunakan dalam operasional dine-in di coffee shop.

Ruang lingkup:
- CRUD meja.
- Status meja aktif atau nonaktif.
- Nomor atau nama meja dan kapasitas opsional.

Acceptance Criteria:
- Owner dapat menambah, mengubah, dan menonaktifkan meja.
- Meja nonaktif tidak muncul saat cashier membuat transaksi baru.
- Nomor atau nama meja harus unik dalam satu outlet.

### 3.5 Manajemen User Cashier

Owner dapat membuat dan mengelola akun cashier yang akan menggunakan sistem.

Ruang lingkup:
- Buat akun cashier.
- Ubah profil dasar cashier.
- Aktivasi dan nonaktivasi akun.
- Reset kredensial atau kata sandi.

Acceptance Criteria:
- Owner dapat membuat akun cashier baru dengan data minimal nama, username, dan kata sandi awal.
- Cashier nonaktif tidak dapat login ke sistem.
- Riwayat transaksi tetap menunjukkan cashier pembuat transaksi meskipun akun sudah nonaktif.

### 3.6 Dashboard Laporan

Owner dapat melihat ringkasan performa bisnis dalam bentuk dashboard yang mudah dibaca.

Ruang lingkup:
- Revenue harian.
- Revenue mingguan.
- Revenue bulanan.
- Produk terlaris.
- Transaksi per cashier.

Acceptance Criteria:
- Owner dapat memilih rentang waktu laporan sesuai kebutuhan.
- Sistem menampilkan total revenue harian, mingguan, dan bulanan berdasarkan transaksi berhasil dibayar.
- Sistem menampilkan daftar produk terlaris berdasarkan quantity terjual.
- Sistem menampilkan jumlah transaksi dan total penjualan per cashier.
- Angka pada dashboard konsisten dengan data transaksi yang tersimpan.

### 3.7 Manajemen Promo dan Diskon

Owner dapat membuat promo dan diskon untuk mendukung penjualan. Promo dapat berbentuk persentase atau nominal tetap.

Ruang lingkup:
- CRUD promo.
- Jenis diskon persentase.
- Jenis diskon nominal.
- Periode aktif promo.
- Status aktif atau nonaktif promo.
- Aturan dasar seperti minimum pembelian opsional.

Acceptance Criteria:
- Owner dapat membuat promo dengan tipe persentase atau nominal.
- Promo hanya dapat diterapkan pada transaksi jika masih dalam periode aktif dan berstatus aktif.
- Sistem menghitung nilai diskon dengan benar sesuai tipe promo.
- Sistem mencegah diskon melebihi total transaksi.

### 3.8 Export Laporan ke CSV

Owner dapat mengunduh laporan dalam format CSV untuk kebutuhan analisis atau pelaporan eksternal.

Ruang lingkup:
- Export data transaksi.
- Export ringkasan revenue.
- Export laporan per cashier dan produk terlaris sesuai filter yang tersedia.

Acceptance Criteria:
- Owner dapat mengekspor laporan berdasarkan filter tanggal yang dipilih.
- File CSV yang dihasilkan dapat dibuka pada aplikasi spreadsheet umum.
- Data dalam CSV konsisten dengan data yang tampil pada dashboard atau daftar laporan.

## 4. Fitur Cashier

### 4.1 Manajemen Shift

Cashier harus membuka shift sebelum melakukan transaksi dan menutup shift setelah operasional selesai.

Ruang lingkup:
- Buka shift dengan modal kas awal.
- Tutup shift dengan rekap transaksi.
- Catat waktu buka dan tutup shift.

Acceptance Criteria:
- Cashier tidak dapat membuat transaksi sebelum shift dibuka.
- Saat buka shift, cashier wajib mengisi modal kas awal.
- Saat tutup shift, sistem menampilkan rekap transaksi, total penjualan, dan informasi kas yang dicatat.
- Satu cashier tidak dapat memiliki lebih dari satu shift aktif dalam waktu yang sama.

### 4.2 Buat Transaksi Baru

Cashier dapat membuat transaksi baru dengan memilih meja, memilih produk, dan mengatur quantity tiap item.

Ruang lingkup:
- Pilih meja untuk transaksi dine-in.
- Tambah atau hapus item produk.
- Ubah quantity item.
- Hitung subtotal otomatis.

Acceptance Criteria:
- Cashier dapat memilih hanya meja yang aktif.
- Cashier hanya dapat memilih produk yang aktif dan tersedia untuk dijual.
- Sistem menghitung subtotal transaksi secara otomatis saat item atau quantity berubah.
- Quantity item tidak boleh kurang dari 1.

### 4.3 Apply Promo Aktif ke Transaksi

Cashier dapat menerapkan promo aktif ke transaksi jika transaksi memenuhi syarat promo.

Ruang lingkup:
- Lihat daftar promo aktif yang relevan.
- Terapkan satu promo pada transaksi versi awal.
- Hitung total akhir setelah diskon.

Acceptance Criteria:
- Cashier hanya melihat promo yang aktif dan valid pada waktu transaksi.
- Sistem memvalidasi syarat promo sebelum promo diterapkan.
- Total akhir transaksi langsung diperbarui setelah promo dipilih.
- Sistem menolak penerapan promo yang kedaluwarsa atau tidak memenuhi syarat.

### 4.4 Checkout dengan Midtrans Snap

Cashier dapat menyelesaikan pembayaran transaksi melalui Midtrans Snap.

Ruang lingkup:
- Generate pembayaran Snap.
- Simpan status pembayaran.
- Tandai transaksi berhasil jika pembayaran sukses.

Acceptance Criteria:
- Sistem dapat membuat permintaan pembayaran ke Midtrans Snap untuk transaksi yang valid.
- Status transaksi berubah sesuai hasil pembayaran dari Midtrans.
- Transaksi hanya tercatat sebagai selesai jika pembayaran sukses atau terkonfirmasi.
- Sistem menyimpan referensi pembayaran untuk kebutuhan audit dan pelacakan.

### 4.5 Lihat Riwayat Transaksi Shift Hari Ini

Cashier dapat melihat daftar transaksi yang dibuat pada shift hari ini untuk monitoring operasional.

Ruang lingkup:
- Daftar transaksi shift aktif atau shift hari ini.
- Informasi nomor transaksi, waktu, meja, total, dan status pembayaran.

Acceptance Criteria:
- Cashier dapat melihat transaksi miliknya pada shift hari ini.
- Sistem menampilkan informasi utama transaksi secara ringkas dan mudah dicari.
- Data histori terbarui setelah transaksi baru dibuat atau status pembayaran berubah.

## 5. Business Rules

Aturan bisnis yang harus ditegakkan sistem:

1. Hanya user dengan role Owner yang dapat mengakses fitur administrasi, pelaporan, promo, stok, dan manajemen user.
2. Hanya user dengan role Cashier yang dapat menjalankan operasional shift dan transaksi penjualan sesuai hak aksesnya.
3. Cashier wajib membuka shift sebelum membuat transaksi apa pun.
4. Satu cashier hanya boleh memiliki satu shift aktif pada satu waktu.
5. Produk nonaktif atau ter-soft delete tidak boleh muncul pada pemilihan item transaksi.
6. Meja nonaktif tidak boleh dipilih pada transaksi baru.
7. Order yang sudah checkout tidak boleh diubah item, quantity, meja, maupun promo yang digunakan.
8. Semua perubahan stok harus tercatat dalam histori pergerakan stok.
9. Stok hanya berkurang setelah webhook Midtrans dengan status pembayaran terkonfirmasi berhasil diterima sistem.
10. Sistem harus menjaga konsistensi stok dan tidak boleh menghasilkan nilai stok negatif jika item diatur untuk pembatasan stok.
11. Promo hanya dapat diterapkan jika aktif, berada dalam periode berlaku, dan memenuhi syarat transaksi.
12. Satu transaksi hanya boleh menggunakan satu promo pada satu waktu.
13. Nilai diskon tidak boleh melebihi subtotal transaksi.
14. Revenue pada laporan hanya dihitung dari transaksi dengan status pembayaran berhasil atau selesai.
15. Soft delete pada data master tidak boleh menghapus histori transaksi yang sudah terjadi.
16. Setiap transaksi harus memiliki identitas cashier pembuat dan timestamp yang tercatat.
17. Integrasi pembayaran Midtrans Snap harus menyimpan status pembayaran terakhir dan referensi transaksi eksternal.
18. Export CSV hanya dapat diakses oleh Owner dan harus merefleksikan filter data yang dipilih saat export dilakukan.

## 6. Out of Scope

Fitur yang tidak dibangun pada versi ini:

- Program loyalty atau membership pelanggan.
- Split bill atau penggabungan beberapa transaksi menjadi satu pembayaran.
- Refund otomatis dan pembatalan pembayaran langsung dari payment gateway.
- Dukungan multi-outlet atau multi-branch.
- Manajemen bahan baku tingkat resep atau inventory per ingredient yang kompleks.
- Integrasi printer kitchen atau printer struk.
- Integrasi akuntansi pihak ketiga.
- Pemesanan online, delivery, atau integrasi marketplace makanan.
- Role tambahan selain Owner dan Cashier.
- Aplikasi mobile native untuk Android atau iOS.

## Catatan Implementasi Awal

Dokumen ini ditujukan sebagai fondasi versi awal produk. Prioritas utama versi pertama adalah kestabilan alur transaksi, akurasi stok, validasi promo, kontrol shift cashier, dan ketersediaan laporan dasar untuk Owner.
