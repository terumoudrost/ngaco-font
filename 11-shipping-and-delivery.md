# **Modul Shipping & Delivery**

## **1\. Tujuan Modul**

Modul Shipping & Delivery mengelola proses pengiriman pesanan dari toko kepada Customer, mulai dari pencatatan informasi ekspedisi, biaya pengiriman, nomor resi, pembaruan status pengiriman, hingga penyelesaian pesanan.

Modul ini memastikan Customer dapat memantau pengiriman dan memberikan konfirmasi penerimaan barang, sementara Admin dapat mengelola informasi pengiriman secara manual pada tahap awal.

## **2\. Ruang Lingkup**

Modul ini mencakup:

* Pencatatan informasi ekspedisi dan layanan pengiriman.  
* Pencatatan biaya pengiriman.  
* Pengelolaan pembayaran ongkir.  
* Pencatatan nomor resi.  
* Pembaruan status pengiriman oleh Admin.  
* Penampilan informasi pengiriman kepada Customer.  
* Konfirmasi penerimaan barang oleh Customer.  
* Penyelesaian Order secara otomatis jika Customer tidak memberikan konfirmasi.  
* Riwayat perubahan status pengiriman.  
* Riwayat perubahan alamat pengiriman jika diperlukan.

Integrasi otomatis dengan layanan kurir belum diterapkan pada tahap awal dan dapat dikembangkan kemudian menggunakan RajaOngkir atau layanan sejenis.

## **3\. Business Rules**

### **3.1 Hubungan Order, Invoice, dan Shipment**

1. Satu Order menghasilkan satu Invoice.  
2. Satu Invoice memiliki satu Shipment.  
3. Seluruh item dalam satu Order dikirim secara bersamaan.  
4. Tidak ada partial shipment atau pengiriman sebagian item.  
5. Satu Shipment hanya terkait dengan satu Order.

### **3.2 Pemilihan Ekspedisi**

1. Customer memilih ekspedisi dan layanan pengiriman pada saat Checkout.  
2. Pada tahap awal, pilihan ekspedisi dan layanan mengikuti opsi yang disediakan toko.  
3. Customer melakukan pengecekan estimasi biaya pengiriman secara mandiri melalui kanal ekspedisi.  
4. Admin memeriksa kembali tujuan dan pilihan layanan pengiriman setelah Order dibuat.  
5. Admin memasukkan biaya pengiriman aktual ke dalam sistem.  
6. Pada pengembangan berikutnya, pilihan ekspedisi, layanan, dan estimasi biaya dapat disesuaikan dengan kemampuan integrasi RajaOngkir.

### **3.3 Biaya dan Pembayaran Ongkir**

1. Biaya pengiriman dicatat terpisah dari pembayaran produk.  
2. Jika ekspedisi mendukung COD untuk ongkir, Customer membayar ongkir langsung kepada kurir.  
3. Jika ekspedisi tidak mendukung COD, Customer membayar ongkir kepada toko melalui transfer bank.  
4. Pembayaran ongkir melalui transfer menggunakan proses upload bukti transfer dan verifikasi Admin yang sama dengan pembayaran produk.  
5. Pembayaran ongkir COD kepada kurir tidak mengubah status pembayaran produk.  
6. Admin harus menginformasikan biaya ongkir dan metode pembayarannya kepada Customer.  
7. Ketentuan asuransi mengikuti kebijakan dan layanan ekspedisi yang digunakan. Tidak ada kewajiban asuransi terpisah dari toko pada tahap awal.

### **3.4 Pengelolaan Nomor Resi**

1. Admin memasukkan nomor resi setelah paket diserahkan kepada ekspedisi.  
2. Nomor resi dapat dilihat dan disalin oleh Customer.  
3. Customer menggunakan nomor resi untuk melacak paket melalui kanal resmi ekspedisi.  
4. Pembaruan status pengiriman dilakukan secara manual oleh Admin pada tahap awal.

### **3.5 Status Pengiriman dan Penyelesaian Order**

1. Status `Shipped` menunjukkan paket telah diserahkan kepada ekspedisi.  
2. Status `Delivered` menunjukkan paket telah dinyatakan sampai berdasarkan informasi pelacakan atau informasi pengiriman yang tersedia.  
3. Status `Delivered` belum berarti Order selesai.  
4. Setelah status `Delivered`, Customer diberikan kesempatan untuk mengonfirmasi penerimaan barang melalui tombol **Pesanan Diterima**.  
5. Jika Customer memberikan konfirmasi, Shipment dan Order langsung berubah menjadi `Completed`.  
6. Jika Customer tidak memberikan konfirmasi, sistem otomatis mengubah Shipment dan Order menjadi `Completed` setelah 7 hari kalender sejak status `Delivered`.  
7. Perhitungan 7 hari dimulai dari waktu pertama status `Delivered` ditetapkan.  
8. Sistem harus mencatat sumber penyelesaian, yaitu konfirmasi Customer atau proses otomatis oleh sistem.  
9. Selama periode menunggu konfirmasi, Customer dapat menghubungi Admin apabila barang belum diterima atau terdapat masalah.  
10. Admin dapat membantu menangani laporan tersebut secara manual pada tahap awal.  
11. Status `Completed` tidak boleh ditetapkan sebelum status `Delivered`.

### **3.6 Perubahan Alamat Pengiriman**

1. Alamat pengiriman pada Order merupakan snapshot transaksi.  
2. Admin dapat mengubah alamat pengiriman sebelum paket diserahkan kepada ekspedisi, dengan syarat Customer telah mengonfirmasi alamat pengganti.  
3. Perubahan alamat harus dicatat dalam riwayat, termasuk alamat lama, alamat baru, waktu perubahan, Admin yang melakukan perubahan, dan konfirmasi Customer.  
4. Jika perubahan alamat menyebabkan perubahan biaya pengiriman, Admin harus menginformasikan selisih biaya kepada Customer dan menyelesaikan penyesuaian pembayaran sebelum pengiriman.  
5. Setelah paket diserahkan kepada ekspedisi, alamat tidak dapat diubah melalui sistem.  
6. Jika diperlukan, perubahan alamat setelah paket diserahkan harus dikoordinasikan secara manual dengan ekspedisi.

### **3.7 Pengiriman Bermasalah**

1. Belum ada workflow khusus untuk paket gagal dikirim, hilang, atau dikembalikan ke toko pada tahap awal.  
2. Admin menangani kasus tersebut secara manual sesuai kondisi dan kebijakan toko.  
3. Penanganan khusus seperti pengiriman ulang, perubahan ekspedisi, atau pengembalian dana dapat dikembangkan pada tahap berikutnya.

## **4\. User Flow**

### **4.1 Customer Flow**

1. Customer memilih ekspedisi dan layanan pengiriman pada Checkout.  
2. Customer menyelesaikan Checkout.  
3. Admin memeriksa informasi pengiriman dan memasukkan biaya ongkir.  
4. Customer menerima informasi biaya dan metode pembayaran ongkir.  
5. Jika ongkir harus dibayar kepada toko, Customer melakukan transfer dan mengunggah bukti pembayaran.  
6. Setelah seluruh kewajiban pembayaran yang diperlukan terpenuhi, pesanan dapat diproses sesuai alur Order dan Payment.  
7. Admin mengemas dan menyerahkan paket kepada ekspedisi.  
8. Admin memasukkan nomor resi dan mengubah status pengiriman menjadi `Shipped`.  
9. Customer melihat informasi pengiriman dan nomor resi.  
10. Setelah paket dinyatakan sampai, Admin memperbarui status menjadi `Delivered`.  
11. Customer menerima notifikasi bahwa paket telah sampai dan dapat mengonfirmasi penerimaan melalui tombol **Pesanan Diterima**.  
12. Jika Customer mengonfirmasi, Order langsung selesai.  
13. Jika Customer tidak mengonfirmasi, sistem otomatis menyelesaikan Order setelah 7 hari kalender sejak status `Delivered`.

### **4.2 Admin Flow**

1. Admin membuka detail Order yang perlu diproses.  
2. Admin memeriksa ekspedisi, layanan, dan alamat tujuan.  
3. Admin memasukkan biaya pengiriman aktual.  
4. Admin menginformasikan biaya dan metode pembayaran ongkir kepada Customer.  
5. Admin memastikan persyaratan pembayaran terpenuhi sesuai metode pengiriman.  
6. Admin menyiapkan dan menyerahkan paket kepada ekspedisi.  
7. Admin memasukkan nomor resi.  
8. Admin mengubah status Shipment menjadi `Shipped`.  
9. Admin memperbarui status menjadi `Delivered` berdasarkan informasi pengiriman yang tersedia.  
10. Sistem memberikan kesempatan konfirmasi penerimaan kepada Customer.  
11. Jika Customer mengonfirmasi, sistem menyelesaikan Shipment dan Order.  
12. Jika tidak ada konfirmasi selama 7 hari kalender, sistem menyelesaikan Shipment dan Order secara otomatis.

## **5\. UI/UX**

### **5.1 Halaman**

**Customer Platform**

* Informasi pengiriman pada detail Order.  
* Informasi ekspedisi dan layanan pengiriman.  
* Informasi biaya dan metode pembayaran ongkir.  
* Nomor resi dan tautan pelacakan jika tersedia.  
* Tombol konfirmasi penerimaan barang.  
* Informasi status pengiriman dan penyelesaian Order.

**Admin Platform**

* Detail pengiriman pada halaman detail Order.  
* Form pencatatan biaya pengiriman.  
* Form pencatatan ekspedisi, layanan, dan nomor resi.  
* Kontrol pembaruan status pengiriman.  
* Riwayat perubahan status.  
* Riwayat perubahan alamat pengiriman.

### **5.2 Layout**

**Customer Platform**

Informasi pengiriman ditampilkan pada detail Order dan disusun berdasarkan informasi yang paling dibutuhkan Customer:

* Status pengiriman.  
* Ekspedisi dan layanan.  
* Nomor resi.  
* Biaya pengiriman dan metode pembayarannya.  
* Tautan pelacakan.  
* Informasi konfirmasi penerimaan jika status sudah `Delivered`.

Ketika status `Delivered`, tampilkan informasi bahwa paket telah sampai dan Customer diminta mengonfirmasi penerimaan.

**Admin Platform**

Informasi pengiriman ditampilkan dalam satu bagian pada detail Order agar Admin dapat memeriksa dan memperbarui data tanpa berpindah halaman.

### **5.3 Komponen**

* Status badge pengiriman.  
* Informasi ekspedisi dan layanan.  
* Nomor resi dengan tombol salin.  
* Tautan pelacakan.  
* Informasi biaya dan pembayaran ongkir.  
* Tombol **Pesanan Diterima** untuk Customer.  
* Form pencatatan biaya dan nomor resi untuk Admin.  
* Riwayat perubahan status.  
* Riwayat perubahan alamat.

### **5.4 Interaksi**

**Customer**

* Customer dapat menyalin nomor resi.  
* Customer dapat membuka kanal pelacakan ekspedisi.  
* Customer dapat mengonfirmasi penerimaan barang setelah status `Delivered`.  
* Sebelum konfirmasi, Customer dapat menghubungi Admin jika barang belum diterima atau terdapat masalah.  
* Setelah Order berstatus `Completed`, tombol konfirmasi tidak lagi ditampilkan.

**Admin**

* Admin dapat memasukkan atau memperbarui informasi pengiriman sesuai aturan.  
* Admin dapat mengubah status Shipment.  
* Admin dapat mengubah alamat sebelum paket diserahkan kepada ekspedisi setelah mendapat konfirmasi Customer.  
* Setiap perubahan penting harus dicatat dalam riwayat.

### **5.5 Responsive Behavior**

* Customer Platform menggunakan pendekatan mobile-first.  
* Informasi status, resi, dan tombol konfirmasi harus mudah ditemukan pada layar ponsel.  
* Tombol konfirmasi harus memiliki ukuran yang nyaman untuk interaksi sentuh.  
* Admin Platform tetap responsif, tetapi tabel dan riwayat dapat menggunakan horizontal scrolling jika diperlukan.

## **6\. Backend Logic**

### **6.1 Proses**

**Pencatatan Pengiriman**

1. Sistem membuat data Shipment terkait Order.  
2. Admin memasukkan ekspedisi, layanan, dan biaya pengiriman.  
3. Sistem menyimpan metode pembayaran ongkir.  
4. Setelah paket diserahkan kepada ekspedisi, Admin memasukkan nomor resi dan waktu pengiriman.  
5. Sistem memperbarui status Shipment menjadi `Shipped`.

**Pembaruan Status Delivered**

1. Admin memperbarui status Shipment menjadi `Delivered`.  
2. Sistem mencatat waktu `delivered_at`.  
3. Sistem mengirim notifikasi kepada Customer.  
4. Sistem menyediakan tombol konfirmasi penerimaan pada detail Order.  
5. Sistem menjadwalkan proses auto-complete setelah 7 hari kalender.

**Konfirmasi Customer**

1. Customer menekan tombol **Pesanan Diterima**.  
2. Backend memvalidasi bahwa Shipment masih berstatus `Delivered` dan Order masih menunggu penyelesaian.  
3. Sistem memperbarui Shipment dan Order menjadi `Completed`.  
4. Sistem mencatat waktu penyelesaian dan sumber penyelesaian sebagai konfirmasi Customer.  
5. Sistem membatalkan atau mengabaikan jadwal auto-complete yang sudah tidak diperlukan.

**Auto-Complete**

1. Sistem memeriksa Shipment yang masih berstatus `Delivered`.  
2. Sistem memeriksa apakah sudah lewat 7 hari kalender sejak `delivered_at`.  
3. Sistem memastikan belum ada konfirmasi Customer dan belum ada penyelesaian sebelumnya.  
4. Sistem mengubah Shipment dan Order menjadi `Completed`.  
5. Sistem mencatat waktu penyelesaian dan sumber penyelesaian sebagai otomatis oleh sistem.  
6. Sistem mengirim notifikasi penyelesaian kepada Customer.

Proses auto-complete harus berjalan secara idempotent agar pemrosesan berulang tidak menimbulkan perubahan atau pencatatan ganda.

### **6.2 Validasi**

* Shipment harus terkait dengan Order yang valid.  
* Satu Order hanya boleh memiliki satu Shipment.  
* Nomor resi harus divalidasi sesuai kebutuhan input, tetapi tidak perlu diasumsikan unik secara global.  
* Status `Shipped` hanya dapat ditetapkan setelah paket diserahkan kepada ekspedisi.  
* Status `Delivered` hanya dapat ditetapkan setelah status `Shipped`.  
* Konfirmasi Customer hanya dapat dilakukan jika status Shipment adalah `Delivered`.  
* Konfirmasi tidak dapat dilakukan oleh Customer yang bukan pemilik Order.  
* Auto-complete hanya berlaku untuk Shipment yang masih `Delivered` dan belum `Completed`.  
* Perubahan alamat harus dilakukan sebelum paket diserahkan kepada ekspedisi dan memiliki konfirmasi Customer.  
* Semua waktu dan perhitungan tenggat menggunakan waktu server.

### **6.3 Status dan Transisi**

Status Shipment:

| Status | Keterangan |
| :---- | :---- |
| `Pending` | Shipment telah dibuat, tetapi paket belum diserahkan kepada ekspedisi. |
| `Shipped` | Paket telah diserahkan kepada ekspedisi. |
| `Delivered` | Paket dinyatakan sampai berdasarkan informasi pengiriman. Menunggu konfirmasi Customer atau auto-complete. |
| `Completed` | Pengiriman dan Order telah diselesaikan melalui konfirmasi Customer atau auto-complete sistem. |

Status Order mengikuti proses Order dan disinkronkan dengan status Shipment pada tahap pengiriman.

Transisi utama:

Pending

&nbsp;&nbsp;&nbsp;\|

&nbsp;&nbsp;&nbsp;v

Shipped

&nbsp;&nbsp;&nbsp;\|

&nbsp;&nbsp;&nbsp;v

Delivered

&nbsp;&nbsp;&nbsp;\|

&nbsp;&nbsp;&nbsp;\+---- Customer confirms receipt \----\> Completed

&nbsp;&nbsp;&nbsp;\|

&nbsp;&nbsp;&nbsp;\+---- 7 calendar days without confirmation \----\> Completed

&nbsp;

Informasi sumber penyelesaian disimpan secara terpisah, misalnya:

* `customer_confirmation`  
* `system_auto_complete`

### **6.4 Error Handling**

* Jika Admin gagal menyimpan informasi pengiriman, sistem menampilkan pesan kesalahan tanpa menghilangkan data yang sudah tersimpan.  
* Jika Customer mencoba mengonfirmasi Order yang bukan miliknya, sistem menolak permintaan.  
* Jika Customer mencoba mengonfirmasi Order yang sudah `Completed`, sistem menampilkan informasi bahwa pesanan telah selesai.  
* Jika proses auto-complete gagal, sistem harus dapat mencoba kembali tanpa membuat penyelesaian ganda.  
* Jika status berubah karena konfirmasi Customer ketika proses auto-complete sedang berjalan, sistem harus memastikan hanya satu proses penyelesaian yang berhasil.  
* Jika informasi pengiriman tidak tersedia atau bermasalah, Admin menangani kasus secara manual.

## **7\. Database Interaction**

Tabel utama yang digunakan:

### **7.1 `shipments`**

Menyimpan informasi pengiriman untuk setiap Order.

Kolom yang direncanakan:

* `id`  
* `order_id`  
* `courier_name`  
* `courier_service`  
* `tracking_number`  
* `shipping_cost`  
* `shipping_payment_method`  
* `shipping_status`  
* `shipped_at`  
* `delivered_at`  
* `completed_at`  
* `completion_source`  
* `created_by`  
* `updated_by`  
* `created_at`  
* `updated_at`

Keterangan:

* `order_id` memiliki relasi unik ke Order.  
* `shipping_payment_method` menyimpan metode pembayaran ongkir, misalnya COD atau transfer ke toko.  
* `completion_source` mencatat apakah penyelesaian dilakukan oleh Customer atau otomatis oleh sistem.  
* `delivered_at` menjadi dasar perhitungan tenggat auto-complete.  
* `completed_at` menyimpan waktu penyelesaian aktual.

### **7.2 `shipment_status_histories`**

Mencatat seluruh perubahan status Shipment.

Kolom yang direncanakan:

* `id`  
* `shipment_id`  
* `old_status`  
* `new_status`  
* `changed_by`  
* `change_source`  
* `notes`  
* `created_at`

`change_source` dapat membedakan perubahan oleh Admin, Customer, atau sistem.

### **7.3 `shipment_address_histories`**

Mencatat perubahan alamat pengiriman yang dilakukan sebelum paket diserahkan kepada ekspedisi.

Kolom yang direncanakan:

* `id`  
* `shipment_id`  
* `old_address_snapshot`  
* `new_address_snapshot`  
* `customer_confirmation_at`  
* `changed_by`  
* `created_at`

Snapshot alamat harus menyimpan informasi alamat lengkap agar riwayat tetap dapat dibaca meskipun data alamat Customer berubah.

### **7.4 Relasi dan Integritas Data**

* `shipments.order_id` berelasi dengan `orders.id`.  
* `shipment_status_histories.shipment_id` berelasi dengan `shipments.id`.  
* `shipment_address_histories.shipment_id` berelasi dengan `shipments.id`.  
* Data historis tidak boleh dihapus hanya karena informasi pengiriman diperbarui.  
* Perubahan alamat pengiriman tidak boleh mengubah snapshot alamat Order secara diam-diam.  
* Seluruh perubahan status dan informasi penting harus tercatat untuk audit.

## **8\. Authorization**

**Customer**

* Hanya dapat melihat informasi pengiriman milik Order sendiri.  
* Dapat menyalin nomor resi dan membuka tautan pelacakan.  
* Dapat mengonfirmasi penerimaan barang hanya untuk Order miliknya yang berstatus `Delivered`.  
* Tidak dapat mengubah informasi ekspedisi, biaya, nomor resi, atau status pengiriman.

**Admin**

* Dapat melihat dan mengelola informasi pengiriman sesuai permission RBAC.  
* Dapat memasukkan biaya pengiriman, metode pembayaran, ekspedisi, layanan, dan nomor resi.  
* Dapat memperbarui status pengiriman.  
* Dapat mengubah alamat pengiriman sebelum paket diserahkan kepada ekspedisi dengan konfirmasi Customer.  
* Tidak dapat menghapus riwayat perubahan pengiriman.

**Owner**

* Memiliki akses sesuai role dan permission yang ditetapkan.  
* Dapat mengakses seluruh informasi pengiriman dan riwayat audit.

**System**

* Dapat menjalankan proses auto-complete.  
* Hanya dapat menyelesaikan Shipment yang memenuhi syarat.  
* Harus mencatat penyelesaian otomatis pada riwayat status.

## **9\. API / Server Actions**

Endpoint yang direncanakan:

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| `GET` | `/api/v1/orders/{id}/shipment` | Melihat informasi pengiriman. |
| `POST` | `/api/v1/admin/orders/{id}/shipment` | Membuat atau mencatat informasi pengiriman. |
| `PUT` | `/api/v1/admin/shipments/{id}` | Memperbarui informasi pengiriman. |
| `POST` | `/api/v1/admin/shipments/{id}/status` | Memperbarui status pengiriman. |
| `POST` | `/api/v1/customer/shipments/{id}/confirm-received` | Customer mengonfirmasi penerimaan barang. |

Proses auto-complete dijalankan melalui scheduled task/cron job, bukan melalui endpoint publik.

Seluruh endpoint harus menerapkan autentikasi, otorisasi, validasi kepemilikan Order, dan pencatatan audit sesuai kebutuhan.

## **10\. Notification**

Notifikasi yang diperlukan:

| Pemicu | Penerima | Informasi |
| :---- | :---- | :---- |
| Biaya ongkir dicatat | Customer | Informasi biaya dan metode pembayaran ongkir. |
| Bukti pembayaran ongkir diverifikasi | Customer | Status pembayaran ongkir. |
| Nomor resi dicatat | Customer | Informasi ekspedisi, layanan, dan nomor resi. |
| Status menjadi `Delivered` | Customer | Paket dinyatakan telah sampai dan Customer diminta mengonfirmasi penerimaan. |
| Customer mengonfirmasi penerimaan | Customer | Pesanan telah selesai. |
| Auto-complete berhasil | Customer | Pesanan otomatis diselesaikan setelah masa konfirmasi berakhir. |

Notifikasi dikelola melalui Modul Notification.

## **11\. Edge Cases**

1. **Customer tidak mengonfirmasi penerimaan:** Sistem menyelesaikan Order otomatis setelah 7 hari kalender sejak status `Delivered`.  
2. **Customer menyatakan barang belum diterima:** Customer dapat menghubungi Admin selama periode menunggu konfirmasi. Admin menangani kasus secara manual.  
3. **Customer mengonfirmasi setelah Order selesai otomatis:** Sistem menolak perubahan karena Order sudah `Completed`.  
4. **Admin salah memasukkan nomor resi:** Admin dapat memperbaikinya sesuai permission, dengan pencatatan perubahan.  
5. **Alamat berubah setelah Checkout:** Perubahan hanya dapat dilakukan oleh Admin sebelum paket diserahkan kepada ekspedisi dan setelah mendapat konfirmasi Customer.  
6. **Alamat berubah setelah paket diserahkan:** Tidak dapat diubah melalui sistem; koordinasi dilakukan secara manual dengan ekspedisi jika memungkinkan.  
7. **Biaya ongkir berubah akibat perubahan alamat:** Admin menginformasikan selisih biaya dan menyelesaikan penyesuaian pembayaran sebelum pengiriman.  
8. **Paket gagal dikirim atau dikembalikan:** Admin menangani secara manual pada tahap awal.  
9. **Proses auto-complete berjalan berulang:** Sistem harus mencegah penyelesaian dan pencatatan riwayat ganda.  
10. **Konfirmasi Customer dan auto-complete terjadi bersamaan:** Backend harus memastikan hanya satu proses yang berhasil menyelesaikan Order.  
11. **Status Delivered perlu dikoreksi:** Koreksi dilakukan oleh Admin dengan alasan dan riwayat perubahan. Sistem harus meninjau kembali jadwal auto-complete berdasarkan status dan waktu Delivered yang berlaku.

## **12\. Acceptance Criteria**

* \[ \] Satu Order hanya memiliki satu Shipment.  
* \[ \] Admin dapat mencatat ekspedisi, layanan, biaya ongkir, metode pembayaran, dan nomor resi.  
* \[ \] Customer dapat melihat dan menyalin nomor resi.  
* \[ \] Customer dapat membuka kanal pelacakan ekspedisi.  
* \[ \] Pembayaran ongkir terpisah dari pembayaran produk.  
* \[ \] COD ongkir tidak mengubah status pembayaran produk.  
* \[ \] Admin dapat memperbarui status Shipment secara manual.  
* \[ \] Status `Shipped`, `Delivered`, dan `Completed` dibedakan dengan benar.  
* \[ \] Customer menerima notifikasi ketika status menjadi `Delivered`.  
* \[ \] Customer dapat mengonfirmasi penerimaan barang.  
* \[ \] Konfirmasi Customer langsung menyelesaikan Shipment dan Order.  
* \[ \] Tanpa konfirmasi Customer, sistem otomatis menyelesaikan Shipment dan Order setelah 7 hari kalender sejak `delivered_at`.  
* \[ \] Sistem mencatat sumber penyelesaian, baik konfirmasi Customer maupun auto-complete.  
* \[ \] Sistem mencegah proses auto-complete atau konfirmasi ganda.  
* \[ \] Perubahan alamat sebelum pengiriman memerlukan konfirmasi Customer dan tercatat dalam riwayat.  
* \[ \] Perubahan alamat tidak mengubah snapshot Order secara diam-diam.  
* \[ \] Riwayat perubahan status dan alamat dapat ditelusuri.

## **13\. Open Questions**

Tidak ada pertanyaan terbuka yang menghalangi implementasi tahap awal.

Pengembangan berikutnya yang dapat dipertimbangkan:

* Integrasi otomatis status dan pelacakan kurir.  
* Integrasi pilihan ekspedisi dan estimasi ongkir melalui RajaOngkir atau layanan sejenis.  
* Workflow khusus untuk paket gagal dikirim, hilang, atau dikembalikan.  
* Penanganan komplain dan sengketa penerimaan barang.  
* Pengelolaan asuransi pengiriman sesuai dukungan ekspedisi.

&nbsp;