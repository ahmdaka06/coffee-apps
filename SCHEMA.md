# Database Schema Design - Coffee Shop POS

## 1. Daftar Tabel

1. `users`
   Menyimpan akun pengguna sistem, baik `Owner` maupun `Cashier`.

2. `product_categories`
   Menyimpan kategori menu seperti Coffee, Non-Coffee, Snack, dan Dessert.

3. `products`
   Menyimpan data produk yang dijual, termasuk harga, foto, status aktif, dan kategori.

4. `product_stocks`
   Menyimpan snapshot stok terkini per produk untuk kebutuhan baca cepat.

5. `stock_movements`
   Menyimpan histori semua perubahan stok, baik manual maupun akibat transaksi yang telah terkonfirmasi.

6. `dining_tables`
   Menyimpan data meja yang bisa dipilih saat transaksi dine-in.

7. `shifts`
   Menyimpan data buka dan tutup shift cashier beserta modal kas dan rekap kas.

8. `promos`
   Menyimpan promo atau diskon yang dapat diterapkan ke transaksi.

9. `orders`
   Menyimpan header order penjualan, meja opsional, shift, cashier, promo, status order, dan informasi checkout.

10. `order_items`
    Menyimpan item-item produk di dalam satu order, termasuk harga produk saat transaksi terjadi.

11. `payments`
    Menyimpan data checkout dan pembayaran Midtrans Snap, termasuk status webhook dan referensi eksternal.

## 2. Detail Tabel

### Tabel `users`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID user |
| name | VARCHAR(100) | NOT NULL | Nama lengkap user |
| username | VARCHAR(50) | NOT NULL, UNIQUE | Username untuk login |
| password_hash | VARCHAR(255) | NOT NULL | Hash password |
| role | ENUM('OWNER','CASHIER') | NOT NULL | Role pengguna |
| is_active | BOOLEAN | DEFAULT TRUE | Status akun |
| last_login_at | TIMESTAMP | NULL | Waktu login terakhir |
| created_at | TIMESTAMP | NOT NULL | Waktu data dibuat |
| updated_at | TIMESTAMP | NOT NULL | Waktu data terakhir diubah |

### Tabel `product_categories`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID kategori |
| name | VARCHAR(100) | NOT NULL | Nama kategori produk |
| description | VARCHAR(255) | NULL | Deskripsi singkat kategori |
| is_active | BOOLEAN | DEFAULT TRUE | Status kategori |
| deleted_at | TIMESTAMP | NULL | Soft delete kategori |
| created_at | TIMESTAMP | NOT NULL | Waktu data dibuat |
| updated_at | TIMESTAMP | NOT NULL | Waktu data terakhir diubah |

### Tabel `products`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID produk |
| category_id | VARCHAR(36) | NOT NULL, FK -> product_categories.id | Kategori produk |
| sku | VARCHAR(50) | NULL, UNIQUE | Kode internal produk |
| name | VARCHAR(120) | NOT NULL | Nama produk |
| description | TEXT | NULL | Deskripsi produk |
| image_url | VARCHAR(255) | NULL | Lokasi file atau URL foto produk |
| price | BIGINT UNSIGNED | NOT NULL | Harga produk dalam satuan terkecil uang |
| track_stock | TINYINT(1) | NOT NULL, DEFAULT 1 | Apakah stok produk dilacak sistem |
| is_available   | BOOLEAN | DEFAULT TRUE | Status jual produk |
| deleted_at | TIMESTAMP | NULL | Soft delete produk |
| created_at | TIMESTAMP | NOT NULL | Waktu data dibuat |
| updated_at | TIMESTAMP | NOT NULL | Waktu data terakhir diubah |

### Tabel `product_stocks`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID stok produk |
| product_id | VARCHAR(36) | NOT NULL, UNIQUE, FK -> products.id | Referensi produk, satu produk satu row stok |
| current_quantity | INT UNSIGNED | NOT NULL, DEFAULT 0 | Stok saat ini |
| minimum_quantity | INT UNSIGNED | NOT NULL, DEFAULT 0 | Ambang minimum stok |
| last_movement_at | TIMESTAMP | NULL | Waktu pergerakan stok terakhir |
| created_at | TIMESTAMP | NOT NULL | Waktu data dibuat |
| updated_at | TIMESTAMP | NOT NULL | Waktu data terakhir diubah |

### Tabel `stock_movements`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID histori stok |
| product_id | VARCHAR(36) | NOT NULL, FK -> products.id | Produk yang stoknya berubah |
| type | ENUM('purchase','sale','adjustment','return') | NOT NULL | Jenis pergerakan stok |
| quantity | INT | NOT NULL | Jumlah perubahan stok, boleh negatif untuk pengurangan |
| note | VARCHAR(255) | NULL | Catatan atau alasan perubahan stok |
| created_by | VARCHAR(36) | NOT NULL, FK -> users.id | User yang membuat pergerakan stok |
| created_at | TIMESTAMP | NOT NULL | Waktu histori dibuat |

### Tabel `dining_tables`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID meja |
| table_code | VARCHAR(30) | NOT NULL, UNIQUE | Kode atau nomor meja |
| display_name | VARCHAR(100) | NULL | Nama tampilan meja |
| capacity | SMALLINT UNSIGNED | NULL | Kapasitas kursi meja |
| is_active | BOOLEAN | DEFAULT TRUE | Status meja |
| deleted_at | TIMESTAMP | NULL | Soft delete meja |
| created_at | TIMESTAMP | NOT NULL | Waktu data dibuat |
| updated_at | TIMESTAMP | NOT NULL | Waktu data terakhir diubah |

### Tabel `shifts`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID shift |
| cashier_id | VARCHAR(36) | NOT NULL, FK -> users.id | Cashier pemilik shift |
| opening_cash | BIGINT | NOT NULL | Modal kas saat buka shift |
| closing_cash | BIGINT | NULL | Kas fisik saat tutup shift |
| total_sales | BIGINT | DEFAULT 0 | Total penjualan selama shift |
| status | ENUM('open','closed') | DEFAULT 'open' | Status shift |
| opened_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Waktu shift dibuka |
| closed_at | TIMESTAMP | NULL | Waktu shift ditutup |

### Tabel `promos`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID promo |
| code | VARCHAR(50) | NOT NULL, UNIQUE | Kode promo |
| name | VARCHAR(100) | NOT NULL | Nama promo |
| description | VARCHAR(255) | NULL | Deskripsi promo |
| discount_type | ENUM('PERCENTAGE','NOMINAL') | NOT NULL | Jenis diskon |
| discount_percentage_bp | INT UNSIGNED | NULL | Nilai diskon persen dalam basis point, misal 1250 = 12.50% |
| discount_nominal_amount | BIGINT UNSIGNED | NULL | Nilai diskon nominal dalam satuan terkecil uang |
| min_purchase_amount | BIGINT UNSIGNED | NULL | Minimum nilai belanja agar promo valid |
| start_at | TIMESTAMP | NOT NULL | Waktu mulai promo aktif |
| end_at | TIMESTAMP | NOT NULL | Waktu promo berakhir |
| is_active | BOOLEAN | DEFAULT TRUE | Status promo |
| deleted_at | TIMESTAMP | NULL | Soft delete promo |
| created_at | TIMESTAMP | NOT NULL | Waktu data dibuat |
| updated_at | TIMESTAMP | NOT NULL | Waktu data terakhir diubah |

### Tabel `orders`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID order |
| shift_id | VARCHAR(36) | NOT NULL, FK -> shifts.id | Shift tempat order dibuat |
| table_id | VARCHAR(36) | NULL, FK -> dining_tables.id | Meja order, nullable untuk takeaway |
| cashier_id | VARCHAR(36) | NOT NULL, FK -> users.id | Cashier pembuat order |
| promo_id | VARCHAR(36) | NULL, FK -> promos.id | Promo yang dipakai, maksimal satu promo |
| status | ENUM('draft','pending_payment','paid','cancelled') | NOT NULL | Status order |
| subtotal | BIGINT | NOT NULL | Total sebelum diskon |
| discount_amount | BIGINT | NOT NULL, DEFAULT 0 | Nilai diskon order |
| total | BIGINT | NOT NULL | Total akhir order |
| payment_method | VARCHAR(50) | NULL | Metode pembayaran yang dipilih saat checkout |
| midtrans_order_id | VARCHAR(100) | NULL, UNIQUE | Order ID yang dikirim ke Midtrans |
| created_at | TIMESTAMP | NOT NULL | Waktu data dibuat |
| updated_at | TIMESTAMP | NOT NULL | Waktu data terakhir diubah |

### Tabel `order_items`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID item order |
| order_id | VARCHAR(36) | NOT NULL, FK -> orders.id | Header order induk |
| product_id | VARCHAR(36) | NOT NULL, FK -> products.id | Produk yang dipilih |
| quantity | INT | NOT NULL | Jumlah item |
| price | BIGINT | NOT NULL | Harga produk saat transaksi, bukan harga produk terkini |
| subtotal | BIGINT | NOT NULL | Total baris item |
| created_at | TIMESTAMP | NOT NULL | Waktu data dibuat |

### Tabel `payments`

| nama_kolom | tipe_data | constraint | keterangan |
| --- | --- | --- | --- |
| id | VARCHAR(36) | PK, NOT NULL | UUID payment attempt |
| order_id | VARCHAR(36) | NOT NULL, FK -> orders.id | Order yang dibayar |
| provider | ENUM('MIDTRANS') | NOT NULL | Penyedia pembayaran |
| method | ENUM('SNAP') | NOT NULL | Metode pembayaran |
| status | ENUM('PENDING','PAID','FAILED','EXPIRED','CANCELLED') | NOT NULL, DEFAULT 'PENDING' | Status pembayaran |
| amount | BIGINT UNSIGNED | NOT NULL | Nilai yang ditagihkan |
| currency | CHAR(3) | NOT NULL, DEFAULT 'IDR' | Mata uang pembayaran |
| midtrans_order_id | VARCHAR(100) | NOT NULL, UNIQUE | Order ID yang dikirim ke Midtrans |
| midtrans_transaction_id | VARCHAR(100) | NULL, UNIQUE | ID transaksi dari Midtrans |
| snap_token | VARCHAR(255) | NULL | Token Snap untuk frontend |
| snap_redirect_url | VARCHAR(255) | NULL | URL redirect Snap jika diperlukan |
| webhook_payload | JSON | NULL | Payload webhook terakhir dari Midtrans |
| webhook_received_at | TIMESTAMP | NULL | Waktu webhook terakhir diterima |
| paid_at | TIMESTAMP | NULL | Waktu payment sukses terkonfirmasi |
| expires_at | TIMESTAMP | NULL | Batas akhir pembayaran |
| created_at | TIMESTAMP | NOT NULL | Waktu data dibuat |
| updated_at | TIMESTAMP | NOT NULL | Waktu data terakhir diubah |

## 3. Relasi Antar Tabel

1. `products.category_id` -> `product_categories.id`
   Satu kategori memiliki banyak produk.

2. `product_stocks.product_id` -> `products.id`
   Satu produk memiliki satu snapshot stok aktif.

3. `stock_movements.product_id` -> `products.id`
   Satu produk memiliki banyak histori pergerakan stok.

4. `stock_movements.created_by` -> `users.id`
   Histori stok menyimpan user yang melakukan pencatatan pergerakan.

5. `shifts.cashier_id` -> `users.id`
   Satu cashier dapat memiliki banyak shift secara historis, tetapi hanya satu shift `OPEN` pada saat yang sama.

6. `orders.shift_id` -> `shifts.id`
   Satu shift dapat memiliki banyak order.

7. `orders.cashier_id` -> `users.id`
   Satu cashier dapat membuat banyak order.

8. `orders.table_id` -> `dining_tables.id`
   Satu meja dapat dipakai di banyak order secara historis, dan boleh kosong untuk takeaway.

9. `orders.promo_id` -> `promos.id`
    Satu order hanya dapat memakai nol atau satu promo.

10. `order_items.order_id` -> `orders.id`
    Satu order memiliki banyak item.

11. `order_items.product_id` -> `products.id`
    Satu produk dapat muncul di banyak item order.

12. `payments.order_id` -> `orders.id`
    Satu order dapat memiliki satu atau lebih payment attempt, meskipun di versi awal umumnya satu attempt aktif.

## 4. Keputusan Desain Penting

### 4.1 UUID sebagai Primary Key

Semua primary key menggunakan `VARCHAR(36)` berisi UUID, bukan `AUTO_INCREMENT`, agar:
- ID dapat dibuat di level aplikasi Go tanpa bergantung pada database.
- Aman untuk diekspos ke API karena sulit ditebak.
- Lebih fleksibel jika nanti sistem berkembang ke multi-service atau sinkronisasi offline.

### 4.2 Nilai Uang Menggunakan BIGINT

Kolom harga, diskon nominal, total transaksi, modal kas, dan nilai pembayaran memakai `BIGINT` atau `BIGINT UNSIGNED` dalam satuan terkecil uang agar:
- Tidak ada error pembulatan seperti pada `FLOAT` atau `DOUBLE`.
- Perhitungan diskon, subtotal, dan revenue konsisten.
- Aman untuk nominal besar dan agregasi laporan.

Catatan:
- `cash_difference_amount` dibuat `BIGINT` bertanda karena selisih kas bisa bernilai negatif.

### 4.3 Persentase Promo Disimpan sebagai Basis Point

Kolom `discount_percentage_bp` memakai `INT UNSIGNED`, bukan `DECIMAL`, agar:
- Perhitungan promo tetap presisi tanpa floating point.
- Nilai persen mudah divalidasi, misalnya `10000 = 100.00%`.
- Perhitungan di Go dan MySQL lebih konsisten untuk rule promo.

### 4.4 Snapshot Data pada Order dan Item

Tabel `order_items` menyimpan snapshot harga produk melalui kolom `price`.

Alasannya:
- Histori order tidak berubah walaupun harga produk di master berubah setelah transaksi selesai.
- Laporan revenue dan audit tetap konsisten terhadap kondisi saat order terjadi.

### 4.5 Pemisahan Snapshot Stok dan Histori Stok

Stok dipisahkan menjadi:
- `product_stocks` untuk membaca stok terkini dengan cepat
- `stock_movements` untuk audit trail lengkap

Alasannya:
- Query stok harian menjadi sederhana dan cepat.
- Semua perubahan stok tetap bisa ditelusuri.
- Cocok dengan rule bahwa stok hanya berkurang setelah webhook Midtrans terkonfirmasi.

Pada desain terbaru, `stock_movements` dibuat sebagai log yang sederhana dan append-only:
- `type` menyimpan konteks bisnis utama pergerakan stok
- `quantity` memakai `INT` bertanda agar penambahan dan pengurangan bisa direpresentasikan langsung
- `created_at` cukup untuk audit karena record histori tidak semestinya diubah setelah dibuat

### 4.6 Payment Dipisahkan dari Order

Tabel `payments` dipisahkan dari `orders` karena proses bayar Midtrans bersifat asinkron dan punya lifecycle sendiri:
- token Snap dibuat saat checkout
- status berubah setelah webhook diterima
- bisa ada payment attempt lebih dari satu jika dibutuhkan

Dengan desain ini, order tetap menjadi entitas bisnis penjualan, sedangkan pembayaran menjadi entitas integrasi gateway.

### 4.7 Status (is_active) Menggunakan BOOLEAN

Kolom is_active yang nilainya terbatas menggunakan `BOOLEAN`, misalnya pada:
- `users.is_active`
- `dining_tables.is_active`
- `shifts.is_active`
- `promos.is_active`
- `orders.is_active`
- `payments.is_active`

Alasannya:
- Membatasi nilai agar tidak liar atau typo.
- Menyederhanakan validasi di level aplikasi dan query laporan.
- Memudahkan pembacaan state bisnis yang penting.

### 4.8 Soft Delete Hanya untuk Master Data yang Mutable

Kolom `deleted_at` digunakan pada tabel master yang berpotensi dihapus dari operasional tetapi tetap harus aman untuk histori:
- `product_categories`
- `products`
- `dining_tables`
- `promos`

Tabel operasional dan audit seperti `orders`, `order_items`, `payments`, `stock_movements`, dan `shifts` tidak menggunakan soft delete karena data tersebut merupakan catatan bisnis yang harus tetap utuh.

### 4.9 User Tidak Di-soft Delete

Tabel `users` cukup memakai `is_active = BOOLEAN` tanpa `deleted_at` karena:
- PRD menekankan aktivasi dan nonaktivasi cashier, bukan penghapusan akun.
- Riwayat order tetap harus menunjuk ke cashier yang sama.
- Menonaktifkan akun lebih aman daripada menghapus akun user yang pernah dipakai operasional.

### 4.10 Rule Penting yang Diakomodasi oleh Skema

Beberapa business rule dari PRD diakomodasi langsung oleh struktur tabel:
- Cashier wajib buka shift sebelum transaksi: `orders.shift_id` wajib ada.
- Satu transaksi hanya satu promo: cukup satu kolom `promo_id` di `orders`.
- Order yang sudah checkout tidak boleh diubah itemnya: `orders.status = 'pending_payment'` atau `orders.status = 'paid'` digunakan untuk mengunci perubahan di level aplikasi.
- Stok hanya berkurang setelah Midtrans confirmed: insert ke `stock_movements` dengan `type = 'sale'` hanya dilakukan setelah `payments.status = 'PAID'`.

## Catatan Implementasi

Beberapa rule tetap perlu dijaga di level aplikasi atau service Go, misalnya:
- hanya satu shift `OPEN` per cashier pada saat yang sama
- promo persen harus mengisi `discount_percentage_bp` dan promo nominal harus mengisi `discount_nominal_amount`
- `discount_amount` tidak boleh melebihi `subtotal`
- item order tidak boleh diubah setelah status order masuk `pending_payment` atau `paid`

Dokumen ini adalah desain skema konseptual-logis yang siap diturunkan ke SQL migration MySQL pada tahap implementasi.
