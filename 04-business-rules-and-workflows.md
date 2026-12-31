# **Business Rules and Workflows**

**Status:** Draft — perlu ditinjau  
&nbsp;**Tanggal:** 19 Desember 2026

## **1\. General Business Rules**

Dokumen ini menjelaskan aturan bisnis utama yang berlaku pada platform e-commerce toko buku Jajan Buku Jogja.

Aturan ini menjadi acuan bagi frontend, backend, database, dan seluruh proses operasional.

Seluruh implementasi sistem harus mengikuti aturan bisnis yang ditetapkan dalam dokumen ini. Detail teknis implementasi dapat disesuaikan selama tidak mengubah atau bertentangan dengan aturan bisnis yang telah disepakati.

## **2\. Customer Types**

Sistem mengenal beberapa jenis pengguna:

### **2.1 Customer**

Pelanggan umum yang dapat melakukan pembelian melalui website.

### **2.2 Member**

Customer yang memiliki akun terdaftar.

Tidak ada diskon khusus hanya karena status Member.

### **2.3 Reseller**

Customer yang mendapatkan akses tambahan untuk mengunduh katalog PDF tanpa harga.

Ketentuan:

* Tidak ada minimum pembelian khusus.  
* Tidak ada harga reseller khusus yang telah disepakati.  
* Menggunakan mekanisme quantity discount yang sama dengan pelanggan biasa.  
* Tidak memiliki menu operasional dropship khusus.

### **2.4 Admin**

Pengguna internal yang memiliki hak akses sesuai role dan permission.

### **2.5 Owner**

Pemilik sistem dengan akses penuh, termasuk pengaturan sistem, manajemen pengguna, laporan, dan pengawasan aktivitas.

## **3\. Account and Authentication**

### **3.1 Registration**

Customer dapat membuat akun melalui email dan password atau nomor telepon dan password.

Google Sign-In juga disediakan.

Ketentuan:

* Akun customer langsung aktif setelah registrasi.  
* Verifikasi email atau nomor telepon tidak diwajibkan untuk mulai berbelanja.  
* OTP berbayar tidak digunakan pada tahap awal.

### **3.2 Authentication**

* Customer dan admin memiliki area login dan sesi autentikasi yang terpisah.  
* Password harus disimpan menggunakan secure password hashing.  
* Seluruh komunikasi autentikasi wajib menggunakan HTTPS.  
* Sistem harus menerapkan proteksi terhadap brute-force login.  
* Backend wajib memvalidasi identitas dan permission setiap permintaan yang membutuhkan autentikasi.

### **3.3 Google Authentication**

Google Sign-In digunakan untuk autentikasi customer.

Integrasi Google Calendar untuk preorder merupakan kebutuhan terpisah dan tidak otomatis mengaktifkan akses Calendar hanya karena customer menggunakan Google Sign-In.

## **4\. Order Types**

Sistem membedakan dua jenis pemenuhan utama:

* Ready Stock.  
* Preorder.

Kedua jenis tersebut memiliki mekanisme pengadaan, penetapan harga, dan pemenuhan yang berbeda.

### **4.1 Ready Stock**

Ready Stock hanya berasal dari stok fisik milik toko yang berada di satu gudang internal.

Ketentuan:

* Produk harus sudah tersedia dan berada dalam penguasaan toko.  
* Ketersediaan publisher bukan sumber Ready Stock.  
* Produk yang stoknya habis tidak dapat langsung dibeli melalui checkout website.  
* Customer yang menginginkan produk habis stok diarahkan untuk menghubungi admin.  
* Pengadaan produk habis stok ditangani secara manual oleh admin melalui WhatsApp.  
* Mekanisme pembelian tersebut dijelaskan melalui FAQ.  
* Pembayaran Ready Stock dilakukan penuh melalui checkout.  
* Ready Stock hanya dipenuhi dari gudang internal toko.

### **4.2 Preorder**

Preorder merupakan mekanisme pemesanan buku yang belum tersedia di gudang toko dan perlu diadakan melalui supplier.

Event Preorder digunakan untuk:

* Mengunci harga berdasarkan fase Preorder.  
* Mencatat dan mereservasi kuantitas pesanan customer.  
* Menjadi dasar toko melakukan pengadaan buku kepada supplier.

Fase harga Preorder:

* Super Early Bird.  
* Early Bird.  
* Reguler.

Setiap event Preorder dapat memiliki quantity discount atau diskon tier berdasarkan jumlah pesanan dalam event tersebut.

Ketentuan:

* Harga Preorder mengikuti fase harga yang berlaku ketika customer melakukan pemesanan.  
* Harga dan kuantitas pesanan dicatat sebagai komitmen Preorder.  
* Quantity discount dihitung berdasarkan ketentuan dan kuantitas dalam event yang sama.  
* Kuantitas dari event Preorder berbeda tidak digabungkan untuk perhitungan quantity discount.  
* Preorder bukan transaksi jual beli final.  
* Akad jual beli final dilakukan setelah buku tersedia dan berada dalam penguasaan toko.  
* Tidak ada sistem DP dan pelunasan sebagai mekanisme pembayaran Preorder.

Setelah buku tiba di gudang toko dan siap dibeli:

* Customer menerima informasi bahwa buku telah tersedia.  
* Buku masuk ke daftar Preorder yang siap dibeli.  
* Customer dapat memasukkan buku tersebut ke keranjang pembelian.  
* Buku dapat digabung dengan Ready Stock atau buku Preorder lain yang sudah siap dibeli dalam satu checkout.

## **5\. Checkout Rules**

### **5.1 Order Composition**

Sistem membedakan keranjang Preorder dan keranjang pembelian.

Keranjang Preorder berisi buku yang masih dalam proses pemesanan kepada supplier.

Keranjang pembelian berisi:

* Ready Stock.  
* Buku Preorder yang sudah tiba di gudang toko dan dinyatakan siap dibeli.

Ketentuan:

* Buku Preorder yang belum tersedia tidak dapat dimasukkan ke checkout pembelian.  
* Ready Stock dapat digabung dengan buku Preorder yang sudah siap dibeli.  
* Beberapa buku dari event Preorder berbeda dapat digabung jika semuanya sudah siap dibeli.  
* Customer dapat melakukan satu checkout untuk menggabungkan item yang sudah memenuhi syarat pembelian.  
* Satu checkout menggunakan satu gudang internal dan satu pengiriman.  
* Penggabungan item dalam checkout tidak mengubah riwayat Preorder, harga yang sudah dikunci, maupun diskon yang telah diperoleh sebelumnya.

### **5.2 Single Warehouse Fulfilment**

Toko hanya memiliki satu gudang internal.

Ketentuan:

* Seluruh Ready Stock dipenuhi dari gudang internal tersebut.  
* Buku Preorder yang telah diterima juga masuk ke gudang internal yang sama.  
* Customer tidak dapat memilih sumber pemenuhan.  
* Tidak ada pemisahan shipment berdasarkan beberapa gudang.  
* Satu checkout diproses sebagai satu pengiriman.  
* Biaya pengiriman dihitung berdasarkan keseluruhan barang dalam checkout.

### **5.3 Product Availability**

Customer tidak dapat memilih sumber pemenuhan untuk setiap SKU.

Sistem menampilkan status ketersediaan produk:

* Tersedia.  
* Tidak tersedia.

Jumlah stok sebenarnya tidak ditampilkan kepada customer.

Produk Ready Stock yang habis tidak menyediakan checkout langsung melalui website. Customer diarahkan untuk menghubungi admin melalui WhatsApp.

Informasi mengenai mekanisme pembelian produk yang habis stok dijelaskan dalam FAQ.

## **6\. Payment Rules**

### **6.1 Ready Stock Payment**

* Pembayaran Ready Stock dilakukan penuh saat checkout.  
* Tidak ada mekanisme DP.  
* Stok fisik direservasi saat checkout.  
* Pembayaran harus diselesaikan sesuai batas waktu order.  
* Jika pembayaran tidak diselesaikan sampai batas waktu, order kedaluwarsa dan reservasi stok dilepaskan.

### **6.2 Preorder Payment**

Tidak ada sistem DP atau pelunasan untuk Preorder.

Customer diperbolehkan menitipkan pembayaran sebelum buku tersedia di gudang toko.

Ketentuan:

* Pembayaran titipan bersifat pencatatan dana yang diterima toko.  
* Pembayaran titipan tidak dianggap sebagai transaksi jual beli final.  
* Sistem tidak menyediakan jadwal DP dan pelunasan.  
* Sistem tidak menerapkan konsekuensi otomatis berdasarkan keterlambatan pembayaran titipan.  
* Penanganan pembayaran titipan dan tindak lanjutnya dilakukan secara manual pada tahap awal.  
* Akad jual beli final tetap dilakukan setelah buku tersedia dan berada dalam penguasaan toko.

### **6.3 Payment Status and Verification**

Sistem harus dapat membedakan kondisi pembayaran berikut:

* Belum Dibayar.  
* Pembayaran Sebagian.  
* Lunas.  
* Lebihan.

Keterangan:

* **Belum Dibayar:** belum ada pembayaran yang diterima atau dicatat.  
* **Pembayaran Sebagian:** jumlah pembayaran yang diterima masih lebih kecil daripada jumlah yang harus dibayar.  
* **Lunas:** jumlah pembayaran yang diterima sesuai dengan jumlah yang harus dibayar.  
* **Lebihan:** jumlah pembayaran yang diterima melebihi jumlah yang harus dibayar.

Status pembayaran digunakan untuk menggambarkan kondisi pembayaran yang tercatat, bukan untuk menentukan sendiri konsekuensi bisnis atas pembayaran titipan.

Pembayaran sebagian dan lebihan dapat terjadi karena pembayaran titipan, pembayaran yang kurang, atau kesalahan transfer.

Admin Invoice & Payment bertanggung jawab atas:

* Pemeriksaan pembayaran.  
* Verifikasi pembayaran.  
* Pencatatan pembayaran sebagian.  
* Konfirmasi pelunasan.  
* Pencatatan kelebihan pembayaran.  
* Penanganan tindak lanjut pembayaran titipan.  
* Pemrosesan refund.

Admin Warehouse dapat melihat informasi pembayaran yang diperlukan untuk operasional, tetapi tidak dapat melakukan verifikasi pembayaran.

## **7\. Order Cancellation Rules**

### **7.1 Unpaid Orders**

Customer dapat membatalkan pesanan yang belum dibayar.

Ketentuan:

* Pesanan yang melewati batas pembayaran akan kedaluwarsa.  
* Reservasi stok fisik dilepaskan.  
* Stok fisik tidak boleh tetap terblokir setelah order kedaluwarsa atau dibatalkan.  
* Tidak ada mekanisme pengembalian ketersediaan publisher karena publisher bukan sumber stok Ready Stock di website.

Untuk Preorder yang belum memiliki pembayaran titipan, customer dapat membatalkan pemesanannya sebelum pembayaran.

### **7.2 Paid Orders**

* Customer tidak memiliki menu pembatalan mandiri setelah pembayaran.  
* Customer harus menghubungi admin apabila memiliki permintaan pembatalan.  
* Pembatalan setelah pembayaran hanya dapat diproses oleh admin.  
* Admin memiliki kewenangan untuk membatalkan pesanan kapan saja, termasuk pesanan yang sudah dibayar.  
* Pembatalan oleh admin harus dikomunikasikan kepada customer.  
* Jika pembatalan berdampak pada pembayaran yang sudah diterima, penanganannya mengikuti Refund Rules.  
* Seluruh pembatalan harus memiliki catatan alasan dan riwayat tindakan.

### **7.3 Partial Cancellation**

Admin dapat memproses pembatalan sebagian apabila hanya sebagian item yang perlu dibatalkan.

Ketentuan:

* Item yang masih dapat dipenuhi tetap dapat diproses.  
* Item yang dibatalkan dikeluarkan dari pemenuhan pesanan.  
* Nilai refund dihitung berdasarkan nilai item yang dibatalkan dan penyesuaian biaya lain yang relevan.  
* Penyesuaian quantity discount Ready Stock mengikuti aturan pembatalan pada Bagian 11\.  
* Diskon tier Preorder yang sudah ditetapkan pada event Preorder tidak dihitung ulang saat checkout pembelian setelah buku tiba.  
* Riwayat pembatalan sebagian harus tetap dapat ditelusuri.

### **7.4 Customer-Initiated Cancellation**

Customer hanya dapat membatalkan pesanan secara mandiri sebelum pembayaran.

Jika customer mengajukan pembatalan setelah pembayaran:

* Customer harus menghubungi admin.  
* Permintaan ditangani secara manual.  
* Admin memutuskan dan memproses pembatalan sesuai kewenangannya.  
* Jika disetujui dan pembayaran telah diterima, pengembalian dana mengikuti Refund Rules.

## **8\. Replacement Fulfilment Source**

Penggantian sumber pengadaan atau pemenuhan ditangani oleh admin.

Jika supplier tidak dapat menyediakan produk Preorder:

* Admin dapat mencari supplier alternatif.  
* SKU dan jumlah produk pengganti harus sama dengan pesanan yang telah disepakati.  
* Admin mengomunikasikan perubahan kepada customer melalui WhatsApp.  
* Perubahan yang memengaruhi harga, spesifikasi, atau ketentuan pesanan harus memperoleh persetujuan customer.  
* Jika biaya pengadaan bertambah, penanganannya dikomunikasikan kepada customer sebelum perubahan dilanjutkan.  
* Jika biaya pengadaan berkurang, selisih dicatat dan ditangani secara manual.  
* Jika pengadaan alternatif tidak dapat dilakukan, admin dapat memproses pembatalan sesuai Order Cancellation Rules dan Refund Rules.

Penggantian supplier merupakan proses operasional admin dan bukan fitur pemilihan sumber pemenuhan oleh customer.

## **9\. Refund Rules**

### **9.1 Refund Approval**

Admin Invoice & Payment memiliki wewenang untuk menyetujui dan memproses refund tanpa persetujuan Owner.

Seluruh proses refund harus memiliki catatan transaksi dan alasan yang dapat ditelusuri.

### **9.2 Refund Method**

* Refund dilakukan melalui transfer bank manual.  
* Refund harus dibayarkan dalam satu kali transfer untuk setiap penyelesaian refund.  
* Beberapa refund dapat digabung dalam satu transfer jika berasal dari beberapa item pembatalan.  
* Rincian refund per item tetap harus dicatat.  
* Kelebihan pembayaran ditangani melalui proses manual.  
* Pengembalian pembayaran titipan Preorder yang dibatalkan dilakukan melalui mekanisme refund manual.

### **9.3 Refund Account Details**

Admin memperoleh informasi rekening customer melalui komunikasi langsung.

Informasi yang diperlukan:

* Nama pemilik rekening.  
* Nama bank.  
* Nomor rekening.

### **9.4 Refund Deadline**

Customer diberikan waktu 30 hari untuk memberikan informasi rekening.

Ketentuan:

* Perhitungan dimulai sejak customer menerima pesan WhatsApp berisi permintaan informasi rekening atau instruksi refund.  
* Tidak ada perpanjangan otomatis.

### **9.5 Unclaimed Refund**

Jika customer tidak memberikan informasi rekening dalam 30 hari:

* Dana direncanakan untuk disalurkan ke lembaga atau kanal amal yang telah disetujui Owner.  
* Pelaksanaan donasi dilakukan secara manual.  
* Owner menyetujui daftar lembaga atau kanal yang dapat menerima donasi.  
* Sistem tidak perlu mengelola daftar lembaga donasi.  
* Sistem mencatat nama lembaga, jumlah dana, tanggal, dan admin yang memproses.  
* Bukti donasi tidak diwajibkan dalam sistem.  
* Customer diberi notifikasi setelah donasi dilakukan.

**Legal review required:** Kebijakan pengalihan dana refund yang tidak diklaim menjadi donasi harus diperiksa terlebih dahulu berdasarkan ketentuan hukum yang berlaku sebelum diterapkan.

### **9.6 Refund Notification**

Customer menerima notifikasi melalui:

* WhatsApp secara manual.  
* Website inbox notification.

Bukti transfer refund dikirimkan melalui WhatsApp.

Upload bukti transfer ke dashboard tidak diwajibkan.

## **10\. Stock Reservation and Expiration**

### **10.1 Physical Stock**

* Stok fisik direservasi saat checkout.  
* Masa reservasi default adalah 24 jam.  
* Jika pembayaran tidak selesai sampai batas waktu, reservasi dilepaskan.  
* Jumlah stok fisik baru dikurangi ketika barang benar-benar dikeluarkan untuk pemenuhan pesanan.  
* Pembatalan order yang belum dibayar harus melepaskan reservasi stok.  
* Seluruh pergerakan dan penyesuaian stok harus tercatat dalam stock ledger.

### **10.2 Preorder Stock Reservation and Procurement**

Preorder digunakan untuk merencanakan dan mereservasi kuantitas buku kepada supplier.

Ketentuan:

* Kuantitas Preorder customer dicatat berdasarkan event.  
* Toko menggunakan data pesanan Preorder sebagai dasar pengadaan kepada supplier.  
* Kuantitas yang dipesan kepada supplier harus dapat dibandingkan dengan total kebutuhan Preorder.  
* Penerimaan buku dicatat berdasarkan jumlah aktual yang diterima.  
* Buku yang belum diterima tidak boleh dianggap sebagai stok fisik toko.  
* Buku yang sudah diterima masuk ke stok fisik gudang toko.  
* Buku baru dapat dinyatakan siap dibeli setelah proses penerimaan dan pemeriksaan selesai.  
* Jika jumlah yang diterima tidak sesuai kebutuhan, admin menangani kekurangan atau kelebihan secara operasional dan mengomunikasikannya kepada customer yang terdampak.

Tidak ada pengurangan atau pengembalian ketersediaan publisher secara otomatis di storefront.

## **11\. Pricing and Discount Rules**

Harga transaksi disimpan sebagai snapshot pada transaksi terkait.

Perubahan harga produk setelah transaksi dibuat tidak mengubah harga transaksi sebelumnya.

Diskon promo dan quantity discount merupakan dua mekanisme berbeda.

### **11.1 Ready Stock Pricing**

* Harga Ready Stock mengikuti harga yang berlaku saat checkout.  
* Quantity discount Ready Stock dihitung berdasarkan kuantitas pembelian yang memenuhi ketentuan.  
* Quantity discount dapat menggabungkan beberapa judul atau SKU apabila termasuk dalam kelompok diskon yang sama.  
* Perhitungan tidak menggunakan konsep pengelompokan berdasarkan banyak gudang karena toko hanya memiliki satu gudang internal.

### **11.2 Preorder Pricing**

Harga Preorder mengikuti fase harga event:

* Super Early Bird.  
* Early Bird.  
* Reguler.

Harga yang berlaku saat customer melakukan Preorder dicatat dan dikunci untuk pesanan tersebut.

Setiap event Preorder dapat memiliki quantity discount atau diskon tier tersendiri.

Ketentuan:

* Quantity discount dihitung berdasarkan jumlah pesanan dalam event yang sama.  
* Kuantitas dari event Preorder berbeda tidak digabungkan.  
* Diskon tier Preorder merupakan bagian dari mekanisme harga event.  
* Harga dan diskon yang diperoleh customer disimpan sebagai snapshot pada pesanan Preorder.

### **11.3 Preorder Items at Purchase Checkout**

Buku Preorder yang sudah tiba dan siap dibeli dapat dimasukkan ke keranjang pembelian.

Ketentuan:

* Harga Preorder yang sudah dikunci tetap digunakan.  
* Quantity discount Preorder tidak dihitung ulang saat checkout pembelian.  
* Buku yang sudah mendapatkan diskon tier dalam event Preorder tidak mendapatkan quantity discount tambahan saat checkout setelah tiba.  
* Buku Preorder dapat digabung dengan Ready Stock dalam satu checkout.  
* Quantity discount Ready Stock hanya dihitung untuk item Ready Stock yang memenuhi ketentuannya.  
* Kuantitas buku Preorder tidak dimasukkan dalam perhitungan quantity discount Ready Stock.

Detail harga dan promosi dijelaskan dalam `03-pricing-and-promotions.md`.

## **12\. User Roles and Permissions**

### **12.1 Owner**

Memiliki akses penuh terhadap:

* Semua modul.  
* Pengaturan sistem.  
* Role dan permission.  
* User management.  
* Reports.  
* Activity logs.  
* Audit dan pengawasan.

### **12.2 Admin Invoice & Payment**

Bertanggung jawab atas:

* Invoice.  
* Pembayaran.  
* Verifikasi pembayaran.  
* Pencatatan pembayaran sebagian, lunas, dan lebihan.  
* Penanganan pembayaran titipan.  
* Refund.  
* Informasi order dan pengiriman yang diperlukan untuk administrasi.

Tidak bertanggung jawab atas perubahan operasional shipment.

### **12.3 Admin Warehouse**

Bertanggung jawab atas:

* Penerimaan barang.  
* Pengelolaan stok.  
* Mutasi stok.  
* Pengelolaan satu gudang internal toko.  
* Koordinasi pengadaan dengan supplier.  
* Pemenuhan pesanan.  
* Pemilihan kurir dan layanan.  
* Nomor resi.  
* Status pengiriman.  
* Stock opname gudang milik toko.

Admin Warehouse tidak memiliki permission verifikasi pembayaran.

### **12.4 RBAC**

Sistem menggunakan granular Role-Based Access Control.

Contoh permission:

* `product.view`  
* `product.create`  
* `product.update`  
* `product.archive`  
* `product.delete`  
* `inventory.view`  
* `inventory.adjust`  
* `order.view`  
* `order.update`  
* `payment.verify`  
* `refund.process`  
* `shipment.update`  
* `promotion.manage`  
* `user.manage`  
* `report.view`  
* `settings.manage`  
* `role.manage`  
* `audit.view`

Permission harus diperiksa di backend, bukan hanya dengan menyembunyikan tombol di frontend.

## **13\. User Activity and Login Logs**

### **13.1 Login Activity Log**

Mencatat:

* Akun pengguna.  
* Waktu login.  
* Status login berhasil atau gagal.  
* Waktu logout jika tersedia.  
* Informasi sesi yang diperlukan.

### **13.2 User Activity Log**

Mencatat aktivitas penting pengguna secara terpusat.

Contoh:

* Perubahan stok.  
* Verifikasi pembayaran.  
* Pencatatan pembayaran titipan.  
* Pemrosesan refund.  
* Perubahan supplier atau sumber pengadaan.  
* Perubahan status Preorder.  
* Perubahan status pesanan.  
* Perubahan data keuangan.  
* Pengaturan penting.  
* Pembatalan pesanan.

Untuk aktivitas yang berdampak pada transaksi, stok, dan keuangan, log menyimpan nilai sebelum dan sesudah perubahan.

Untuk aktivitas lainnya, cukup simpan ringkasan tindakan.

### **13.3 Log Access**

* Owner dapat melihat semua log melalui halaman khusus di dashboard.  
* Admin operasional tidak dapat melihat log.  
* Developer atau Database Administrator hanya memperoleh akses teknis sesuai kebutuhan dan kewenangan.  
* Akses ke halaman log juga dicatat.  
* Log bersifat append-only dan tidak dapat diedit melalui dashboard.  
* Koreksi dilakukan dengan menambahkan catatan baru.

### **13.4 Log Retention**

* User Activity Log terkait transaksi, stok, dan keuangan disimpan permanen.  
* Riwayat perubahan program promo disimpan permanen.  
* Login Activity Log disimpan selama dua tahun, kemudian dapat diarsipkan atau dihapus sesuai kebijakan.  
* Log yang terkait transaksi atau kasus yang belum selesai tidak boleh dihapus otomatis.

## **14\. Data Deletion Rules**

* Data produk yang sudah memiliki transaksi tidak boleh dihapus secara sembarangan.  
* Data master yang masih memiliki relasi atau histori transaksi harus diarsipkan atau dinonaktifkan.  
* Hard delete hanya diperbolehkan jika tidak ada relasi atau histori yang perlu dipertahankan.  
* Penghapusan data master tidak boleh menghapus histori transaksi.  
* Foreign key dan aturan penghapusan harus mencegah cascade deletion terhadap data transaksi dan keuangan.

## **15\. Notifications**

### **15.1 Customer Notifications**

Notifikasi customer tersedia melalui website inbox.

Ketentuan:

* Tidak ada customer push notification pada tahap awal.  
* Tidak ada email rutin otomatis pada tahap awal.  
* WhatsApp Business API berbayar tidak digunakan pada tahap awal.  
* Notifikasi refund dikirim melalui WhatsApp manual dan website inbox.  
* Customer menerima informasi ketika buku Preorder sudah tersedia dan siap dibeli melalui kanal notifikasi yang disediakan.

### **15.2 Admin Notifications**

Admin perlu memperoleh notifikasi order baru meskipun dashboard tidak sedang dibuka.

FCM atau browser push masih menjadi kandidat implementasi dan belum diputuskan.

## **16\. Pending Business Decisions**

Beberapa aturan masih membutuhkan keputusan lanjutan:

* Kebijakan keterlambatan supplier dan penanganan Preorder yang tidak dapat dipenuhi.  
* Ketentuan jika jumlah buku yang diterima dari supplier tidak sesuai dengan jumlah pesanan Preorder.  
* Ketentuan akhir pengiriman Preorder dan estimasi waktu pengadaan.  
* Detail penanganan pembayaran titipan, termasuk alokasi dan rekonsiliasi jika terdapat pembayaran sebagian atau lebihan.  
* Implementasi notifikasi admin ketika dashboard ditutup.  
* Ketentuan teknis dan operasional pembatalan sebagian serta penyesuaian diskon Ready Stock.  
* Ketentuan hukum sebelum penerapan donasi untuk refund yang tidak diklaim.

---

**Catatan pemeliharaan dokumen:**

Dokumen ini menjadi acuan utama aturan bisnis dan alur operasional Jajan Buku Jogja.

Setiap perubahan aturan bisnis harus diperiksa dampaknya terhadap database, keamanan, UI/UX, serta dokumen spesifikasi modul terkait.

Aturan yang belum diputuskan tidak boleh dianggap sebagai ketentuan final dalam implementasi.

&nbsp;