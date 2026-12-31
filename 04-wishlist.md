# **Modul Wishlist**

## **1\. Tujuan Modul**

Modul Wishlist menyediakan fitur bagi pelanggan untuk menyimpan daftar buku yang ingin dibeli atau dilihat kembali di kemudian hari.

Wishlist membantu pelanggan mengingat buku yang diminati tanpa harus langsung memasukkannya ke Cart atau melakukan pembelian.

## **2\. Ruang Lingkup**

Modul Wishlist mencakup:

* Menambahkan Product ke Wishlist.  
* Menghapus Product dari Wishlist.  
* Melihat daftar Wishlist.  
* Menampilkan informasi Product dalam Wishlist.  
* Memindahkan Product dari Wishlist ke Cart.  
* Memastikan Product tidak tersimpan lebih dari satu kali dalam Wishlist yang sama.

Modul Wishlist tidak menangani:

* Pengelolaan data Product dan SKU.  
* Pengelolaan harga dan promosi.  
* Pengelolaan stok dan ketersediaan.  
* Proses pembelian dan pembayaran.  
* Rekomendasi Product berdasarkan preferensi pelanggan.

Pengelolaan Product menjadi tanggung jawab modul Catalog and Books, harga menjadi tanggung jawab modul Pricing, ketersediaan menjadi tanggung jawab modul Inventory, dan proses pembelian menjadi tanggung jawab modul Cart dan Checkout.

## **3\. Business Rules**

1. Wishlist hanya dapat digunakan oleh pelanggan yang sudah login.  
2. Setiap pelanggan memiliki satu Wishlist.  
3. Wishlist menyimpan Product, bukan SKU. Pemilihan SKU dilakukan ketika pelanggan akan memasukkan Product ke Cart.  
4. Satu Product hanya dapat disimpan satu kali dalam Wishlist pelanggan yang sama.  
5. Product dapat ditambahkan ke Wishlist selama berstatus Active.  
6. Product yang sedang tidak tersedia atau kehabisan stok tetap dapat disimpan dalam Wishlist selama statusnya masih Active.  
7. Product berstatus Nonactive tidak dapat ditambahkan ke Wishlist.  
8. Perubahan harga, promosi, dan ketersediaan Product harus mengikuti data terbaru dari modul terkait ketika Wishlist ditampilkan.  
9. Menghapus Product dari Wishlist tidak memengaruhi Cart atau transaksi lainnya.  
10. Memindahkan Product dari Wishlist ke Cart tidak otomatis menghapus Product dari Wishlist.  
11. Penambahan Product ke Cart tetap mengikuti seluruh validasi dan aturan pada modul Cart.  
12. Wishlist tidak menjamin ketersediaan stok maupun harga Product sampai pelanggan melakukan proses pembelian sesuai ketentuan yang berlaku.

## **4\. User Flow**

### **4.1 Menambahkan Product ke Wishlist**

1. Pelanggan membuka halaman katalog atau Product Detail.  
2. Pelanggan menekan tombol Wishlist.  
3. Sistem memeriksa status login pelanggan.  
4. Jika belum login, pelanggan diarahkan ke halaman login.  
5. Jika sudah login, sistem memeriksa apakah Product sudah ada dalam Wishlist.  
6. Jika belum ada, sistem menyimpan Product ke Wishlist.  
7. Sistem menampilkan notifikasi bahwa Product berhasil ditambahkan.

### **4.2 Menghapus Product dari Wishlist**

1. Pelanggan membuka halaman Wishlist.  
2. Pelanggan menekan tombol hapus pada Product yang dipilih.  
3. Sistem menghapus Product dari Wishlist.  
4. Sistem memperbarui daftar Wishlist.  
5. Sistem menampilkan notifikasi keberhasilan.

### **4.3 Memindahkan Product ke Cart**

1. Pelanggan membuka halaman Wishlist.  
2. Pelanggan memilih Product yang ingin dibeli.  
3. Pelanggan menekan tombol Tambah ke Keranjang.  
4. Jika Product memiliki beberapa SKU, pelanggan memilih SKU yang diinginkan.  
5. Sistem meneruskan permintaan ke modul Cart.  
6. Modul Cart menjalankan validasi Product, SKU, harga, dan ketersediaan.  
7. Jika berhasil, Product masuk ke Cart.  
8. Product tetap berada dalam Wishlist.

## **5\. UI/UX**

### **5.1 Halaman**

**Halaman Wishlist**

Menampilkan seluruh Product yang telah disimpan oleh pelanggan.

Informasi yang ditampilkan:

* Cover buku.  
* Judul Product.  
* Brand atau penerbit.  
* Harga terbaru.  
* Informasi diskon atau promosi jika tersedia.  
* Status ketersediaan.  
* Tombol hapus dari Wishlist.  
* Tombol Tambah ke Keranjang.

Jika Product memiliki beberapa SKU, pemilihan SKU dilakukan ketika pelanggan menambahkan Product ke Cart.

### **5.2 Layout**

**Desktop**

* Menggunakan layout daftar atau grid Product Card.  
* Mengikuti sistem layout katalog dan Product Card global.

**Mobile**

* Menggunakan layout daftar atau grid sesuai pola Product Card global.  
* Tombol aksi harus mudah dijangkau.  
* Informasi penting tetap terbaca tanpa membuat tampilan terlalu padat.

### **5.3 Komponen**

* Wishlist Button pada Product Card dan Product Detail.  
* Wishlist Product Card.  
* Remove Wishlist Button.  
* Add to Cart Button.  
* Empty Wishlist State.  
* Notification atau Toast.

Komponen Wishlist Button harus menggunakan tampilan yang konsisten di seluruh halaman Customer Platform.

### **5.4 Interaksi**

* Tombol Wishlist berubah tampilannya ketika Product sudah tersimpan.  
* Pelanggan dapat menambahkan atau menghapus Product melalui tombol Wishlist.  
* Pelanggan dapat menghapus Product langsung dari halaman Wishlist.  
* Pelanggan dapat menambahkan Product ke Cart tanpa harus menghapusnya dari Wishlist.  
* Sistem memberikan feedback atas setiap tindakan yang berhasil atau gagal.

### **5.5 Responsive Behavior**

* Tampilan Wishlist mengikuti pola responsive Product Card global.  
* Pada layar kecil, tombol dan informasi Product disusun agar tetap mudah digunakan.  
* Tidak ada fitur khusus yang hanya tersedia pada desktop.

## **6\. Backend Logic**

### **6.1 Proses**

**Add to Wishlist**

1. Menerima identitas pelanggan dan Product.  
2. Memastikan pelanggan sudah terautentikasi.  
3. Memastikan Product tersedia dan berstatus Active.  
4. Memeriksa apakah Product sudah tersimpan dalam Wishlist.  
5. Menyimpan data jika belum ada.  
6. Mengembalikan status keberhasilan.

**Remove from Wishlist**

1. Memastikan pelanggan memiliki akses terhadap Wishlist.  
2. Memastikan Product tercatat dalam Wishlist pelanggan tersebut.  
3. Menghapus relasi Product dari Wishlist.  
4. Mengembalikan status keberhasilan.

**Get Wishlist**

1. Mengambil daftar Product milik pelanggan yang sedang login.  
2. Mengambil informasi Product dari Catalog.  
3. Mengambil harga terbaru dari Pricing.  
4. Mengambil ketersediaan terbaru dari Inventory.  
5. Mengembalikan data untuk ditampilkan pada halaman Wishlist.

### **6.2 Validasi**

* Pelanggan harus sudah login.  
* Product harus ditemukan.  
* Product harus berstatus Active ketika ditambahkan.  
* Product tidak boleh tersimpan lebih dari satu kali dalam Wishlist pelanggan yang sama.  
* Pelanggan hanya dapat mengubah Wishlist miliknya sendiri.  
* Penambahan ke Cart harus mengikuti validasi modul Cart.

### **6.3 Status dan Transisi**

Wishlist tidak membutuhkan sistem status tersendiri.

Status keberadaan Product dalam Wishlist cukup ditentukan berdasarkan relasi antara pelanggan dan Product:

* Tersimpan: Product berada dalam Wishlist.  
* Tidak tersimpan: Product tidak berada dalam Wishlist.

Status ketersediaan Product ditampilkan berdasarkan data Inventory, bukan disimpan sebagai status Wishlist.

### **6.4 Error Handling**

Sistem harus menangani kondisi berikut:

* Pelanggan belum login.  
* Product tidak ditemukan.  
* Product sudah ada dalam Wishlist.  
* Product berstatus Nonactive.  
* Product tidak lagi tersedia untuk ditampilkan.  
* Koneksi atau penyimpanan database gagal.  
* Product gagal dimasukkan ke Cart.

Pesan kesalahan harus informatif dan tidak menampilkan detail teknis internal kepada pelanggan.

## **7\. Database Interaction**

Wishlist menggunakan tabel:

### **7.1 `wishlists`**

Menyimpan data Wishlist pelanggan.

Kolom utama:

* `id`  
* `user_id`  
* `created_at`  
* `updated_at`

Ketentuan:

* Satu pelanggan hanya memiliki satu Wishlist.  
* `user_id` memiliki unique constraint.  
* Relasi ke tabel `users`.

### **7.2 `wishlist_items`**

Menyimpan daftar Product dalam Wishlist.

Kolom utama:

* `id`  
* `wishlist_id`  
* `product_id`  
* `created_at`

Ketentuan:

* `wishlist_id` mengacu pada tabel `wishlists`.  
* `product_id` mengacu pada tabel `products`.  
* Kombinasi `wishlist_id` dan `product_id` harus unik.  
* Penghapusan item Wishlist tidak boleh menghapus Product.

## **8\. Authorization**

* Pelanggan yang sudah login dapat mengakses Wishlist miliknya sendiri.  
* Pelanggan tidak dapat melihat, menambah, atau menghapus item Wishlist milik pelanggan lain.  
* Tindakan terhadap Wishlist harus menggunakan identitas pelanggan dari session atau mekanisme autentikasi server, bukan mempercayai identitas yang dikirim bebas oleh client.  
* Admin tidak memiliki akses untuk mengubah Wishlist pelanggan melalui fitur pengelolaan katalog.

## **9\. API / Server Actions**

Endpoint yang disediakan:

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/api/v1/wishlist` | Mengambil Wishlist pelanggan |
| POST | `/api/v1/wishlist/items` | Menambahkan Product |
| DELETE | `/api/v1/wishlist/items/{product_id}` | Menghapus Product |

Endpoint harus menerapkan autentikasi dan otorisasi pelanggan.

Untuk Customer Platform, interaksi dapat menggunakan server actions atau endpoint internal sesuai kebutuhan implementasi CodeIgniter 4\.

## **10\. Notification**

Notifikasi ditampilkan melalui Toast atau komponen feedback global.

Contoh pesan:

* "Buku berhasil ditambahkan ke Wishlist."  
* "Buku berhasil dihapus dari Wishlist."  
* "Buku sudah ada di Wishlist."  
* "Buku tidak dapat ditambahkan ke Wishlist."  
* "Buku berhasil ditambahkan ke Keranjang."

Modul Wishlist tidak memerlukan notifikasi email, WhatsApp, atau push notification khusus.

## **11\. Edge Cases**

1. **Product sudah ada dalam Wishlist:** Sistem tidak membuat duplikasi dan tetap menampilkan status tersimpan.  
2. **Product kehabisan stok:** Product tetap dapat disimpan dan ditampilkan dengan status Habis.  
3. **Product berubah menjadi Nonactive:** Product tidak dapat ditambahkan lagi dan tidak ditampilkan sebagai Product aktif di storefront.  
4. **Harga Product berubah:** Wishlist menampilkan harga terbaru.  
5. **Product memiliki beberapa SKU:** Pelanggan memilih SKU ketika menambahkan Product ke Cart.  
6. **Product gagal masuk ke Cart:** Product tetap berada dalam Wishlist.  
7. **Pelanggan menghapus Product:** Hanya relasi Wishlist yang dihapus.  
8. **Product dihapus dari database:** Relasi Wishlist harus ditangani sesuai aturan integritas referensial; jangan sampai menyebabkan data Wishlist menjadi tidak valid.  
9. **Permintaan penambahan berulang:** Unique constraint database mencegah duplikasi item.

## **12\. Acceptance Criteria**

1. Pelanggan yang sudah login dapat menambahkan Product ke Wishlist.  
2. Pelanggan dapat melihat seluruh Product yang tersimpan dalam Wishlist miliknya.  
3. Pelanggan dapat menghapus Product dari Wishlist.  
4. Product yang sama tidak dapat tersimpan lebih dari satu kali dalam Wishlist pelanggan yang sama.  
5. Status Wishlist pada Product Card dan Product Detail konsisten.  
6. Product yang habis stok tetap dapat disimpan selama berstatus Active.  
7. Harga dan ketersediaan yang ditampilkan mengikuti data terbaru.  
8. Pelanggan dapat memindahkan Product ke Cart tanpa otomatis menghapusnya dari Wishlist.  
9. Pelanggan tidak dapat mengakses Wishlist milik pelanggan lain.  
10. Halaman Wishlist berfungsi dengan baik pada perangkat mobile dan desktop.

## **13\. Open Questions**

1. Apakah Wishlist hanya tersedia bagi pelanggan yang sudah login, atau perlu mendukung Wishlist sementara untuk Guest melalui browser?  
2. Apakah Product Nonactive yang sebelumnya tersimpan dalam Wishlist akan otomatis dihapus, atau cukup tidak ditampilkan pada storefront?

&nbsp;