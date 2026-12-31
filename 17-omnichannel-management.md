# **Omnichannel Management**

**Status Dokumen:** Draft Awal — Pengembangan Ditunda  
&nbsp;**Platform:** Admin Platform  
&nbsp;**Prioritas:** Pengembangan Lanjutan

## **1\. Tujuan Modul**

Modul Omnichannel Management bertujuan mengintegrasikan Jajan Buku Jogja dengan berbagai marketplace sehingga pengelolaan produk, stok, harga, pesanan, dan informasi pengiriman marketplace dapat dilakukan melalui satu pusat pengelolaan.

Website Jajan Buku Jogja menjadi sumber data utama (Single Source of Truth) untuk Product Master, SKU, dan inventory.

Modul ini dikembangkan agar Admin tidak perlu mengelola operasional setiap marketplace secara terpisah.

## **2\. Ruang Lingkup**

### **2.1 Marketplace yang Direncanakan**

Integrasi marketplace secara bertahap:

1. Blibli.  
2. Lazada.  
3. Shopee.  
4. Tokopedia.  
5. TikTok Shop.

Blibli dan Lazada telah memiliki akun Seller aktif, tetapi produk belum diunggah. Rencana awal adalah menerbitkan produk melalui Omnichannel Management setelah katalog website siap.

### **2.2 Fitur Utama**

* Marketplace Account Connection.  
* Product and SKU Mapping.  
* Product Publishing.  
* Product Data Synchronisation.  
* Stock Synchronisation.  
* Price Synchronisation.  
* Marketplace Order Synchronisation.  
* Marketplace Order Management.  
* Marketplace Shipping Integration.  
* Shipping Label and AWB Management.  
* Tracking Synchronisation.  
* Cancellation, Return, and Refund Synchronisation.  
* Marketplace Settlement and Reconciliation.  
* Synchronisation Monitoring and Error Handling.

## **3\. Business Rules**

### **3.1 Central Product and Inventory**

1. Website menjadi sumber data utama Product Master, SKU, dan inventory.  
2. Semua marketplace menggunakan inventory pusat Jajan Buku Jogja.  
3. Tidak ada kuota atau alokasi stok khusus untuk setiap marketplace.  
4. Semua kanal mengikuti ketersediaan stok yang sama.  
5. Penjualan dari salah satu kanal harus mengurangi ketersediaan inventory pusat dan memicu sinkronisasi ke kanal lainnya.  
6. Stok dari supplier atau penerbit tidak boleh dianggap sebagai stok siap jual milik toko.

### **3.2 Product and SKU Mapping**

1. Product Mapping menggunakan SKU internal Jajan Buku Jogja sebagai identitas utama.  
2. Satu SKU internal dapat dipetakan ke produk atau variasi yang sesuai di beberapa marketplace.  
3. Setiap marketplace dapat memiliki kode SKU sendiri.  
4. Sistem harus menyimpan identitas produk dan variasi marketplace untuk kebutuhan sinkronisasi.  
5. SKU internal menjadi referensi utama untuk perubahan harga, stok, dan transaksi.  
6. Pemetaan harus divalidasi untuk mencegah satu SKU marketplace terhubung secara tidak sengaja ke beberapa SKU internal.

### **3.3 Product Publishing**

1. Produk diterbitkan ke marketplace berdasarkan data katalog website.  
2. Admin dapat memilih produk dan SKU yang akan diterbitkan.  
3. Sistem perlu menyesuaikan data produk dengan persyaratan setiap marketplace.  
4. Produk yang belum memenuhi persyaratan marketplace tidak boleh diterbitkan.  
5. Kegagalan penerbitan harus dicatat dan dapat diperbaiki tanpa mengubah data utama katalog.

### **3.4 Stock Synchronisation**

1. Inventory pusat menjadi sumber kebenaran jumlah stok.  
2. Perubahan stok akibat transaksi dari kanal mana pun harus disinkronkan ke kanal lainnya.  
3. Sistem harus mengantisipasi keterlambatan API dan risiko overselling.  
4. Sistem memerlukan mekanisme antrean sinkronisasi, pengamanan stok, retry, dan rekonsiliasi.  
5. Kegagalan sinkronisasi tidak boleh menyebabkan perubahan stok pusat hilang atau tercatat ganda.

### **3.5 Price Synchronisation**

1. Harga marketplace menggunakan data harga Marketplace yang dikelola pada Pricing & Promotions.  
2. Harga Web dan Marketplace tetap dibedakan.  
3. Sistem mengirimkan harga sesuai konfigurasi kanal.  
4. Promosi yang dikelola langsung di marketplace perlu dibedakan dari campaign website.  
5. Perubahan harga dan hasil sinkronisasi harus memiliki riwayat.

### **3.6 Order Management**

1. Pesanan marketplace disinkronkan ke Admin Platform.  
2. Setiap pesanan menyimpan informasi kanal asal dan nomor pesanan asli marketplace.  
3. Setiap pesanan marketplace harus terhubung dengan SKU internal yang sesuai.  
4. Status marketplace diterjemahkan ke status internal melalui pemetaan status.  
5. Pesanan marketplace tetap mengikuti ketentuan pembayaran, pembatalan, retur, dan refund dari marketplace terkait.  
6. Sistem tidak boleh menganggap pesanan dibayar marketplace sebagai dana yang sudah diterima toko.  
7. Transaksi marketplace harus dapat dibedakan dari transaksi website dan penjualan offline.

### **3.7 Shipping Management**

1. Pengiriman pesanan website dan marketplace dikelola melalui jalur yang terpisah.  
2. Pengiriman website tetap menggunakan Modul Shipping & Delivery.  
3. Pengiriman marketplace mengikuti ketentuan, pilihan kurir, dan layanan pengiriman marketplace.  
4. AWB/resi dan shipping label marketplace diperoleh melalui API marketplace atau fasilitas logistik yang diizinkan.  
5. Sistem mendukung penyimpanan nomor AWB, pengunduhan label, cetak label, dan sinkronisasi status pengiriman.  
6. Cetak ulang label tidak boleh otomatis membuat pengiriman atau AWB baru.  
7. Penjualan offline yang diinput Admin tidak memerlukan proses pengiriman.

### **3.8 Offline Sales**

1. Penjualan offline tetap dicatat melalui fitur Input Penjualan Offline pada Admin Platform.  
2. Penjualan offline bukan akun marketplace dan tidak memerlukan Product Mapping eksternal.  
3. Transaksi offline menggunakan SKU dan inventory pusat.  
4. Perubahan stok akibat penjualan offline harus memicu sinkronisasi ke marketplace.

## **4\. User Flow**

### **4.1 Menghubungkan Marketplace**

1. Admin membuka halaman Omnichannel Management.  
2. Admin memilih marketplace.  
3. Admin menghubungkan akun Seller melalui mekanisme otorisasi resmi.  
4. Sistem menyimpan informasi koneksi dan status akun.  
5. Sistem menguji koneksi API.

### **4.2 Menerbitkan Produk**

1. Admin memilih produk dan SKU dari katalog website.  
2. Sistem memeriksa kelengkapan data produk.  
3. Sistem menampilkan data yang perlu disesuaikan dengan marketplace.  
4. Admin melengkapi atau mengonfirmasi data.  
5. Sistem mengirimkan data produk ke marketplace.  
6. Sistem menyimpan ID produk dan variasi marketplace.  
7. Sistem menampilkan status penerbitan.

### **4.3 Menerima Pesanan Marketplace**

1. Sistem menerima pesanan melalui API atau webhook.  
2. Sistem memvalidasi identitas pesanan dan SKU.  
3. Sistem memeriksa serta mengamankan ketersediaan stok pusat.  
4. Sistem mencatat pesanan dan item pesanan.  
5. Sistem memproses perubahan ketersediaan stok.  
6. Sistem mengirimkan pembaruan stok ke kanal lainnya.  
7. Admin memproses pesanan sesuai prosedur marketplace.

### **4.4 Memproses Pengiriman Marketplace**

1. Admin membuka pesanan yang siap dikirim.  
2. Sistem mengambil informasi pengiriman dari marketplace.  
3. Sistem menjalankan proses fulfillment sesuai ketentuan kanal.  
4. Sistem mengambil AWB dan shipping label.  
5. Admin mencetak label dan menyiapkan paket.  
6. Sistem menyimpan informasi pengiriman.  
7. Status pengiriman disinkronkan kembali ke marketplace.

## **5\. UI/UX**

### **5.1 Halaman**

Rencana halaman Admin:

* Omnichannel Dashboard.  
* Marketplace Accounts.  
* Product Mapping.  
* Product Publishing.  
* Stock Synchronisation.  
* Price Synchronisation.  
* Marketplace Orders.  
* Marketplace Shipping.  
* Synchronisation Logs.  
* Marketplace Settlement.

### **5.2 Layout**

Dashboard menampilkan ringkasan koneksi marketplace, jumlah produk terhubung, pesanan baru, status sinkronisasi stok, pesanan siap dikirim, dan kegagalan integrasi.

### **5.3 Komponen**

* Marketplace account cards.  
* Product mapping table.  
* Product publishing form.  
* Channel order table.  
* Shipping label preview.  
* Synchronisation status indicators.  
* Error and retry controls.

### **5.4 Interaksi**

Admin dapat menghubungkan akun, melakukan pemetaan SKU, menerbitkan produk, menjalankan sinkronisasi ulang, memproses pesanan, dan mencetak label.

### **5.5 Responsive Behavior**

Halaman Admin dioptimalkan untuk desktop karena sebagian besar pekerjaan pengelolaan produk, pemetaan SKU, dan pemrosesan pesanan memerlukan tabel dan informasi yang cukup luas.

## **6\. Backend Logic**

### **6.1 Proses**

Sistem menggunakan konektor terpisah untuk setiap marketplace.

Setiap konektor bertanggung jawab menangani autentikasi, pengiriman dan penerimaan data, pemetaan status, serta penanganan respons API sesuai dokumentasi marketplace.

Omnichannel Integration Layer menghubungkan konektor tersebut dengan modul bisnis internal.

### **6.2 Validasi**

* Validasi koneksi akun marketplace.  
* Validasi Product Mapping.  
* Validasi kelengkapan produk sebelum publishing.  
* Validasi SKU dan kuantitas pesanan.  
* Validasi perubahan stok.  
* Validasi status pesanan dan pengiriman.  
* Validasi respons API.

### **6.3 Status dan Transisi**

Status internal perlu diseragamkan untuk kebutuhan pengelolaan, kemudian dipetakan ke status resmi masing-masing marketplace.

Status sinkronisasi yang direncanakan:

* Pending.  
* Processing.  
* Success.  
* Failed.  
* Retry Scheduled.

### **6.4 Error Handling**

1. Semua request dan respons penting dicatat.  
2. Kegagalan sinkronisasi dapat dicoba ulang.  
3. Sistem harus mencegah pemrosesan pesanan yang sama lebih dari satu kali.  
4. Perubahan stok harus menggunakan mekanisme transaksi yang aman.  
5. Sistem menyediakan rekonsiliasi untuk mendeteksi perbedaan data pusat dan marketplace.  
6. Kegagalan API marketplace tidak boleh merusak data transaksi internal.

## **7\. Database Interaction**

Rancangan awal tabel tambahan:

| Tabel | Fungsi |
| :---- | :---- |
| `sales_channels` | Master kanal penjualan |
| `channel_accounts` | Akun Seller yang terhubung |
| `channel_credentials` | Informasi kredensial dan token yang disimpan secara aman |
| `channel_products` | Pemetaan produk marketplace |
| `channel_product_variants` | Pemetaan variasi/SKU marketplace |
| `channel_sync_jobs` | Antrean pekerjaan sinkronisasi |
| `channel_sync_logs` | Riwayat proses dan kesalahan sinkronisasi |
| `channel_orders` | Data pesanan marketplace |
| `channel_order_items` | Item pesanan marketplace |
| `channel_order_status_mappings` | Pemetaan status internal dan eksternal |
| `channel_shipments` | Referensi pengiriman marketplace |
| `shipping_labels` | Referensi dan metadata label pengiriman |
| `channel_settlements` | Data pencairan marketplace |
| `channel_settlement_items` | Rincian transaksi pencairan |

Tabel tersebut masih berupa rancangan awal dan perlu diselaraskan dengan database utama.

Modul ini menggunakan tabel `products`, `skus`, `inventory_stocks`, dan data transaksi internal yang sudah ada. Tidak membuat inventory terpisah untuk marketplace.

## **8\. Authorization**

Akses diatur melalui RBAC Admin Platform.

Rencana pembagian izin:

* View Omnichannel.  
* Manage Marketplace Accounts.  
* Manage Product Mapping.  
* Publish Products.  
* Manage Synchronisation.  
* Manage Marketplace Orders.  
* Manage Marketplace Shipping.  
* View Settlement.  
* Manage Settlement Reconciliation.

Hak akses final mengikuti kebutuhan operasional dan struktur Role & Permission.

## **9\. API / Server Actions**

Setiap marketplace memiliki konektor API sendiri.

Integrasi direncanakan menggunakan API resmi dan mekanisme otorisasi yang disediakan masing-masing marketplace.

Komponen API internal yang direncanakan:

* Channel Account Connection.  
* Product Publishing.  
* Product Mapping.  
* Stock Synchronisation.  
* Price Synchronisation.  
* Order Import.  
* Order Status Synchronisation.  
* Shipping Fulfilment.  
* Shipping Label Retrieval.  
* Tracking Synchronisation.  
* Settlement Import.

Tidak mengasumsikan semua marketplace memiliki endpoint atau kemampuan yang sama.

## **10\. Notification**

Notifikasi Admin direncanakan untuk:

* Koneksi marketplace terputus atau kedaluwarsa.  
* Pesanan marketplace baru.  
* Kegagalan sinkronisasi stok.  
* Kegagalan sinkronisasi harga.  
* Kegagalan penerbitan produk.  
* Pesanan gagal dipetakan ke SKU internal.  
* Pengiriman gagal dibuat.  
* Label pengiriman belum tersedia.  
* Rekonsiliasi menemukan perbedaan data.

Notifikasi mengikuti Modul Notification.

## **11\. Edge Cases**

Kasus yang perlu ditangani:

1. SKU marketplace belum dipetakan.  
2. Produk marketplace dihapus atau dinonaktifkan.  
3. Perubahan variasi produk di marketplace.  
4. Pesanan masuk hampir bersamaan dari beberapa kanal.  
5. Stok pusat tidak mencukupi.  
6. API marketplace mengalami gangguan.  
7. Token akses kedaluwarsa.  
8. Webhook diterima lebih dari sekali.  
9. Status pesanan marketplace berubah setelah disinkronkan.  
10. Pesanan dibatalkan setelah stok diamankan.  
11. Label pengiriman gagal dibuat.  
12. AWB berubah atau pengiriman dibatalkan.  
13. Jumlah pencairan berbeda dari nilai transaksi.  
14. Retur diterima tetapi barang belum diperiksa kondisinya.  
15. Sinkronisasi stok terlambat sehingga marketplace masih menampilkan stok lama.

## **12\. Acceptance Criteria**

Kriteria penerimaan akan ditentukan ketika modul masuk tahap implementasi.

Secara umum, sistem nantinya harus dapat:

* Menghubungkan akun marketplace.  
* Memetakan SKU marketplace ke SKU internal.  
* Menerbitkan produk dari katalog pusat.  
* Menyinkronkan stok dan harga.  
* Mengimpor pesanan tanpa duplikasi.  
* Mengamankan stok pusat dari penjualan ganda.  
* Mengelola pengiriman dan label sesuai prosedur marketplace.  
* Menyinkronkan status pengiriman.  
* Mencatat settlement.  
* Menangani kegagalan sinkronisasi dan rekonsiliasi.

## **13\. Open Questions**

1. Apakah semua marketplace menyediakan akses API untuk akun Seller Jajan Buku Jogja?  
2. Apakah setiap marketplace menyediakan sandbox atau testing environment?  
3. Bagaimana persyaratan persetujuan akses API untuk masing-masing marketplace?  
4. Bagaimana mekanisme pengamanan stok saat pesanan marketplace masuk tetapi statusnya belum final?  
5. Apakah stok marketplace perlu memiliki safety buffer teknis tanpa membentuk kuota per kanal?  
6. Bagaimana aturan harga dan promosi yang dikelola langsung di marketplace?  
7. Bagaimana sinkronisasi pembatalan, retur, dan refund?  
8. Bagaimana pencatatan settlement, komisi, dan biaya marketplace?  
9. Bagaimana pengelolaan label massal dan printer thermal?  
10. Apakah diperlukan layanan pihak ketiga untuk membantu integrasi marketplace atau seluruh konektor akan dibangun langsung?  
11. Bagaimana strategi rekonsiliasi berkala antara inventory pusat dan stok yang ditampilkan marketplace?  
12. Marketplace mana yang menjadi pilot pertama setelah katalog website siap?

---

## **Catatan Keputusan dan Prioritas**

### **Disepakati**

* Omnichannel Management merupakan modul tersendiri di Admin Platform.  
* Website menjadi sumber data utama produk dan inventory.  
* Product Mapping berpusat pada SKU internal.  
* Semua marketplace mengikuti stok pusat tanpa kuota per kanal.  
* Penjualan offline dicatat melalui Admin Platform dan bukan kanal marketplace eksternal.  
* Pengiriman website dan marketplace menggunakan jalur integrasi terpisah.  
* Akun Blibli dan Lazada sudah aktif, tetapi produk belum diunggah.  
* Produk marketplace direncanakan diterbitkan melalui Omnichannel setelah katalog website siap.

### **Usulan**

* Blibli menjadi kandidat pilot integrasi pertama.  
* Lazada menjadi kandidat integrasi berikutnya.  
* Menggunakan konektor API terpisah untuk setiap marketplace.  
* Menggunakan antrean, retry, dan rekonsiliasi untuk menjaga konsistensi data.

### **Belum Diputuskan**

* Detail teknis sinkronisasi stok dan waktu pengamanan stok.  
* Safety buffer teknis.  
* Pilihan konektor marketplace dan layanan pihak ketiga.  
* Detail database final.  
* Detail settlement dan rekonsiliasi.  
* Urutan final integrasi seluruh marketplace.

### **Prioritas Pengembangan Saat Ini**

**Omnichannel Management belum masuk tahap implementasi.**

Prioritas saat ini adalah menyelesaikan katalog website, memastikan Product Master dan SKU lengkap, serta menguji kesiapan katalog dan inventory.

Dokumen ini menjadi catatan kebutuhan pengembangan berikutnya dan harus diperbarui berdasarkan keputusan terbaru sebelum implementasi dimulai.

&nbsp;