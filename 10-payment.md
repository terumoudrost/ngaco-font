# **Modul Payment**

## **1\. Tujuan Modul**

Modul Payment bertujuan mengelola pembayaran transaksi pelanggan secara manual melalui transfer bank, mulai dari penyampaian informasi pembayaran, pengunggahan bukti transfer, verifikasi oleh Admin, hingga pencatatan hasil pembayaran.

Modul ini juga mengelola status pembayaran produk dan pembayaran ongkir secara terpisah agar keduanya dapat dipantau dan diverifikasi tanpa tercampur.

## **2\. Ruang Lingkup**

Modul Payment mencakup:

1. Informasi dan instruksi pembayaran melalui transfer bank.  
2. Pengunggahan bukti transfer oleh Customer.  
3. Verifikasi pembayaran oleh Admin.  
4. Persetujuan atau penolakan bukti pembayaran.  
5. Pencatatan nominal pembayaran yang diterima.  
6. Koreksi nominal pembayaran oleh Admin.  
7. Pembayaran tambahan untuk melunasi kekurangan tagihan melalui koordinasi dengan Admin.  
8. Penanganan kelebihan pembayaran melalui pengembalian dana.  
9. Pengelolaan status pembayaran produk.  
10. Pengelolaan status pembayaran ongkir yang dibayarkan kepada toko.  
11. Riwayat pembayaran dan audit aktivitas Admin.

Di luar cakupan modul:

* Integrasi payment gateway.  
* Verifikasi mutasi rekening otomatis.  
* QRIS dan metode pembayaran digital lainnya.  
* Pembayaran langsung ke penerbit atau supplier.  
* Proses pengembalian dana secara otomatis. Pengembalian dana dikoordinasikan secara manual oleh Admin melalui chat dengan Customer.

## **3\. Business Rules**

### **3.1 Metode Pembayaran**

1. Pada tahap awal, pembayaran produk hanya dapat dilakukan melalui transfer bank.  
2. Pembayaran dilakukan ke rekening toko yang ditampilkan pada halaman pembayaran.  
3. Informasi rekening dan instruksi pembayaran dikelola melalui pengaturan Admin Platform.  
4. Customer wajib mengunggah bukti transfer untuk setiap pembayaran yang memerlukan verifikasi toko.  
5. Sistem tidak melakukan verifikasi pembayaran secara otomatis.  
6. QRIS dan payment gateway tidak termasuk metode pembayaran pada tahap awal.

### **3.2 Pembayaran Produk**

1. Customer membayar tagihan produk sesuai nominal yang tercantum pada Order.  
2. Customer wajib menyertakan nomor Order pada berita atau catatan transfer apabila fasilitas bank mendukungnya.  
3. Customer wajib mengunggah bukti transfer melalui halaman pembayaran Order.  
4. Bukti transfer harus dapat dibaca dan memuat informasi yang cukup untuk membantu verifikasi.  
5. Admin memeriksa bukti transfer dan mencocokkannya dengan mutasi rekening toko.  
6. Pembayaran baru dianggap sah setelah disetujui dan dicatat oleh Admin.  
7. Status pembayaran produk tidak berubah menjadi Paid hanya karena Customer telah mengunggah bukti transfer.  
8. Customer tidak ditawarkan pilihan cicilan.  
9. Jika dana yang diterima kurang dari tagihan, pembayaran dicatat sesuai nominal yang diterima dan Order dapat memiliki penanda Partially Paid.  
10. Customer diperbolehkan melakukan transfer tambahan untuk melunasi kekurangan pembayaran.  
11. Pembayaran tambahan dilakukan melalui koordinasi dengan Admin. Admin menginformasikan nominal kekurangan dan instruksi pembayaran kepada Customer.  
12. Setiap transfer tambahan wajib disertai bukti transfer dan diverifikasi Admin.  
13. Status pembayaran menjadi Paid setelah total dana yang diterima dan disetujui mencukupi tagihan produk.  
14. Jika nominal yang diterima lebih besar daripada tagihan, kelebihan pembayaran dikembalikan kepada Customer melalui koordinasi langsung dengan Admin lewat chat.  
15. Kelebihan pembayaran tidak otomatis menjadi saldo Customer di sistem.

### **3.3 Batas Waktu Pembayaran**

1. Batas waktu pembayaran produk adalah 24 jam sejak Order dibuat berdasarkan waktu server.  
2. Jika Customer belum mengunggah bukti transfer sampai batas waktu tersebut, sistem membatalkan Order secara otomatis.  
3. Pengunggahan bukti transfer sebelum batas waktu mencegah pembatalan otomatis hanya karena pembayaran belum diverifikasi Admin.  
4. Jika bukti transfer ditolak setelah batas waktu pembayaran berakhir, sistem tidak langsung membatalkan Order secara otomatis.  
5. Admin menentukan apakah Order dibatalkan atau tetap dipertahankan agar Customer dapat mengunggah bukti pengganti.  
6. Keputusan Admin harus disertai alasan dan tercatat dalam Audit Log.  
7. Jika pembayaran pertama telah diverifikasi tetapi jumlahnya belum mencukupi, pelunasan kekurangan dilakukan melalui koordinasi dengan Admin. Pengaturan tenggat pelunasan mengikuti keputusan Admin untuk Order tersebut.

### **3.4 Verifikasi dan Koreksi Pembayaran**

1. Verifikasi dilakukan secara manual oleh Admin.  
2. Admin dapat menyetujui atau menolak bukti transfer.  
3. Penolakan wajib disertai alasan agar Customer mengetahui tindakan yang perlu dilakukan.  
4. Admin diperbolehkan mengoreksi nominal pembayaran berdasarkan dana yang benar-benar diterima di rekening toko.  
5. Nominal yang diajukan Customer, nominal yang benar-benar diterima, serta alasan koreksi harus disimpan secara terpisah.  
6. Perubahan data pembayaran tidak boleh menghapus riwayat pencatatan sebelumnya.  
7. Setiap verifikasi dan koreksi harus mencatat Admin yang melakukan tindakan beserta waktu tindakan.  
8. Customer diperbolehkan mengunggah bukti transfer pengganti meskipun bukti sebelumnya masih menunggu verifikasi.  
9. Setiap bukti transfer yang diunggah harus menjadi catatan tersendiri dan tidak menimpa bukti sebelumnya.  
10. Admin harus memastikan bukti yang diverifikasi tidak menyebabkan dana yang sama dihitung lebih dari satu kali.

### **3.5 Pembayaran Ongkir**

1. Pembayaran ongkir merupakan komponen pembayaran yang terpisah dari pembayaran produk.  
2. Jika ekspedisi mendukung COD ongkir, Customer membayar ongkir langsung kepada kurir.  
3. Pembayaran ongkir melalui COD tidak memerlukan unggah bukti transfer maupun verifikasi Admin.  
4. Jika ekspedisi tidak mendukung COD ongkir, Customer membayar ongkir melalui transfer ke rekening toko.  
5. Pembayaran ongkir melalui transfer wajib disertai bukti transfer dan diverifikasi Admin.  
6. Status pembayaran ongkir tidak memengaruhi status pembayaran produk.  
7. Pembayaran ongkir melalui COD tidak mengubah status pembayaran produk menjadi Paid dan tidak dicatat sebagai penerimaan dana toko.

### **3.6 Pengembalian Kelebihan Pembayaran**

1. Jika Customer melakukan transfer melebihi nominal tagihan, Admin mencatat nominal dana yang benar-benar diterima.  
2. Admin menginformasikan kelebihan pembayaran kepada Customer melalui chat.  
3. Pengembalian kelebihan pembayaran dilakukan melalui koordinasi langsung antara Customer dan Admin.  
4. Sistem tidak menyediakan saldo lebih bayar untuk digunakan pada transaksi berikutnya.  
5. Catatan kelebihan pembayaran dan pengembalian dana harus dapat ditelusuri.  
6. Pengembalian dana tidak boleh mengubah atau menghapus riwayat penerimaan pembayaran awal.

### **3.7 Riwayat dan Audit**

1. Setiap pembayaran harus memiliki catatan transaksi tersendiri.  
2. Bukti transfer yang diunggah harus disimpan dan dapat ditelusuri.  
3. Bukti transfer yang ditolak tetap disimpan sebagai riwayat.  
4. Bukti transfer yang diganti tidak boleh menimpa bukti sebelumnya.  
5. Koreksi nominal tidak boleh menghapus nominal awal maupun nilai sebelumnya.  
6. Setiap verifikasi, penolakan, koreksi, dan pencatatan pengembalian dana harus tercatat dalam Audit Log.  
7. Bukti transfer disimpan selama 3 tahun.  
8. Setelah masa penyimpanan berakhir, bukti transfer dapat dihapus sesuai kebijakan retensi data dan prosedur penghapusan sistem.  
9. Data transaksi pembayaran dan Audit Log mengikuti kebijakan retensi masing-masing dan tidak otomatis ikut terhapus ketika file bukti transfer dihapus.

## **4\. User Flow**

### **4.1 Pembayaran Produk oleh Customer**

1. Customer menyelesaikan Checkout dan memperoleh Order.  
2. Sistem menampilkan halaman pembayaran dengan:  
   1. Nomor Order.  
   2. Total tagihan produk.  
   3. Informasi rekening toko.  
   4. Instruksi transfer.  
   5. Batas waktu pembayaran.  
   6. Tombol salin nomor rekening.  
   7. Tombol salin nama pemilik rekening.  
   8. Tombol salin nominal pembayaran.  
   9. Tombol salin nomor Order.  
   10. Form unggah bukti transfer.  
3. Customer melakukan transfer melalui rekening bank.  
4. Customer mengunggah bukti transfer.  
5. Sistem mencatat waktu pengunggahan dan mengubah status pembayaran menjadi menunggu verifikasi.  
6. Admin memeriksa bukti transfer dan mutasi rekening.  
7. Admin menyetujui atau menolak pembayaran.  
8. Jika disetujui dan nominal mencukupi, sistem memperbarui status pembayaran menjadi Paid.  
9. Jika nominal kurang, sistem mencatat nominal yang diterima dan memberikan penanda Partially Paid.  
10. Admin menginformasikan nominal kekurangan kepada Customer.  
11. Customer melakukan transfer tambahan dan mengunggah bukti transfer tambahan.  
12. Admin memverifikasi pembayaran tambahan.  
13. Jika total dana yang diterima telah mencukupi, status pembayaran menjadi Paid.  
14. Jika bukti ditolak, Customer menerima informasi alasan penolakan dan instruksi selanjutnya.

### **4.2 Verifikasi oleh Admin**

1. Admin membuka daftar pembayaran yang menunggu verifikasi.  
2. Admin memilih salah satu pembayaran.  
3. Sistem menampilkan:  
   1. Informasi Order.  
   2. Informasi Customer.  
   3. Nominal tagihan.  
   4. Nominal yang diajukan Customer.  
   5. Bukti transfer.  
   6. Waktu pengunggahan.  
   7. Riwayat pembayaran sebelumnya.  
4. Admin mencocokkan bukti transfer dengan mutasi rekening.  
5. Admin memasukkan atau mengonfirmasi nominal dana yang benar-benar diterima.  
6. Admin memilih tindakan:  
   1. Setujui pembayaran.  
   2. Tolak pembayaran.  
7. Jika nominal berbeda dari nominal yang diajukan Customer, Admin mengisi alasan koreksi.  
8. Sistem menyimpan hasil verifikasi dan memperbarui status pembayaran.  
9. Sistem mencatat aktivitas Admin ke Audit Log.

### **4.3 Pembayaran Ongkir melalui Transfer**

1. Admin menentukan nominal ongkir setelah Order dibuat.  
2. Admin menetapkan metode pembayaran ongkir melalui transfer karena ekspedisi tidak mendukung COD ongkir.  
3. Sistem menampilkan tagihan ongkir terpisah dari tagihan produk.  
4. Customer melakukan transfer.  
5. Customer mengunggah bukti transfer.  
6. Admin memverifikasi pembayaran ongkir.  
7. Sistem memperbarui status pembayaran ongkir secara terpisah.

### **4.4 Pembayaran Ongkir melalui COD**

1. Admin menentukan ekspedisi dan nominal ongkir.  
2. Admin menetapkan pembayaran ongkir melalui COD apabila ekspedisi mendukungnya.  
3. Sistem mencatat metode pembayaran ongkir sebagai COD.  
4. Customer membayar langsung kepada kurir saat pengiriman.  
5. Pembayaran ongkir tersebut tidak memerlukan verifikasi transfer oleh Admin.

### **4.5 Pengembalian Kelebihan Pembayaran**

1. Admin menemukan kelebihan pembayaran saat memverifikasi bukti transfer.  
2. Admin mencatat nominal yang benar-benar diterima dan nominal kelebihannya.  
3. Admin menghubungi Customer melalui chat.  
4. Admin dan Customer mengoordinasikan pengembalian dana.  
5. Setelah dana dikembalikan, Admin mencatat nominal, waktu, dan keterangan pengembalian dana.  
6. Riwayat pembayaran awal tetap dipertahankan.

## **5\. UI/UX**

### **5.1 Halaman**

**Customer Platform:**

1. Halaman Pembayaran Order.  
2. Halaman Unggah Bukti Transfer.  
3. Halaman Status Pembayaran.  
4. Riwayat Pembayaran pada detail Order.

**Admin Platform:**

1. Daftar Pembayaran.  
2. Detail Pembayaran.  
3. Halaman Verifikasi Pembayaran.  
4. Riwayat Pembayaran Order.

Pengaturan informasi rekening dan instruksi pembayaran berada pada menu pengaturan konten/informasi toko di Admin Platform, bukan sebagai halaman transaksi Payment.

### **5.2 Layout**

**Halaman Pembayaran Customer:**

* Ringkasan Order.  
* Total tagihan produk.  
* Informasi rekening tujuan transfer.  
* Instruksi pembayaran.  
* Batas waktu pembayaran.  
* Form unggah bukti transfer.  
* Informasi status verifikasi.

Informasi rekening ditampilkan dengan tombol salin terpisah untuk setiap data:

* Nama bank.  
* Nomor rekening.  
* Nama pemilik rekening.  
* Nominal transfer.  
* Nomor Order.

Contoh tampilan:

**Bank:** BCA

**Nomor rekening:** `1234567890` — tombol Salin.

**Atas nama:** Jajan Buku Jogja — tombol Salin.

**Nominal transfer:** `Rp125.000` — tombol Salin.

**Nomor Order:** `ORD...` — tombol Salin.

Nominal yang disalin ke clipboard harus berupa angka tanpa simbol mata uang maupun pemisah ribuan, misalnya `125000`.

**Halaman Detail Pembayaran Admin:**

* Informasi Order dan Customer.  
* Ringkasan tagihan.  
* Bukti transfer.  
* Informasi nominal yang diajukan.  
* Input nominal yang benar-benar diterima.  
* Input alasan koreksi jika diperlukan.  
* Tombol Setujui dan Tolak.

### **5.3 Komponen**

1. Informasi rekening bank.  
2. Tombol salin nama bank.  
3. Tombol salin nomor rekening.  
4. Tombol salin nama pemilik rekening.  
5. Tombol salin nominal pembayaran.  
6. Tombol salin nomor Order.  
7. Countdown batas pembayaran.  
8. Upload bukti transfer.  
9. Preview bukti transfer.  
10. Input nominal pembayaran yang diterima.  
11. Input alasan koreksi.  
12. Tombol persetujuan dan penolakan.  
13. Label status pembayaran.  
14. Riwayat verifikasi pembayaran.  
15. Informasi nominal kekurangan pembayaran jika ada.

### **5.4 Interaksi**

1. Setiap tombol salin menyalin satu informasi yang sesuai ke clipboard.  
2. Nominal pembayaran disalin tanpa pemisah angka agar mudah ditempel pada aplikasi bank.  
3. Setelah berhasil disalin, tombol menampilkan feedback singkat seperti "Tersalin\!".  
4. Customer dapat melihat preview bukti transfer sebelum mengirim.  
5. Customer dapat mengunggah bukti pengganti meskipun bukti sebelumnya masih menunggu verifikasi.  
6. Customer memperoleh konfirmasi setelah bukti berhasil diunggah.  
7. Admin dapat membuka bukti transfer dalam ukuran lebih besar.  
8. Admin wajib mengisi alasan saat menolak bukti atau mengoreksi nominal.  
9. Setelah pembayaran disetujui, tindakan verifikasi yang sama tidak boleh dilakukan ulang tanpa mekanisme koreksi yang tercatat.  
10. Customer memperoleh informasi status terbaru setelah Admin melakukan verifikasi.  
11. Jika pembayaran kurang, Customer memperoleh informasi nominal kekurangan dan arahan untuk menghubungi atau mengikuti instruksi Admin.

### **5.5 Responsive Behavior**

1. Halaman pembayaran harus nyaman digunakan pada perangkat mobile.  
2. Informasi rekening dan nominal pembayaran mudah dibaca dan disalin.  
3. Form unggah bukti transfer harus mendukung pemilihan file dari perangkat mobile.  
4. Preview bukti transfer menyesuaikan lebar layar.  
5. Halaman verifikasi Admin menggunakan layout yang tetap nyaman untuk desktop maupun tablet.

## **6\. Backend Logic**

### **6.1 Proses**

1. Sistem membuat tagihan pembayaran produk setelah Order berhasil dibuat.  
2. Sistem menetapkan batas waktu pembayaran 24 jam sejak Order dibuat.  
3. Sistem menyediakan informasi rekening dan instruksi pembayaran aktif.  
4. Customer mengunggah bukti transfer.  
5. Sistem memvalidasi file dan menyimpan bukti transfer.  
6. Sistem mencatat waktu pengunggahan.  
7. Sistem memasukkan pembayaran ke antrean verifikasi Admin.  
8. Admin memeriksa bukti transfer dan mencatat nominal yang benar-benar diterima.  
9. Sistem memperbarui catatan pembayaran dan status pembayaran.  
10. Jika pembayaran kurang, Admin menginformasikan kekurangan kepada Customer.  
11. Customer melakukan transfer tambahan dan mengunggah bukti tambahan.  
12. Admin memverifikasi transfer tambahan.  
13. Sistem menghitung akumulasi dana yang telah diterima dan disetujui.  
14. Sistem memperbarui status menjadi Paid setelah akumulasi dana mencukupi tagihan.  
15. Untuk pembayaran ongkir melalui transfer, sistem menjalankan alur verifikasi yang sama, tetapi pada komponen pembayaran ongkir.

### **6.2 Validasi**

**Validasi unggah bukti transfer:**

1. Customer harus login dan memiliki akses ke Order terkait.  
2. Order harus masih memenuhi ketentuan pembayaran.  
3. File harus menggunakan format yang diizinkan.  
4. Ukuran file harus berada dalam batas yang ditentukan sistem.  
5. File tidak boleh kosong atau rusak.  
6. Bukti transfer wajib terhubung ke transaksi pembayaran yang benar.  
7. Pengunggahan bukti tambahan tidak boleh menghapus atau menimpa bukti sebelumnya.  
8. Sistem harus mencegah bukti yang sama atau transaksi bank yang sama dihitung dua kali.

**Validasi verifikasi Admin:**

1. Admin harus memiliki permission verifikasi pembayaran.  
2. Pembayaran harus berada dalam status yang dapat diverifikasi.  
3. Nominal yang diterima tidak boleh negatif.  
4. Alasan koreksi wajib diisi apabila nominal berbeda dari nominal yang diajukan Customer.  
5. Penolakan bukti transfer wajib disertai alasan.  
6. Sistem harus mencegah dua Admin memproses verifikasi pembayaran yang sama secara bersamaan tanpa pemeriksaan konflik.  
7. Sistem harus menghitung total dana berdasarkan transaksi yang telah disetujui, bukan sekadar total nominal bukti yang diunggah.

### **6.3 Status dan Transisi**

Status pembayaran produk:

| Status | Keterangan |
| :---- | :---- |
| Pending Payment | Belum ada bukti transfer yang diajukan. |
| Pending Verification | Bukti transfer telah diunggah dan menunggu pemeriksaan Admin. |
| Rejected | Bukti transfer ditolak Admin. |
| Partially Paid | Dana yang diterima belum mencukupi tagihan produk. |
| Paid | Total dana yang diterima dan disetujui telah mencukupi tagihan produk. |
| Cancelled | Pembayaran tidak dilanjutkan karena Order dibatalkan. |
| Refunded | Dana telah dikembalikan sesuai proses refund. |

Catatan:

* Partially Paid merupakan penanda bahwa dana yang diterima belum mencukupi, bukan pilihan cicilan.  
* Customer dapat melakukan transfer tambahan dengan arahan Admin.  
* Setiap transfer tambahan dicatat sebagai transaksi pembayaran tersendiri.  
* Status pembayaran menjadi Paid setelah akumulasi dana yang disetujui mencukupi tagihan.  
* Status pembayaran dan status Order tetap merupakan dua hal berbeda.  
* Bukti yang ditolak dapat diganti dengan bukti baru selama Order masih dipertahankan.  
* Riwayat bukti dan verifikasi sebelumnya tetap disimpan.  
* Status Refunded digunakan setelah proses pengembalian dana tercatat selesai.

Status pembayaran ongkir:

| Status | Keterangan |
| :---- | :---- |
| Pending Payment | Ongkir telah ditetapkan dan menunggu pembayaran transfer. |
| Pending Verification | Bukti transfer ongkir telah diunggah. |
| Rejected | Bukti transfer ongkir ditolak Admin. |
| Paid | Pembayaran ongkir melalui transfer telah diverifikasi. |
| COD | Ongkir dibayarkan langsung kepada kurir. |
| Refunded | Pembayaran ongkir yang diterima toko telah dikembalikan. |

### **6.4 Error Handling**

1. Jika unggah bukti gagal, sistem menampilkan pesan kegagalan dan memungkinkan Customer mencoba kembali.  
2. Jika file tidak valid, sistem menampilkan alasan penolakan file.  
3. Jika pembayaran sudah diverifikasi oleh Admin lain, sistem menolak proses verifikasi duplikat dan memuat status terbaru.  
4. Jika Admin gagal menyimpan hasil verifikasi, sistem tidak boleh memperbarui status secara parsial.  
5. Jika notifikasi gagal dikirim, hasil verifikasi tetap tersimpan dan notifikasi dapat dicoba kembali.  
6. Jika Order dibatalkan, sistem mencegah pengunggahan bukti pembayaran baru untuk transaksi tersebut.  
7. Jika terdapat bukti pembayaran yang masuk setelah Order dibatalkan, penanganannya dilakukan melalui prosedur pengecekan dan refund oleh Admin.  
8. Jika Customer mengunggah bukti yang sama lebih dari sekali, sistem tidak boleh menghitung dana yang sama lebih dari satu kali.

## **7\. Database Interaction**

Tabel utama yang digunakan:

### **7.1 `payments`**

Menyimpan informasi tagihan dan status pembayaran.

Kolom utama yang disarankan:

* `id`  
* `order_id`  
* `payment_type` — Product atau Shipping.  
* `payment_method` — Bank Transfer atau COD.  
* `amount_due`  
* `amount_paid`  
* `status`  
* `payment_deadline`  
* `verified_by`  
* `verified_at`  
* `created_at`  
* `updated_at`

Catatan:

* Pembayaran produk dan ongkir harus dapat diidentifikasi secara terpisah.  
* Untuk COD ongkir, sistem mencatat metode COD tanpa menganggap dana telah diterima toko.  
* `amount_paid` mencatat total dana yang telah diterima dan disetujui untuk pembayaran terkait.  
* Riwayat pembayaran individual tetap disimpan pada tabel transaksi pembayaran.

### **7.2 `payment_transactions`**

Menyimpan setiap pengajuan dan penerimaan pembayaran.

Kolom utama yang disarankan:

* `id`  
* `payment_id`  
* `submitted_amount`  
* `received_amount`  
* `payment_reference`  
* `proof_file_path`  
* `status`  
* `rejection_reason`  
* `correction_reason`  
* `verified_by`  
* `verified_at`  
* `submitted_at`  
* `created_at`  
* `updated_at`

Catatan:

* Satu pembayaran dapat memiliki lebih dari satu transaksi transfer.  
* Setiap transfer tambahan dicatat sebagai transaksi tersendiri.  
* Satu transaksi dapat memiliki beberapa pengajuan bukti jika Customer mengganti bukti sebelum verifikasi.  
* `submitted_amount` menyimpan nominal yang diajukan Customer.  
* `received_amount` menyimpan nominal yang benar-benar diterima dan diakui Admin.  
* Koreksi nominal tidak boleh menghapus nilai awal.  
* Bukti transfer disimpan pada penyimpanan file yang tidak dapat diakses publik secara langsung.  
* Sistem harus membedakan pengajuan bukti dengan transaksi dana yang benar-benar diterima agar satu transfer tidak dihitung lebih dari satu kali.

### **7.3 Relasi**

* `payments.order_id` → `orders.id`  
* `payment_transactions.payment_id` → `payments.id`  
* `payments.verified_by` → `users.id`  
* `payment_transactions.verified_by` → `users.id`

Struktur akhir perlu diselaraskan dengan rancangan database utama agar tidak terjadi duplikasi informasi status dan nominal.

### **7.4 Audit Log**

Aktivitas berikut dicatat pada Audit Log:

* Persetujuan pembayaran.  
* Penolakan bukti transfer.  
* Koreksi nominal.  
* Pencatatan transfer tambahan.  
* Perubahan status pembayaran.  
* Pencatatan pengembalian kelebihan pembayaran.  
* Pencatatan refund.  
* Perubahan metode pembayaran ongkir jika dilakukan Admin.

### **7.5 Retensi Bukti Pembayaran**

1. File bukti transfer disimpan selama 3 tahun.  
2. Masa penyimpanan dihitung berdasarkan waktu bukti transfer diterima sistem.  
3. Setelah masa penyimpanan berakhir, file dapat dihapus sesuai prosedur retensi data.  
4. Metadata transaksi dan riwayat verifikasi tetap mengikuti kebijakan penyimpanan data transaksi dan Audit Log.

## **8\. Authorization**

**Customer:**

* Melihat tagihan pembayaran milik sendiri.  
* Melihat informasi rekening dan instruksi transfer.  
* Mengunggah bukti transfer untuk Order miliknya.  
* Mengunggah bukti transfer pengganti sesuai ketentuan.  
* Melihat status dan riwayat pembayaran miliknya.

**Admin:**

* Melihat daftar pembayaran.  
* Melihat detail dan bukti transfer.  
* Memverifikasi pembayaran.  
* Menolak bukti transfer.  
* Mengoreksi nominal pembayaran.  
* Mencatat transfer tambahan.  
* Mengelola koordinasi pengembalian kelebihan pembayaran.  
* Melihat riwayat pembayaran.

**Owner:**

* Memiliki akses penuh terhadap pengelolaan pembayaran.  
* Memiliki akses terhadap Audit Log.  
* Dapat mengelola permission Admin melalui mekanisme RBAC.

Semua otorisasi harus divalidasi di backend, bukan hanya dengan menyembunyikan tombol di frontend.

## **9\. API / Server Actions**

Endpoint yang direncanakan:

**Customer:**

* `GET /api/v1/orders/{orderId}/payment`  
* `POST /api/v1/orders/{orderId}/payment/proof`  
* `GET /api/v1/orders/{orderId}/payment/history`

**Admin:**

* `GET /api/v1/admin/payments`  
* `GET /api/v1/admin/payments/{paymentId}`  
* `POST /api/v1/admin/payments/{paymentId}/verify`  
* `POST /api/v1/admin/payments/{paymentId}/reject`  
* `POST /api/v1/admin/payments/{paymentId}/record-additional-payment`  
* `POST /api/v1/admin/payments/{paymentId}/record-refund`

Endpoint tersebut merupakan rancangan awal. Implementasi dapat menggunakan CI4 Controller dan Server Actions sesuai arsitektur aplikasi.

## **10\. Notification**

Notifikasi dikirim melalui Notification Module.

**Kepada Customer:**

1. Bukti transfer berhasil diunggah.  
2. Pembayaran berhasil diverifikasi.  
3. Bukti transfer ditolak, disertai alasan.  
4. Pembayaran masih kurang.  
5. Instruksi pembayaran tambahan dari Admin.  
6. Pembayaran ongkir berhasil diverifikasi.  
7. Bukti pembayaran ongkir ditolak.  
8. Order dibatalkan karena tidak ada bukti pembayaran sampai batas waktu.

**Kepada Admin:**

1. Ada bukti transfer baru yang menunggu verifikasi.  
2. Ada bukti pembayaran ongkir baru yang menunggu verifikasi.  
3. Ada bukti transfer pengganti yang diunggah Customer.

Notifikasi kegagalan pengiriman tidak boleh membatalkan atau mengubah transaksi pembayaran yang telah berhasil disimpan.

## **11\. Edge Cases**

1. Customer mengunggah bukti transfer beberapa menit sebelum batas waktu pembayaran.  
2. Bukti transfer telah diunggah, tetapi Admin belum sempat memverifikasi hingga batas waktu terlewati.  
3. Bukti transfer ditolak setelah batas waktu pembayaran.  
4. Customer mengunggah bukti transfer pengganti ketika bukti sebelumnya masih menunggu verifikasi.  
5. Customer mengunggah bukti transfer pengganti setelah bukti sebelumnya ditolak.  
6. Nominal transfer berbeda dari nominal tagihan.  
7. Dana yang diterima lebih kecil daripada tagihan.  
8. Customer melakukan transfer tambahan untuk melunasi kekurangan.  
9. Customer melakukan transfer tambahan tanpa terlebih dahulu mengikuti instruksi Admin.  
10. Dana yang diterima lebih besar daripada tagihan.  
11. Customer mengunggah bukti transfer yang sama lebih dari satu kali.  
12. Admin lain telah memverifikasi pembayaran yang sedang dibuka.  
13. Customer melakukan transfer setelah Order dibatalkan.  
14. Customer membayar ongkir melalui transfer, tetapi bukti transfer tidak sesuai.  
15. Customer membayar ongkir COD, tetapi kurir gagal menagih atau menerima pembayaran.  
16. Order dibatalkan Admin setelah pembayaran produk berhasil.  
17. Pembayaran produk telah lunas, tetapi pembayaran ongkir melalui transfer belum selesai.  
18. Informasi rekening toko berubah setelah Order dibuat.  
19. Bukti transfer mencapai masa retensi 3 tahun dan harus dihapus sesuai prosedur.  
20. Customer mengklaim telah melakukan transfer, tetapi dana belum ditemukan pada mutasi rekening toko.

Untuk kasus nomor 18, informasi pembayaran yang sudah ditampilkan pada transaksi harus tetap dapat ditelusuri melalui snapshot atau versi informasi pembayaran yang digunakan saat transaksi dibuat. Perubahan rekening tidak boleh membuat riwayat instruksi pembayaran Order lama menjadi ambigu.

## **12\. Acceptance Criteria**

1. Customer dapat melihat informasi pembayaran produk setelah Order dibuat.  
2. Customer hanya dapat membayar melalui transfer bank pada tahap awal.  
3. Customer dapat menyalin nama bank, nomor rekening, nama pemilik rekening, nominal transfer, dan nomor Order secara terpisah.  
4. Nominal yang disalin berupa angka tanpa pemisah ribuan maupun simbol mata uang.  
5. Sistem menampilkan feedback setelah informasi berhasil disalin.  
6. Customer wajib mengunggah bukti transfer.  
7. Sistem mencatat waktu pengunggahan bukti.  
8. Sistem tidak membatalkan Order otomatis jika bukti telah diunggah sebelum tenggat, meskipun belum diverifikasi.  
9. Sistem membatalkan Order otomatis jika tidak ada bukti yang diunggah sampai tenggat pembayaran.  
10. Admin dapat menyetujui atau menolak bukti transfer.  
11. Admin dapat mengoreksi nominal berdasarkan dana yang diterima.  
12. Riwayat nominal awal dan hasil koreksi tetap tersimpan.  
13. Customer dapat mengunggah bukti pengganti ketika bukti sebelumnya masih menunggu verifikasi.  
14. Sistem tidak menimpa atau menghapus bukti transfer sebelumnya.  
15. Customer dapat melakukan transfer tambahan melalui koordinasi dengan Admin.  
16. Setiap transfer tambahan dapat dicatat dan diverifikasi secara terpisah.  
17. Status pembayaran menjadi Paid setelah total dana yang disetujui mencukupi tagihan.  
18. Kelebihan pembayaran dapat dicatat dan dikembalikan melalui koordinasi Admin dengan Customer.  
19. Pembayaran produk dan ongkir memiliki status terpisah.  
20. Pembayaran ongkir melalui transfer mengikuti proses unggah bukti dan verifikasi.  
21. Pembayaran ongkir COD tidak memerlukan verifikasi transfer oleh toko.  
22. Bukti transfer disimpan selama 3 tahun.  
23. Semua aktivitas penting Admin tercatat dalam Audit Log.  
24. Perubahan informasi rekening tidak menghilangkan informasi pembayaran yang berlaku pada transaksi lama.

## **13\. Open Questions**

Belum ada pertanyaan terbuka yang menghalangi rancangan awal modul Payment. Detail teknis seperti batas ukuran file, format file yang diizinkan, dan mekanisme penghapusan bukti setelah masa retensi akan ditetapkan pada tahap desain teknis dan implementasi.

&nbsp;