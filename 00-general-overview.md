# **Bookstore E-Commerce Platform**

# **00 — General Overview**

## **1\. Project Overview**

### **1.1 Project Description**

Platform e-commerce untuk toko buku yang menyediakan layanan penjualan buku secara online melalui website yang responsif dan dapat digunakan sebagai Progressive Web App (PWA).

Sistem memiliki dua area utama:

**1\. Customer Platform**

Digunakan pelanggan untuk mencari, melihat, menyimpan, melakukan reservasi, dan membeli buku, serta menggunakan fitur lain yang berkaitan dengan aktivitas pelanggan.

**2\. Admin Platform**

Digunakan pengelola toko untuk mengelola produk, harga, stok, pesanan, pembayaran, pengadaan, pengiriman, promosi, dan operasional toko.

Admin Platform juga mencakup akses Owner. Owner memiliki kewenangan sebagai pengelola sekaligus pemegang keputusan bisnis, termasuk:

* Menentukan kebijakan bisnis.  
* Mengelola dan menyetujui perubahan harga.  
* Menyetujui keputusan operasional tertentu.  
* Mengelola pengaturan penting sistem.  
* Mengawasi aktivitas dan kinerja operasional toko.

Customer Platform dan Admin Platform menggunakan backend dan database yang sama, tetapi memiliki antarmuka, fungsi, dan hak akses yang berbeda.

### **1.2 Project Objectives**

Tujuan pengembangan sistem:

1. Menyediakan katalog buku yang terstruktur dan mudah dicari.  
2. Mendukung penjualan berbagai SKU, format buku, dan paket buku.  
3. Mendukung penjualan buku ready stock dan pemenuhan pesanan melalui proses preorder/reservasi.  
4. Mendukung tiga skema pengadaan untuk produk yang belum tersedia dalam penguasaan toko:  
   1. Preorder yang dibuka oleh toko atas inisiatif sendiri untuk memperkirakan jumlah kebutuhan dan pengadaan buku dari pemasok.  
   2. Preorder yang dibuka oleh penerbit untuk buku yang akan diterbitkan atau dicetak.  
   3. Pemenuhan permintaan pelanggan melalui pengadaan buku dari stok ready di penerbit atau supplier lain.  
5. Menyediakan mekanisme virtual stock untuk membatasi jumlah reservasi berdasarkan estimasi atau kuota ketersediaan pemasok.  
6. Mengelola harga jual, HPP, promosi, dan diskon.  
7. Mendukung penjualan melalui website dan marketplace.  
8. Mengelola pemenuhan pesanan dari beberapa sumber pengadaan.  
9. Menyediakan laporan operasional dan keuangan.  
10. Mengurangi pekerjaan manual melalui otomatisasi yang diperlukan.  
11. Menyediakan pencatatan aktivitas pengguna untuk pengawasan dan audit.

### **1.3 Project Principles**

Prinsip dasar yang menjadi acuan dalam perancangan dan pembangunan sistem.

#### **1.3.1 Product and SKU**

1. Product Master merepresentasikan satu judul atau produk buku.  
2. SKU merepresentasikan unit jual atau varian produk yang dapat dijual.  
3. Satu Product Master dapat memiliki beberapa SKU.  
4. Data bibliografi tidak boleh diduplikasi pada setiap SKU.

#### **1.3.2 Inventory and Stock**

1. Stok fisik dan virtual stock harus dibedakan.  
2. Stok fisik milik dan dalam penguasaan toko harus dibedakan dari stok yang masih berada di supplier.  
3. Virtual stock digunakan untuk mengendalikan kapasitas reservasi dan perencanaan pengadaan.  
4. Virtual stock tidak otomatis dianggap sebagai stok yang telah dimiliki atau dikuasai toko.  
5. Stok pemasok tidak boleh otomatis diperlakukan sebagai ready stock milik toko.  
6. Setiap perubahan status dan jumlah stok harus tercatat dan dapat ditelusuri.

#### **1.3.3 Sales and Transaction**

1. Produk ready stock yang telah dimiliki dan dikuasai toko dapat langsung masuk ke proses checkout.  
2. Produk yang belum dimiliki atau belum dikuasai toko harus melalui proses reservasi dan pengadaan terlebih dahulu.  
3. Reservasi bukan transaksi jual beli final.  
4. Pelanggan tidak melakukan pembayaran harga buku pada tahap reservasi.  
5. Akad jual beli final dilakukan setelah barang tersedia dan berada dalam penguasaan toko.  
6. Buku hasil reservasi yang telah siap dibeli dapat digabungkan dengan buku ready stock dalam satu checkout.  
7. Satu invoice memiliki satu shipment.  
8. Harga dan informasi produk dalam transaksi harus disimpan sebagai snapshot agar perubahan data master tidak mengubah transaksi lama.

#### **1.3.4 Procurement and Fulfilment**

1. Sistem harus mendukung pengadaan melalui penerbit, supplier, dan reseller lain.  
2. Proses pengadaan harus dibedakan berdasarkan sumber dan skema pemenuhan barang.  
3. Barang yang diperoleh melalui pengadaan harus diterima secara fisik di gudang toko sebelum ditawarkan untuk checkout kepada pelanggan.  
4. Barang yang sudah diterima dapat dialokasikan untuk memenuhi reservasi pelanggan.  
5. Proses pengadaan, penerimaan, dan alokasi barang harus memiliki pencatatan yang dapat diaudit.

#### **1.3.5 Pricing, Payment and Tax**

1. Sistem harus mendukung pengelolaan harga jual, HPP, promosi, dan diskon.  
2. Harga transaksi harus tercatat sesuai kondisi saat transaksi dilakukan.  
3. Pembayaran awal menggunakan transfer bank manual.  
4. Payment gateway merupakan pengembangan jangka panjang.  
5. Harga produk yang ditampilkan sudah termasuk pajak.  
6. Tidak ada tambahan pajak produk pada saat checkout.  
7. Pencatatan dan pelaporan pajak tetap mengikuti kebutuhan akuntansi dan ketentuan yang berlaku.

#### **1.3.6 Application and Data Integrity**

1. Database harus dinormalisasi sesuai kebutuhan bisnis dan integritas data.  
2. Riwayat transaksi dan data keuangan tidak boleh hilang akibat penghapusan data master.  
3. Proses transaksi harus menjaga konsistensi antara pesanan, pembayaran, persediaan, dan pengiriman.  
4. Perubahan data penting harus divalidasi sebelum disimpan.  
5. Aktivitas penting pengguna harus tercatat untuk pengawasan dan audit.  
6. Hak akses menggunakan Role-Based Access Control (RBAC).

#### **1.3.7 User Experience**

1. Antarmuka harus menggunakan pendekatan mobile-first.  
2. Website harus responsif dan mengutamakan kemudahan penggunaan.  
3. Customer Platform dan Admin Platform memiliki antarmuka serta kebutuhan interaksi yang berbeda.  
4. Proses pembelian, reservasi, dan pemantauan pesanan harus disajikan secara jelas kepada pelanggan.

### **1.4 Application Scope**

#### **1.4.1 Customer Platform**

Fitur utama:

* Registrasi dan login.  
* Login menggunakan Google.  
* Katalog dan pencarian buku.  
* Kategori dan filter produk.  
* Detail produk.  
* Wishlist.  
* Shopping cart.  
* Pemisahan keranjang ready stock dan keranjang preorder/reservasi.  
* Pengajuan reservasi buku.  
* Pemantauan status reservasi dan pengadaan.  
* Konfirmasi dan checkout buku yang sudah tersedia.  
* Checkout dan pembayaran.  
* Riwayat dan status pesanan.  
* Notifikasi dalam website.  
* Review produk setelah pesanan selesai.

#### **1.4.2 Admin Platform**

Fitur utama:

* Dashboard.  
* Manajemen produk dan SKU.  
* Manajemen kategori dan atribut buku.  
* Manajemen brand, publisher, dan supplier.  
* Manajemen harga dan HPP.  
* Manajemen promosi dan diskon.  
* Manajemen gudang dan persediaan.  
* Manajemen pesanan.  
* Manajemen pembayaran dan refund.  
* Manajemen preorder dan reservasi.  
* Manajemen pengadaan dan sourcing barang.  
* Manajemen penerimaan barang.  
* Manajemen alokasi stok.  
* Manajemen pengiriman.  
* Manajemen pelanggan.  
* Generate Katalog PDF.  
* Laporan operasional.  
* Laporan keuangan, pajak, dan zakat.  
* User Activity Log dan Login Activity Log.  
* Role dan Permission Management.  
* System Settings.

### **1.5 Technology Overview**

| Component | Technology |
| :---- | :---- |
| Backend | PHP CodeIgniter 4 |
| Database | MySQL |
| UI Framework | Bootstrap 6 |
| Frontend Framework | Belum diputuskan |
| Search Engine | Meilisearch Community Edition (usulan teknologi) |
| API | REST API |
| Architecture | Shared backend, separate customer and admin frontend |
| Application Type | Responsive Web / PWA |

### **1.6 Application Separation**

Customer Platform dan Admin Platform merupakan dua area aplikasi yang terpisah, tetapi menggunakan backend dan database yang sama.

Rencana struktur domain:

| Domain | Application |
| :---- | :---- |
| www\.jajanbukujogja.com | Customer Platform |
| admin.jajanbukujogja.com | Admin Platform |
| api.jajanbukujogja.com | Backend API |

Nama domain tersebut hanya contoh dan dapat disesuaikan.

Pemisahan aplikasi bertujuan untuk:

* Memisahkan pengalaman pelanggan dan pengelola toko.  
* Mempermudah pengelolaan hak akses.  
* Mempermudah pengembangan dan pemeliharaan masing-masing area.  
* Menjaga konsistensi data melalui backend dan database bersama.

### **1.7 Language Convention**

Ketentuan penggunaan bahasa dalam proyek:

| Area | Convention |
| :---- | :---- |
| Bahasa antarmuka | English UK |
| Nama tabel database | English UK |
| Nama kolom database | English UK |
| Enum dan internal code | English UK |
| Source code | English |
| Komentar source code | Bahasa Indonesia |
| Dokumentasi sistem | Bahasa Indonesia |
| Ejaan English | British English |

Penggunaan istilah teknis dalam dokumentasi dapat mempertahankan istilah bahasa Inggris apabila lebih tepat dan umum digunakan dalam pengembangan perangkat lunak.

### **1.8 Decision Status**

Dokumentasi menggunakan tiga status keputusan:

* **Disepakati** — keputusan telah dikonfirmasi oleh pemilik proyek.  
* **Usulan** — rancangan yang direkomendasikan tetapi belum dikonfirmasi.  
* **Belum diputuskan** — membutuhkan keputusan lebih lanjut.

Ketentuan pengelolaan keputusan:

1. Keputusan yang telah disepakati menjadi acuan implementasi.  
2. Usulan tidak boleh dianggap sebagai keputusan final.  
3. Hal yang belum diputuskan tidak boleh ditetapkan secara sepihak dalam implementasi.  
4. Perubahan keputusan harus dicatat dan diperbarui pada dokumen terkait.  
5. Keputusan terbaru pemilik proyek menjadi acuan apabila terdapat pertentangan dengan dokumen lama.  
6. Keputusan lama yang digantikan tetap disimpan dalam Decision Log sebagai riwayat.

### **1.9 Documentation Structure**

Dokumentasi proyek dibagi menjadi beberapa dokumen utama dan dokumentasi per modul.

docs/

│

├── 00-general-overview.md

├── 01-database-and-relationships.md

├── 02-security-and-permissions.md

├── 03-global-ui-ux.md

├── 04-business-rules-and-workflows.md

├── 05-system-architecture.md

├── 06-integrations-and-third-party-services.md

├── 07-testing-and-quality-assurance.md

├── 08-deployment-and-maintenance.md

│

├── modules/

│   ├── 01-authentication-and-account.md

│   ├── 02-catalog-and-books.md

│   ├── 03-search-and-discovery.md

│   ├── 04-wishlist.md

│   ├── 05-cart.md

│   ├── 06-reservation.md

│   ├── 07-procurement-and-sourcing.md

│   ├── 08-inventory-and-stock.md

│   ├── 09-checkout-and-orders.md

│   ├── 10-payment.md

│   ├── 11-shipping-and-delivery.md

│   ├── 12-customer-account.md

│   ├── [13-admin-dashboard.md](http://13-admin-dashboard.md)

│   ├── 14-notification.md

│   ├── 15-finance-tax-and-zakat.md

│   ├── 16-pricing-and-promotion.md

│   └── 17-omnichannel-management.md

│

└── decisions/

&nbsp;&nbsp;&nbsp;&nbsp;├── README.md

&nbsp;&nbsp;&nbsp;&nbsp;└── decision-log.md

&nbsp;

#### **1.9.1 Fungsi Dokumen Utama**

| File | Isi Utama |
| :---- | :---- |
| `00-general-overview.md` | Tujuan proyek, ruang lingkup, teknologi, istilah, prinsip pembangunan, dan aturan dokumentasi. |
| `01-database-and-relationships.md` | Struktur tabel, kolom, tipe data, relasi, foreign key, indeks, dan aturan integritas data. |
| `02-security-and-permissions.md` | Authentication, authorization, role, permission, validasi, proteksi data, dan keamanan transaksi. |
| `03-global-ui-ux.md` | Design system, warna, tipografi, responsivitas, header, footer, navigasi, dan komponen global. |
| `04-business-rules-and-workflows.md` | Aturan bisnis toko, jenis produk, akad transaksi, kebijakan harga, reservasi, pengadaan, pembatalan, dan alur bisnis. |
| `05-system-architecture.md` | Struktur aplikasi, frontend, backend, API, service, middleware, dan pola komunikasi antarkomponen. |
| `06-integrations-and-third-party-services.md` | Payment gateway, ekspedisi, email, WhatsApp, dan layanan eksternal. |
| `07-testing-and-quality-assurance.md` | Unit test, integration test, end-to-end test, dan skenario pengujian. |
| `08-deployment-and-maintenance.md` | Hosting, environment, backup, logging, monitoring, dan pemeliharaan. |

#### **1.9.2 Fungsi Dokumentasi Modul**

Setiap dokumen di dalam folder `modules/` menjelaskan satu modul secara terperinci, termasuk:

* Tujuan dan ruang lingkup modul.  
* Business rules khusus modul.  
* User flow.  
* UI/UX, layout, dan komponen antarmuka.  
* Backend logic.  
* Interaksi dengan database.  
* API atau server actions.  
* Authorization dan permission.  
* Status dan transisi proses.  
* Validasi dan error handling.  
* Edge cases.  
* Acceptance criteria.

UI/UX yang bersifat global diatur dalam `03-global-ui-ux.md`, sedangkan detail UI/UX khusus suatu fitur diatur dalam dokumentasi modulnya.

#### **1.9.3 Fungsi Folder Decisions**

Folder `decisions/` digunakan untuk mencatat keputusan penting sepanjang pembangunan proyek.

`README.md` menjelaskan cara menggunakan dan memperbarui Decision Log.

`decision-log.md` menyimpan riwayat keputusan, alasan, status, dampak, dan dokumen terkait.

Dokumen-dokumen proyek tersebut merupakan satu kesatuan spesifikasi dan harus dijaga konsistensinya.

### **1.10 Catatan Keputusan dan Hal yang Perlu Dirinci**

Bagian ini merupakan daftar topik yang perlu ditindaklanjuti pada dokumen lain. Keberadaannya tidak berarti seluruh detail teknis dan bisnis sudah diputuskan.

1. Klasifikasi dan perlakuan setiap jenis preorder/reservasi.  
2. Perhitungan virtual stock dan batas maksimal reservasi.  
3. Pencatatan kuota atau alokasi stok pada masing-masing supplier.  
4. Mekanisme reservasi pelanggan dan masa berlaku reservasi.  
5. Proses pengadaan dari penerbit, supplier, maupun reseller lain.  
6. Proses penerimaan barang dan verifikasi barang di gudang.  
7. Mekanisme alokasi barang yang sudah diterima untuk pelanggan yang melakukan reservasi.  
8. Mekanisme pemindahan buku hasil reservasi ke keranjang checkout.  
9. Penanganan reservasi yang tidak dilanjutkan menjadi pembelian.  
10. Penanganan pengadaan yang gagal atau jumlah barang yang diperoleh lebih sedikit daripada jumlah reservasi.  
11. Mekanisme penggabungan buku ready stock dan buku hasil reservasi dalam satu checkout.  
12. Pencatatan kepemilikan, penguasaan, dan perpindahan barang dalam proses pengadaan.  
13. Penentuan status transaksi, pembayaran, persediaan, dan pengiriman.  
14. Detail implementasi akad dan kesesuaian proses bisnis dengan prinsip syariah.

Detail setiap topik akan dibahas dan ditetapkan pada dokumen Business Rules dan dokumentasi modul terkait.

### **1.11 Prinsip Acuan Muamalah untuk Alur Transaksi**

Sebagai prinsip desain sistem, transaksi jual beli final dengan pelanggan untuk produk yang belum tersedia dan belum dikuasai toko tidak dilakukan pada tahap reservasi.

Alur umumnya:

1. Pelanggan mengajukan reservasi.  
2. Toko melakukan pengadaan kepada pemasok.  
3. Barang diterima secara fisik di gudang toko dan berada dalam penguasaan toko.  
4. Barang dialokasikan untuk reservasi pelanggan.  
5. Pelanggan memperoleh pemberitahuan bahwa barang siap dibeli.  
6. Pelanggan melanjutkan ke checkout dan pembayaran.  
7. Transaksi jual beli final dicatat sebagai pesanan.

Ketentuan ini merupakan prinsip desain operasional yang akan dijabarkan lebih lanjut dalam dokumen `04-business-rules-and-workflows.md`. Implementasinya tetap harus memperhatikan keabsahan proses pembelian toko dari pemasok, kepemilikan, penguasaan barang, dan ketentuan akad yang digunakan.

&nbsp;

&nbsp;