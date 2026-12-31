# **Modul Customer Account**

## **1\. Tujuan Modul**

Modul Customer Account mengelola informasi akun Customer setelah registrasi dan login, termasuk profil pribadi, alamat pengiriman, riwayat pesanan, keamanan akun, serta permintaan penghapusan akun.

Modul ini menyediakan tempat bagi Customer untuk mengelola informasi pribadinya secara mandiri dan mengakses fitur-fitur yang berkaitan dengan aktivitas belanja.

## **2\. Ruang Lingkup**

Modul ini mencakup:

* Pengelolaan profil Customer.  
* Perubahan email dan nomor HP.  
* Verifikasi keabsahan nomor HP secara manual melalui WhatsApp Admin.  
* Pengelolaan beberapa alamat pengiriman.  
* Penentuan alamat pengiriman default.  
* Akses riwayat dan detail pesanan.  
* Penampilan dan pengunduhan Invoice.  
* Pengaturan keamanan akun.  
* Pengelolaan TOTP dan recovery codes.  
* Pengajuan penghapusan akun.  
* Menu navigasi Customer Account.

Fitur autentikasi dasar, registrasi, login, dan pemulihan password tetap menjadi tanggung jawab Modul Authentication and Account.

## **3\. Business Rules**

### **3.1 Profil Customer**

1. Customer dapat melihat dan mengubah informasi profilnya.  
2. Informasi profil terdiri dari:  
   1. Nama lengkap.  
   2. Nomor HP.  
   3. Email.  
   4. Foto profil (opsional).  
3. Tanggal lahir dan jenis kelamin tidak wajib dikumpulkan.  
4. Email dan nomor HP harus unik jika diisi.  
5. Email tidak wajib selama Customer memiliki nomor HP.  
6. Perubahan informasi profil tidak mengubah snapshot transaksi yang sudah dibuat sebelumnya.

### **3.2 Perubahan Email dan Nomor HP**

1. Customer dapat mengubah email dan nomor HP melalui halaman Profil Saya.  
2. Setiap perubahan email atau nomor HP memerlukan konfirmasi password akun.  
3. Jika Customer telah mengaktifkan TOTP, Customer juga harus memasukkan kode TOTP yang valid.  
4. Tidak ada OTP otomatis melalui SMS atau WhatsApp pada tahap awal.  
5. Email dan nomor HP baru harus diperiksa agar tidak digunakan oleh akun lain.  
6. Perubahan disimpan dalam riwayat perubahan akun untuk kebutuhan audit.  
7. Sistem dapat memberikan notifikasi di dalam aplikasi setelah perubahan berhasil.  
8. Perubahan nomor HP tidak otomatis mengubah status verifikasi nomor HP menjadi `Verified`. Status verifikasi harus diperiksa kembali karena nomor yang baru belum tentu telah diverifikasi Admin.

### **3.3 Verifikasi Nomor HP**

1. Verifikasi nomor HP dilakukan secara manual oleh Admin melalui komunikasi WhatsApp.  
2. Verifikasi bersifat opsional dan tidak wajib dilakukan oleh Customer.  
3. Customer yang belum terverifikasi tetap dapat menggunakan seluruh fitur belanja, termasuk Checkout, pembayaran, dan penyelesaian Order.  
4. Status verifikasi tidak memengaruhi hak Customer untuk melakukan transaksi.  
5. Customer dapat mengajukan verifikasi melalui tombol **Verifikasi melalui WhatsApp**.  
6. Tombol menggunakan tautan `wa.me` menuju nomor WhatsApp resmi Admin.  
7. Sistem menyiapkan pesan yang berisi:  
   1. Nama Customer.  
   2. Nomor HP yang terdaftar pada akun.  
   3. Email akun jika tersedia.  
   4. Permintaan verifikasi nomor HP.  
8. Customer harus mengirim pesan tersebut secara manual melalui WhatsApp.  
9. Admin memeriksa kesesuaian nomor WhatsApp pengirim dengan nomor HP yang terdaftar.  
10. Jika pemeriksaan berhasil, Admin dapat mengubah status verifikasi menjadi `Verified` melalui Admin Platform.  
11. Admin tidak boleh menetapkan status `Verified` hanya berdasarkan isi pesan yang telah terisi otomatis.  
12. Sistem mencatat waktu dan Admin yang melakukan verifikasi.  
13. Jika nomor HP berubah, status verifikasi sebelumnya harus ditinjau ulang dan dikembalikan menjadi `Unverified` sampai nomor baru diperiksa.

Status verifikasi:

| Status | Keterangan |
| :---- | :---- |
| `Unverified` | Nomor HP belum diverifikasi oleh Admin. |
| `Verified` | Nomor HP telah diperiksa dan disetujui oleh Admin. |

### **3.4 Pengelolaan Alamat**

1. Customer dapat menyimpan lebih dari satu alamat pengiriman.  
2. Customer dapat menambah, melihat, mengubah, dan menghapus alamat.  
3. Setiap alamat dapat memiliki label, misalnya Rumah, Kantor, atau nama penerima.  
4. Informasi alamat mencakup:  
   1. Nama penerima.  
   2. Nomor HP penerima.  
   3. Provinsi.  
   4. Kota/Kabupaten.  
   5. Kecamatan.  
   6. Kelurahan/Desa jika diperlukan.  
   7. Kode pos.  
   8. Detail alamat dan patokan.  
5. Customer harus memiliki satu alamat default jika memiliki alamat tersimpan.  
6. Customer dapat mengganti alamat default.  
7. Jika alamat default dihapus sementara alamat lain masih tersedia, sistem harus meminta Customer memilih alamat default pengganti.  
8. Jika seluruh alamat dihapus, Customer tidak memiliki alamat default sampai menambahkan alamat baru.  
9. Alamat yang digunakan pada Checkout disimpan ke akun Customer jika merupakan alamat baru atau hasil perubahan.  
10. Alamat pada Order disimpan sebagai snapshot transaksi dan tidak berubah ketika alamat pada akun diedit atau dihapus.  
11. Perubahan alamat akun tidak boleh mengubah alamat pada Order yang sudah dibuat.

### **3.5 Riwayat Pesanan**

1. Customer dapat melihat seluruh riwayat Order miliknya.  
2. Riwayat mencakup Order aktif, selesai, dan dibatalkan.  
3. Customer dapat membuka detail setiap Order.  
4. Detail Order menampilkan informasi:  
   1. Nomor Order.  
   2. Tanggal transaksi.  
   3. Daftar produk dan kuantitas.  
   4. Harga dan diskon.  
   5. Total pembayaran produk.  
   6. Informasi pembayaran.  
   7. Informasi pengiriman dan ongkir.  
   8. Status Order.  
   9. Invoice.  
5. Informasi transaksi mengikuti snapshot yang tersimpan pada Order.  
6. Customer tidak dapat mengubah detail transaksi melalui halaman riwayat pesanan.  
7. Customer dapat mengunduh Invoice dalam format PDF saat diperlukan.  
8. File PDF Invoice dibuat secara dinamis ketika diminta dan tidak disimpan sebagai file permanen.  
9. Riwayat Order tetap tersedia sesuai kebijakan retensi data dan ketentuan yang berlaku.

### **3.6 Keamanan Akun**

1. Customer dapat mengubah password dengan memasukkan password lama.  
2. Customer dapat mengaktifkan dan menonaktifkan TOTP.  
3. TOTP bersifat opsional bagi Customer.  
4. Customer yang mengaktifkan TOTP wajib menggunakan kode TOTP ketika melakukan autentikasi tambahan sesuai kebijakan keamanan sistem.  
5. Customer dapat melihat dan memperbarui recovery codes.  
6. Recovery codes hanya dapat digunakan satu kali.  
7. Sistem tidak menampilkan kembali recovery codes lama setelah proses aktivasi atau pembaruan selesai.  
8. Pengelolaan daftar sesi login dan penghentian sesi dari perangkat lain belum termasuk fitur tahap awal.  
9. Customer tetap dapat melakukan logout dari perangkat yang sedang digunakan.

### **3.7 Penghapusan Akun**

1. Customer dapat mengajukan permintaan penghapusan akun.  
2. Permintaan dapat diajukan melalui Admin atau kanal bantuan yang disediakan toko.  
3. Penghapusan akun tidak langsung menghapus data secara permanen dari database.  
4. Setelah permintaan disetujui, Admin mengubah status akun menjadi `deleted`.  
5. Akun berstatus `deleted` tidak dapat digunakan untuk login atau melakukan transaksi.  
6. Sebelum menyetujui permintaan, Admin harus memeriksa apakah masih ada:  
   1. Order yang belum selesai.  
   2. Kewajiban pembayaran.  
   3. Proses refund atau pengembalian dana.  
   4. Kewajiban transaksi lain yang belum diselesaikan.  
7. Permintaan penghapusan dapat ditunda sampai seluruh kewajiban transaksi selesai.  
8. Data transaksi dan catatan keuangan yang wajib disimpan tetap dipertahankan sesuai ketentuan retensi yang berlaku.  
9. Penghapusan permanen atau anonimisasi data pribadi dilakukan oleh Admin sesuai kebijakan retensi dan ketentuan yang berlaku.  
10. Perubahan status akun dan tindakan penghapusan harus tercatat dalam Audit Log.

### **3.8 Notifikasi**

1. Notifikasi transaksi dikelola oleh Modul Notification.  
2. Modul Customer Account hanya menyediakan akses terhadap pengaturan akun dan informasi notifikasi yang relevan.  
3. Tidak ada fitur notifikasi promosi pada tahap awal.  
4. Tidak diperlukan pengaturan preferensi notifikasi promosi.

## **4\. User Flow**

### **4.1 Mengelola Profil**

1. Customer membuka menu Akun.  
2. Customer memilih Profil Saya.  
3. Sistem menampilkan informasi profil.  
4. Customer mengubah data yang diperlukan.  
5. Jika mengubah email atau nomor HP, Customer memasukkan password dan kode TOTP jika TOTP telah diaktifkan.  
6. Sistem memvalidasi data.  
7. Jika valid, sistem menyimpan perubahan dan mencatat riwayatnya.  
8. Sistem menampilkan informasi bahwa perubahan berhasil.

### **4.2 Verifikasi Nomor HP**

1. Customer membuka menu Profil Saya atau bagian verifikasi akun.  
2. Sistem menampilkan status verifikasi nomor HP.  
3. Jika status masih `Unverified`, sistem menyediakan tombol **Verifikasi melalui WhatsApp**.  
4. Customer menekan tombol tersebut.  
5. Sistem membuka WhatsApp melalui tautan `wa.me` dengan pesan yang telah disiapkan.  
6. Customer memeriksa dan mengirim pesan kepada Admin.  
7. Admin memeriksa nomor WhatsApp pengirim dan mencocokkannya dengan nomor HP yang terdaftar.  
8. Jika sesuai, Admin membuka data Customer di Admin Platform.  
9. Admin mengubah status menjadi `Verified`.  
10. Sistem mencatat waktu dan Admin yang melakukan verifikasi.  
11. Customer dapat melihat status verifikasi terbaru pada halaman profil.

### **4.3 Mengelola Alamat**

1. Customer membuka menu Alamat Saya.  
2. Sistem menampilkan daftar alamat tersimpan.  
3. Customer dapat menambahkan alamat baru, mengubah alamat, atau menghapus alamat.  
4. Customer dapat menetapkan salah satu alamat sebagai alamat default.  
5. Sistem memvalidasi data alamat.  
6. Sistem menyimpan perubahan.  
7. Sistem memperbarui alamat default jika diperlukan.

### **4.4 Melihat Riwayat Pesanan**

1. Customer membuka menu Pesanan Saya.  
2. Sistem menampilkan daftar Order milik Customer.  
3. Customer dapat mencari atau memfilter Order berdasarkan status dan periode.  
4. Customer memilih salah satu Order.  
5. Sistem menampilkan detail transaksi.  
6. Customer dapat melihat Invoice.  
7. Customer dapat meminta pengunduhan Invoice dalam format PDF.  
8. Sistem menghasilkan PDF berdasarkan data transaksi yang tersimpan.

### **4.5 Mengelola Keamanan Akun**

1. Customer membuka menu Keamanan Akun.  
2. Sistem menampilkan opsi pengaturan password dan TOTP.  
3. Customer dapat mengubah password dengan memasukkan password lama.  
4. Customer dapat mengaktifkan TOTP melalui proses pemindaian QR code.  
5. Sistem menyediakan recovery codes setelah aktivasi berhasil.  
6. Customer dapat menonaktifkan TOTP dengan autentikasi ulang sesuai kebijakan keamanan.  
7. Customer dapat memperbarui recovery codes melalui proses autentikasi ulang.

### **4.6 Mengajukan Penghapusan Akun**

1. Customer menghubungi Admin atau membuka kanal bantuan untuk mengajukan penghapusan akun.  
2. Admin mencatat permintaan.  
3. Admin memeriksa kewajiban transaksi dan ketentuan retensi data.  
4. Jika belum memenuhi syarat, Admin menginformasikan alasan penundaan.  
5. Jika memenuhi syarat, Admin mengubah status akun menjadi `deleted`.  
6. Sistem menolak login menggunakan akun tersebut.  
7. Penghapusan permanen atau anonimisasi data ditangani Admin sesuai kebijakan yang berlaku.

## **5\. UI/UX**

### **5.1 Halaman**

Halaman Customer Account meliputi:

**1\. Profil Saya**

* Informasi nama lengkap.  
* Nomor HP.  
* Email.  
* Foto profil.  
* Status verifikasi nomor HP.  
* Tombol Verifikasi melalui WhatsApp.

**2\. Alamat Saya**

* Daftar alamat tersimpan.  
* Form tambah dan edit alamat.  
* Penanda alamat default.  
* Tombol hapus alamat.

**3\. Pesanan Saya**

* Daftar riwayat Order.  
* Filter status dan periode.  
* Detail Order.  
* Informasi Invoice.  
* Tombol unduh Invoice PDF.

**4\. Wishlist Saya**

* Akses menuju fitur Wishlist yang dikelola Modul Wishlist.

**5\. Keamanan Akun**

* Pengaturan password.  
* Aktivasi dan penonaktifan TOTP.  
* Pengelolaan recovery codes.

**6\. Bantuan**

* Informasi kontak dan kanal bantuan toko.

**7\. Logout**

* Keluar dari akun pada perangkat yang sedang digunakan.

### **5.2 Layout**

Halaman Customer Account menggunakan layout yang sederhana dan mudah dipahami.

Pada perangkat mobile, menu Akun ditampilkan sebagai navigasi utama dengan daftar menu yang mudah diakses.

Pada perangkat desktop, halaman dapat menggunakan sidebar navigasi di sebelah kiri dan area konten di sebelah kanan.

Menu Akun pada Customer Platform:

* Profil Saya.  
* Alamat Saya.  
* Pesanan Saya.  
* Wishlist Saya.  
* Keamanan Akun.  
* Bantuan.  
* Logout.

### **5.3 Komponen**

Komponen yang digunakan:

* Form profil Customer.  
* Avatar atau foto profil.  
* Status badge verifikasi nomor HP.  
* Tombol Verifikasi melalui WhatsApp.  
* Form alamat.  
* Address card.  
* Penanda alamat default.  
* Order card atau tabel riwayat Order.  
* Filter status dan tanggal.  
* Invoice preview.  
* Tombol unduh Invoice.  
* Form perubahan password.  
* Komponen aktivasi TOTP.  
* Tampilan recovery codes.  
* Dialog konfirmasi untuk tindakan penting.

### **5.4 Interaksi**

* Customer dapat menyimpan perubahan profil.  
* Customer dapat memulai verifikasi nomor HP melalui WhatsApp.  
* Customer dapat mengelola beberapa alamat.  
* Customer dapat mengganti alamat default.  
* Customer dapat membuka detail Order.  
* Customer dapat mengunduh Invoice saat diperlukan.  
* Customer dapat mengelola password dan TOTP.  
* Customer dapat mengakses kanal bantuan untuk mengajukan penghapusan akun.  
* Sistem memberikan konfirmasi sebelum penghapusan alamat atau tindakan keamanan yang penting.

### **5.5 Responsive Behavior**

1. Seluruh halaman Customer Account menggunakan pendekatan mobile-first.  
2. Form harus mudah digunakan pada layar ponsel.  
3. Daftar alamat dan Order menggunakan card pada layar kecil.  
4. Tabel riwayat dapat berubah menjadi card atau menggunakan horizontal scrolling jika diperlukan.  
5. Tombol utama harus mudah dijangkau dan nyaman digunakan dengan sentuhan.  
6. Navigasi desktop menggunakan sidebar atau layout lain yang konsisten dengan Global UI/UX.

## **6\. Backend Logic**

### **6.1 Proses**

**Pengelolaan Profil**

* Backend mengambil data profil berdasarkan Customer yang sedang login.  
* Backend memvalidasi perubahan data.  
* Perubahan email atau nomor HP memerlukan autentikasi ulang menggunakan password dan TOTP jika telah diaktifkan.  
* Sistem memeriksa keunikan email dan nomor HP.  
* Sistem menyimpan perubahan dan mencatat riwayatnya.

**Verifikasi Nomor HP**

* Backend menyediakan data yang diperlukan untuk membentuk pesan WhatsApp.  
* Tautan WhatsApp menggunakan nomor resmi Admin yang dikonfigurasi pada pengaturan toko.  
* Pesan otomatis berisi nama, nomor HP, email jika tersedia, dan permintaan verifikasi.  
* Sistem tidak menganggap pembukaan atau pengiriman pesan WhatsApp sebagai bukti verifikasi.  
* Admin melakukan pemeriksaan manual.  
* Setelah disetujui, backend mengubah status verifikasi dan mencatat `verified_at` serta `verified_by`.

**Pengelolaan Alamat**

* Backend mengambil alamat berdasarkan Customer yang sedang login.  
* Backend memvalidasi alamat baru dan perubahan alamat.  
* Backend memastikan hanya ada satu alamat default untuk setiap Customer.  
* Jika alamat default dihapus, sistem meminta penetapan alamat pengganti apabila masih ada alamat lain.  
* Perubahan alamat akun tidak mengubah snapshot alamat Order.

**Riwayat Order dan Invoice**

* Backend mengambil Order berdasarkan kepemilikan Customer.  
* Backend menampilkan detail transaksi berdasarkan snapshot Order.  
* Backend menghasilkan Invoice PDF berdasarkan data transaksi yang tersimpan.  
* PDF dibuat saat diminta dan tidak disimpan secara permanen.

**Keamanan Akun**

* Backend memvalidasi password lama sebelum perubahan password.  
* Backend mengelola aktivasi, penonaktifan, dan pembaruan TOTP.  
* Recovery codes disimpan dalam bentuk hash.  
* Setiap recovery code hanya dapat digunakan satu kali.

**Penghapusan Akun**

* Admin memeriksa kewajiban transaksi dan status Order.  
* Jika memenuhi syarat, Admin mengubah status akun menjadi `deleted`.  
* Sistem menolak autentikasi akun tersebut.  
* Penghapusan permanen atau anonimisasi data dilakukan secara terpisah sesuai kebijakan retensi.

### **6.2 Validasi**

* Customer hanya dapat mengubah profil miliknya sendiri.  
* Email dan nomor HP harus unik.  
* Email boleh kosong jika nomor HP tersedia.  
* Perubahan email dan nomor HP memerlukan password yang valid.  
* Jika TOTP aktif, kode TOTP harus valid.  
* Nomor WhatsApp Admin harus berasal dari konfigurasi resmi toko.  
* Status `Verified` hanya dapat diberikan oleh Admin yang memiliki permission terkait.  
* Customer tidak dapat mengubah status verifikasi sendiri.  
* Customer hanya dapat mengakses alamat dan Order miliknya.  
* Satu Customer hanya boleh memiliki satu alamat default.  
* Alamat yang sedang digunakan pada Order tidak boleh mengubah snapshot transaksi.  
* Invoice hanya dapat diunduh oleh pemilik Order atau pihak Admin yang berwenang.  
* Akun berstatus `deleted` tidak dapat login.  
* Permintaan penghapusan tidak boleh disetujui jika masih ada kewajiban transaksi yang belum selesai.

### **6.3 Status dan Transisi**

**Status Verifikasi Nomor HP**

| Status | Keterangan |
| :---- | :---- |
| `Unverified` | Nomor HP belum diverifikasi Admin. |
| `Verified` | Nomor HP sudah diperiksa dan disetujui Admin. |

Transisi:

Unverified

&nbsp;&nbsp;&nbsp;&nbsp;\|

&nbsp;&nbsp;&nbsp;&nbsp;\| Admin berhasil memverifikasi

&nbsp;&nbsp;&nbsp;&nbsp;v

Verified

&nbsp;&nbsp;&nbsp;&nbsp;\|

&nbsp;&nbsp;&nbsp;&nbsp;\| Nomor HP berubah

&nbsp;&nbsp;&nbsp;&nbsp;v

Unverified

&nbsp;

Status verifikasi tidak memengaruhi status transaksi Customer.

**Status Akun**

Status akun mengikuti pengelolaan Authentication and Account. Modul Customer Account menggunakan status `deleted` sebagai penanda akun yang sudah dinonaktifkan melalui proses penghapusan.

### **6.4 Error Handling**

* Jika data profil tidak valid, sistem menampilkan pesan kesalahan pada field terkait.  
* Jika email atau nomor HP sudah digunakan akun lain, sistem menolak perubahan.  
* Jika password atau kode TOTP tidak valid, sistem menolak perubahan data sensitif.  
* Jika alamat default dihapus sementara masih ada alamat lain, sistem meminta penetapan alamat pengganti.  
* Jika Customer mencoba mengakses Order milik akun lain, sistem menolak permintaan.  
* Jika pembuatan Invoice PDF gagal, sistem menampilkan pesan bahwa dokumen belum dapat dihasilkan dan Customer dapat mencoba kembali.  
* Jika TOTP gagal diaktifkan, sistem tidak mengubah status keamanan akun.  
* Jika akun sudah berstatus `deleted`, sistem menolak proses login.  
* Jika penghapusan akun belum dapat disetujui karena masih ada transaksi berjalan, Admin dapat menunda permintaan.

## **7\. Database Interaction**

Tabel utama yang digunakan:

### **7.1 `users`**

Menyimpan informasi dasar akun Customer.

Kolom yang relevan:

* `id`  
* `name`  
* `email` (nullable)  
* `phone`  
* `profile_photo`  
* `account_status`  
* `created_at`  
* `updated_at`  
* `deleted_at` (nullable)

Detail struktur mengikuti dokumen Database and Relationships serta Modul Authentication and Account.

### **7.2 `customer_profiles`**

Jika diperlukan sebagai pemisahan data profil Customer dari data autentikasi, tabel ini dapat menyimpan informasi tambahan profil.

Penggunaan tabel ini mengikuti keputusan struktur database utama agar tidak terjadi duplikasi data profil.

### **7.3 `customer_addresses`**

Menyimpan beberapa alamat pengiriman milik Customer.

Kolom yang direncanakan:

* `id`  
* `user_id`  
* `label`  
* `recipient_name`  
* `recipient_phone`  
* `province`  
* `city`  
* `district`  
* `subdistrict`  
* `postal_code`  
* `address_detail`  
* `is_default`  
* `created_at`  
* `updated_at`

Relasi:

* `user_id` berelasi dengan `users.id`.

Sistem harus memastikan hanya ada satu alamat default per Customer.

### **7.4 `customer_phone_verifications`**

Menyimpan status verifikasi nomor HP Customer.

Kolom yang direncanakan:

* `id`  
* `user_id`  
* `phone_number`  
* `verification_status`  
* `verified_at`  
* `verified_by`  
* `created_at`  
* `updated_at`

Keterangan:

* `user_id` berelasi dengan `users.id`.  
* `phone_number` menyimpan nomor yang diverifikasi.  
* `verification_status` menggunakan `Unverified` atau `Verified`.  
* `verified_at` mencatat waktu verifikasi.  
* `verified_by` berelasi dengan Admin yang melakukan verifikasi.  
* Jika nomor HP berubah, status verifikasi harus direset.

Implementasi akhir dapat disesuaikan dengan struktur tabel profil dan autentikasi agar tidak menyimpan status yang sama di beberapa tempat.

### **7.5 `customer_account_deletion_requests`**

Menyimpan permintaan penghapusan akun.

Kolom yang direncanakan:

* `id`  
* `user_id`  
* `request_status`  
* `requested_at`  
* `reviewed_by`  
* `reviewed_at`  
* `approved_at`  
* `notes`  
* `created_at`  
* `updated_at`

Status permintaan dapat mencakup:

* `Pending`  
* `Approved`  
* `Rejected`  
* `Cancelled`

Tabel ini digunakan untuk mencatat proses permintaan dan keputusan Admin.

### **7.6 Tabel Terkait**

Modul ini juga berinteraksi dengan:

* `orders`  
* `invoices`  
* `wishlists`  
* `users`  
* `roles`  
* `audit_logs`

Struktur detail tabel autentikasi, TOTP, recovery codes, Order, Invoice, dan Wishlist tetap mengikuti dokumen modul masing-masing dan dokumen Database and Relationships.

## **8\. Authorization**

**Customer**

* Dapat melihat dan mengubah profil miliknya sendiri.  
* Dapat mengelola alamat miliknya sendiri.  
* Dapat melihat riwayat dan detail Order miliknya sendiri.  
* Dapat mengunduh Invoice milik Order sendiri.  
* Dapat mengelola password dan TOTP miliknya sendiri.  
* Dapat mengajukan penghapusan akun.  
* Tidak dapat mengubah status verifikasi nomor HP secara langsung.

**Admin**

* Dapat melihat profil Customer sesuai permission.  
* Dapat memverifikasi nomor HP Customer.  
* Dapat melihat dan menangani permintaan penghapusan akun.  
* Dapat mengubah status akun menjadi `deleted` sesuai permission.  
* Tidak boleh menghapus riwayat transaksi yang wajib dipertahankan.

**Owner**

* Memiliki akses sesuai role dan permission yang ditetapkan.  
* Dapat mengelola verifikasi dan penghapusan akun sesuai kewenangan.  
* Dapat mengakses audit log terkait perubahan akun.

## **9\. API / Server Actions**

Endpoint yang direncanakan:

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| `GET` | `/api/v1/customer/profile` | Melihat profil Customer. |
| `PUT` | `/api/v1/customer/profile` | Memperbarui profil Customer. |
| `GET` | `/api/v1/customer/addresses` | Melihat daftar alamat. |
| `POST` | `/api/v1/customer/addresses` | Menambahkan alamat. |
| `PUT` | `/api/v1/customer/addresses/{id}` | Mengubah alamat. |
| `DELETE` | `/api/v1/customer/addresses/{id}` | Menghapus alamat. |
| `PUT` | `/api/v1/customer/addresses/{id}/default` | Menetapkan alamat default. |
| `GET` | `/api/v1/customer/orders` | Melihat riwayat Order. |
| `GET` | `/api/v1/customer/orders/{id}` | Melihat detail Order. |
| `GET` | `/api/v1/customer/orders/{id}/invoice` | Menghasilkan dan mengunduh Invoice PDF. |
| `POST` | `/api/v1/customer/profile/whatsapp-verification-link` | Mendapatkan tautan WhatsApp verifikasi nomor HP. |
| `POST` | `/api/v1/admin/customers/{id}/verify-phone` | Memverifikasi nomor HP Customer. |
| `POST` | `/api/v1/customer/account-deletion-requests` | Membuat permintaan penghapusan akun. |
| `GET` | `/api/v1/customer/security` | Melihat pengaturan keamanan akun. |
| `PUT` | `/api/v1/customer/security/password` | Mengubah password. |

Endpoint TOTP dan recovery codes mengikuti Modul Authentication and Account.

Seluruh endpoint wajib menerapkan autentikasi, otorisasi, validasi kepemilikan data, dan audit sesuai kebutuhan.

## **10\. Notification**

Notifikasi transaksi dan keamanan dikelola melalui Modul Notification.

Notifikasi yang relevan:

| Pemicu | Penerima | Informasi |
| :---- | :---- | :---- |
| Profil berhasil diubah | Customer | Informasi perubahan profil. |
| Nomor HP berhasil diverifikasi | Customer | Status nomor HP telah terverifikasi. |
| Password berhasil diubah | Customer | Informasi perubahan password. |
| TOTP diaktifkan atau dinonaktifkan | Customer | Informasi perubahan keamanan akun. |
| Permintaan penghapusan akun diterima | Customer | Konfirmasi permintaan. |
| Permintaan penghapusan ditunda atau ditolak | Customer | Informasi alasan dan tindak lanjut. |
| Akun berhasil dinonaktifkan | Customer | Konfirmasi status akun jika kanal komunikasi masih tersedia. |

Tidak ada notifikasi promosi pada tahap awal.

## **11\. Edge Cases**

1. **Customer tidak memiliki email:** Customer tetap dapat menggunakan akun selama nomor HP tersedia.  
2. **Customer belum memverifikasi nomor HP:** Customer tetap dapat bertransaksi tanpa pembatasan.  
3. **Nomor HP berubah:** Status verifikasi nomor HP direset menjadi `Unverified`.  
4. **Email atau nomor HP sudah digunakan akun lain:** Sistem menolak perubahan.  
5. **Customer menghapus alamat default:** Sistem meminta Customer menetapkan alamat lain sebagai default jika masih ada alamat tersimpan.  
6. **Customer menghapus seluruh alamat:** Customer harus menambahkan alamat baru saat membutuhkan pengiriman.  
7. **Alamat akun berubah setelah Order dibuat:** Snapshot alamat pada Order tidak berubah.  
8. **Customer mengunduh Invoice berulang kali:** Sistem menghasilkan PDF baru dari data transaksi yang sama tanpa menyimpan salinan permanen.  
9. **Customer lupa password:** Proses pemulihan mengikuti Modul Authentication and Account.  
10. **Customer kehilangan perangkat TOTP:** Pemulihan mengikuti mekanisme recovery codes dan kebijakan keamanan akun.  
11. **Customer mengajukan penghapusan saat masih ada Order aktif:** Permintaan ditunda sampai kewajiban transaksi selesai.  
12. **Customer dengan akun `deleted` mencoba login:** Sistem menolak autentikasi.  
13. **Admin memverifikasi nomor HP yang ternyata berbeda:** Admin tidak boleh menyetujui verifikasi sebelum identitas nomor diperiksa kembali.  
14. **Tautan WhatsApp gagal dibuka:** Customer tetap dapat menghubungi Admin melalui nomor WhatsApp resmi yang ditampilkan pada halaman bantuan.

## **12\. Acceptance Criteria**

* \[ \] Customer dapat melihat dan mengubah nama, nomor HP, email, dan foto profil.  
* \[ \] Email boleh kosong jika nomor HP tersedia.  
* \[ \] Perubahan email atau nomor HP memerlukan password dan TOTP jika diaktifkan.  
* \[ \] Email dan nomor HP harus unik.  
* \[ \] Customer dapat mengajukan verifikasi nomor HP melalui WhatsApp.  
* \[ \] Pesan WhatsApp disiapkan dengan informasi nama, nomor HP, dan email jika tersedia.  
* \[ \] Admin dapat memverifikasi nomor HP melalui Admin Platform.  
* \[ \] Status verifikasi tercatat beserta waktu dan Admin yang melakukan verifikasi.  
* \[ \] Verifikasi nomor HP bersifat opsional.  
* \[ \] Customer yang belum terverifikasi tetap dapat melakukan seluruh proses transaksi.  
* \[ \] Customer dapat menyimpan beberapa alamat.  
* \[ \] Customer dapat menetapkan satu alamat default.  
* \[ \] Snapshot alamat Order tidak berubah ketika alamat akun diedit atau dihapus.  
* \[ \] Customer dapat melihat seluruh riwayat Order, termasuk Order yang dibatalkan.  
* \[ \] Customer dapat melihat detail Order.  
* \[ \] Customer dapat mengunduh Invoice PDF saat diperlukan.  
* \[ \] Invoice PDF dibuat saat diminta dan tidak disimpan secara permanen.  
* \[ \] Customer dapat mengubah password.  
* \[ \] Customer dapat mengaktifkan dan menonaktifkan TOTP.  
* \[ \] Customer dapat melihat dan memperbarui recovery codes.  
* \[ \] Customer dapat mengajukan penghapusan akun.  
* \[ \] Admin dapat mengubah status akun menjadi `deleted` setelah pemeriksaan.  
* \[ \] Akun berstatus `deleted` tidak dapat login.  
* \[ \] Data transaksi yang wajib disimpan tetap dipertahankan.  
* \[ \] Seluruh perubahan penting tercatat dalam audit log.

## **13\. Open Questions**

Tidak ada pertanyaan terbuka yang menghalangi implementasi tahap awal.

Pengembangan berikutnya yang dapat dipertimbangkan:

* Pengelolaan sesi login dan perangkat.  
* Penghentian sesi login dari perangkat lain.  
* Verifikasi email melalui tautan otomatis.  
* Integrasi layanan OTP jika kebutuhan dan anggaran sudah tersedia.  
* Pengelolaan penghapusan permanen atau anonimisasi data sesuai kebijakan retensi.

&nbsp;