# **Modul Notification**

## **1\. Tujuan Modul**

Modul Notification bertujuan menyediakan sistem notifikasi untuk Customer dan Admin agar setiap pihak memperoleh informasi mengenai aktivitas, perubahan status, dan hal-hal penting yang membutuhkan perhatian.

Pada tahap awal, sistem menggunakan **In-App Notification** yang tersimpan di database dan ditampilkan melalui Customer Platform maupun Admin Platform.

Push Notification melalui Firebase Cloud Messaging (FCM) direncanakan sebagai pengembangan berikutnya, terutama untuk mendukung pengalaman penggunaan PWA.

## **2\. Ruang Lingkup**

Modul ini mencakup:

1. Pembuatan dan penyimpanan notifikasi.  
2. Penampilan notifikasi pada Customer Platform dan Admin Platform.  
3. Pengelolaan status dibaca dan belum dibaca.  
4. Pengelolaan daftar notifikasi.  
5. Pengaturan masa penyimpanan notifikasi.  
6. Pengelolaan template notifikasi oleh sistem.  
7. Pencegahan notifikasi duplikat.  
8. Pencatatan kegagalan dan mekanisme retry.  
9. Persiapan arsitektur untuk Push Notification melalui FCM.

Modul ini tidak mencakup:

* Pengiriman email otomatis.  
* Pengiriman WhatsApp otomatis.  
* Push Notification pada tahap implementasi awal.  
* Notifikasi promosi dan marketing.  
* Pengelolaan konten Terms, FAQ, dan Footer.  
* Audit Log aktivitas Admin.

## **3\. Business Rules**

### **3.1 Channel Notification**

**Status: Disepakati**

Channel notifikasi dibagi menjadi:

| Channel | Tahap Implementasi | Keterangan |
| :---- | :---- | :---- |
| In-App Notification | Tahap awal | Notifikasi disimpan di database dan ditampilkan dalam aplikasi. |
| Push Notification | Pengembangan berikutnya | Menggunakan Firebase Cloud Messaging (FCM) untuk PWA. |
| Email | Belum direncanakan | Tidak digunakan pada tahap awal. |
| WhatsApp | Tidak otomatis | Komunikasi dilakukan secara manual melalui Admin. |

In-App Notification merupakan sumber utama notifikasi dalam sistem pada tahap awal.

Push Notification nantinya berfungsi sebagai channel tambahan, bukan pengganti In-App Notification.

### **3.2 Customer Notification Triggers**

**Status: Disepakati**

Sistem mengirimkan notifikasi kepada Customer ketika terjadi peristiwa berikut.

| Kategori | Trigger |
| :---- | :---- |
| Authentication | Registrasi berhasil. |
| Authentication | Perubahan penting pada keamanan akun. |
| Preorder | Reservasi Preorder berhasil dibuat. |
| Preorder | Buku Preorder sudah tersedia dan dialokasikan untuk Customer. |
| Preorder | Pengingat batas waktu pengambilan alokasi pada hari ke-0, ke-7, dan ke-12. |
| Preorder | Masa berlaku alokasi Preorder berakhir. |
| Checkout & Orders | Order berhasil dibuat. |
| Checkout & Orders | Order dibatalkan. |
| Payment | Tagihan pembayaran tersedia. |
| Payment | Bukti transfer berhasil diunggah. |
| Payment | Pembayaran berhasil diverifikasi. |
| Payment | Bukti pembayaran ditolak. |
| Payment | Pembayaran kurang dari jumlah yang seharusnya. |
| Shipping | Nomor resi pengiriman tersedia. |
| Shipping | Pengiriman berstatus Delivered. |
| Shipping | Order berstatus Completed. |
| Customer Account | Verifikasi nomor WhatsApp berhasil. |
| Customer Account | Perubahan penting pada akun Customer. |

Catatan:

* Notifikasi pengadaan barang dari Supplier atau Penerbit tidak dikirimkan kepada Customer.  
* Notifikasi Preorder mengikuti jadwal dan aturan pada Modul Reservasi Preorder.  
* Notifikasi pembayaran mengikuti status pada Modul Payment.  
* Notifikasi pengiriman mengikuti status pada Modul Shipping & Delivery.  
* Notifikasi Completed mengikuti sumber penyelesaian Order, baik konfirmasi Customer maupun penyelesaian otomatis oleh sistem.

Untuk notifikasi ketika buku Preorder tersedia, gunakan teks:

"Pesanan Preorder kamu sudah tersedia dan siap dilanjutkan ke pembayaran."

### **3.3 Admin Notification Triggers**

**Status: Disepakati**

Sistem mengirimkan notifikasi kepada Admin yang memiliki kewenangan terkait ketika terjadi aktivitas berikut:

1. Order baru dibuat.  
2. Bukti pembayaran baru diunggah dan membutuhkan verifikasi.  
3. Customer mengajukan permintaan penghapusan akun.  
4. Customer mengajukan verifikasi nomor WhatsApp.  
5. Terdapat aktivitas Preorder yang membutuhkan penanganan atau tindak lanjut pengadaan.  
6. Terdapat kondisi stok yang membutuhkan perhatian Admin.

Penerima notifikasi ditentukan berdasarkan role dan permission.

Notifikasi Admin harus diberikan kepada pihak yang relevan agar tidak menimbulkan notifikasi berlebihan kepada seluruh Admin.

### **3.4 In-App Notification Behaviour**

**Status: Disepakati**

Customer Platform dan Admin Platform menyediakan komponen notifikasi masing-masing.

Perilaku notifikasi:

1. Ikon lonceng ditampilkan pada area header.  
2. Badge menampilkan jumlah notifikasi yang belum dibaca.  
3. Customer atau Admin dapat membuka daftar notifikasi terbaru.  
4. Pengguna dapat membuka notifikasi untuk menuju halaman terkait.  
5. Pengguna dapat menandai satu notifikasi sebagai sudah dibaca.  
6. Pengguna dapat menandai seluruh notifikasi sebagai sudah dibaca.  
7. Tersedia halaman All Notifications untuk melihat daftar notifikasi secara lebih lengkap.  
8. Notifikasi yang sudah dibaca tetap dapat dibuka kembali selama masih berada dalam masa penyimpanan.

Notifikasi yang mengarah ke data transaksi harus memastikan pengguna memiliki akses terhadap data tersebut.

### **3.5 Notification Retention**

**Status: Disepakati**

Ketentuan penyimpanan:

* Notifikasi yang sudah dibaca disimpan selama 1 tahun.  
* Notifikasi yang belum dibaca tidak dihapus secara otomatis.  
* Penghapusan notifikasi yang sudah melewati masa penyimpanan dilakukan oleh proses pemeliharaan sistem.

Notifikasi tidak menggantikan:

* Order History sebagai riwayat transaksi Customer.  
* Audit Log sebagai catatan aktivitas dan perubahan yang dilakukan Admin.

### **3.6 Notification Preferences**

**Status: Disepakati**

Pada tahap awal:

* Customer tidak memiliki pengaturan preferensi notifikasi.  
* Notifikasi transaksi dan keamanan yang penting tidak dapat dinonaktifkan.  
* Tidak ada notifikasi promosi atau marketing.  
* Admin menerima notifikasi berdasarkan role dan permission yang dimiliki.

### **3.7 Notification Templates**

**Status: Disepakati**

Template notifikasi dikelola secara terpusat oleh sistem.

Template dapat menggunakan variabel dinamis, misalnya:

* Nama Customer.  
* Nomor Order.  
* Nomor Preorder.  
* Nominal pembayaran.  
* Nomor resi.  
* Status transaksi.

Contoh:

"Pembayaran untuk Order {order\_number} telah berhasil diverifikasi."

Template tidak perlu menyediakan editor khusus pada Admin Platform di tahap awal.

Perubahan template dilakukan melalui pengembangan sistem.

### **3.8 Duplicate Prevention and Failure Handling**

**Status: Disepakati**

Sistem harus mencegah pembuatan notifikasi duplikat untuk peristiwa bisnis yang sama.

Ketentuan:

1. Setiap peristiwa yang menghasilkan notifikasi memiliki identitas unik atau idempotency key.  
2. Sistem memeriksa identitas tersebut sebelum membuat notifikasi.  
3. Membuka kembali halaman atau memuat ulang daftar notifikasi tidak boleh menghasilkan notifikasi baru.  
4. Kegagalan pembuatan notifikasi dicatat untuk keperluan pemantauan dan retry.  
5. Retry tidak boleh menghasilkan notifikasi duplikat.  
6. Kegagalan notifikasi tidak boleh menggagalkan proses bisnis utama.

Contohnya, kegagalan membuat notifikasi Order Completed tidak boleh membatalkan atau mengubah status Order yang sudah berhasil diselesaikan.

## **4\. User Flow**

### **4.1 Customer**

1. Customer melakukan aktivitas yang menghasilkan peristiwa notifikasi.  
2. Sistem membuat notifikasi berdasarkan template yang sesuai.  
3. Notifikasi disimpan di database.  
4. Badge pada ikon lonceng diperbarui.  
5. Customer membuka daftar notifikasi.  
6. Customer memilih notifikasi.  
7. Sistem menandai notifikasi sebagai sudah dibaca.  
8. Customer diarahkan ke halaman terkait jika notifikasi memiliki tujuan navigasi.

### **4.2 Admin**

1. Terjadi aktivitas yang membutuhkan perhatian Admin.  
2. Sistem mengidentifikasi role atau permission yang relevan.  
3. Sistem membuat notifikasi untuk Admin yang berhak menerima informasi tersebut.  
4. Notifikasi disimpan di database.  
5. Badge notifikasi Admin diperbarui.  
6. Admin membuka daftar notifikasi.  
7. Admin memilih notifikasi.  
8. Sistem menandai notifikasi sebagai sudah dibaca.  
9. Admin diarahkan ke halaman terkait sesuai permission.

### **4.3 Notification Cleanup**

1. Sistem menjalankan proses pemeliharaan secara berkala.  
2. Sistem mencari notifikasi yang sudah dibaca dan melewati masa penyimpanan 1 tahun.  
3. Sistem menghapus notifikasi yang memenuhi kriteria.  
4. Notifikasi yang belum dibaca tetap dipertahankan.

## **5\. UI/UX**

### **5.1 Halaman**

**Customer Platform:**

* Notification List pada dropdown atau panel dari ikon lonceng.  
* All Notifications.  
* Halaman tujuan notifikasi, misalnya Order Detail, Payment Detail, dan Preorder Detail.

**Admin Platform:**

* Notification List pada dropdown atau panel dari ikon lonceng.  
* All Notifications.  
* Halaman tujuan sesuai jenis aktivitas dan permission Admin.

### **5.2 Layout**

**Notification List:**

* Menampilkan notifikasi terbaru terlebih dahulu.  
* Notifikasi belum dibaca memiliki pembeda visual yang jelas.  
* Menampilkan judul, isi singkat, dan waktu notifikasi.  
* Menyediakan aksi untuk menandai semua sebagai sudah dibaca.  
* Menyediakan tautan menuju All Notifications.

**All Notifications:**

* Menampilkan daftar notifikasi berdasarkan urutan terbaru.  
* Menyediakan pemisahan visual antara notifikasi yang sudah dibaca dan belum dibaca.  
* Menggunakan pagination atau mekanisme pemuatan bertahap.  
* Menampilkan empty state apabila belum ada notifikasi.

### **5.3 Komponen**

Komponen utama:

1. Notification Bell.  
2. Unread Count Badge.  
3. Notification Dropdown atau Panel.  
4. Notification Item.  
5. Mark as Read Action.  
6. Mark All as Read Action.  
7. All Notifications Page.  
8. Empty State.

Komponen dibuat reusable agar dapat digunakan pada Customer Platform dan Admin Platform dengan penyesuaian tampilan dan hak akses.

### **5.4 Interaksi**

* Klik ikon lonceng membuka daftar notifikasi.  
* Klik Notification Item membuka halaman terkait.  
* Notifikasi ditandai sebagai sudah dibaca ketika dibuka.  
* Pengguna dapat menandai seluruh notifikasi sebagai sudah dibaca.  
* Jumlah unread diperbarui setelah perubahan status.  
* Navigasi ke halaman tujuan tetap memeriksa autentikasi dan authorization.

### **5.5 Responsive Behavior**

**Desktop:**

* Notification List ditampilkan dalam dropdown atau panel dari ikon lonceng.  
* All Notifications menggunakan area konten utama.

**Mobile:**

* Notification List ditampilkan dalam dropdown atau panel yang nyaman digunakan pada layar kecil.  
* All Notifications menggunakan layout satu kolom.  
* Area interaksi harus cukup besar untuk penggunaan layar sentuh.

## **6\. Backend Logic**

### **6.1 Proses**

#### **A. Create Notification**

1. Sistem menerima peristiwa dari modul terkait.  
2. Sistem menentukan penerima berdasarkan jenis peristiwa.  
3. Sistem mengambil template notifikasi.  
4. Sistem mengisi variabel dinamis.  
5. Sistem membuat identitas unik untuk mencegah duplikasi.  
6. Sistem menyimpan notifikasi.  
7. Sistem memperbarui jumlah unread melalui query ketika dibutuhkan.

#### **B. Retrieve Notifications**

Sistem mengambil notifikasi berdasarkan:

* User yang sedang login.  
* Jenis akun atau platform.  
* Status dibaca.  
* Urutan waktu pembuatan.

Customer hanya dapat melihat notifikasi miliknya sendiri.

Admin hanya dapat melihat notifikasi yang ditujukan kepadanya.

#### **C. Mark as Read**

Sistem mengisi `read_at` ketika notifikasi ditandai sebagai sudah dibaca.

Jika notifikasi sudah dibaca sebelumnya, proses tidak boleh mengubah riwayat pembacaan secara tidak perlu.

#### **D. Mark All as Read**

Sistem memperbarui seluruh notifikasi belum dibaca milik pengguna yang sedang login.

Proses tidak boleh memengaruhi notifikasi pengguna lain.

#### **E. Notification Cleanup**

Sistem menjalankan scheduled task untuk menghapus notifikasi yang sudah dibaca dan melewati masa penyimpanan 1 tahun.

Notifikasi belum dibaca tidak termasuk dalam proses penghapusan otomatis.

#### **F. Retry**

Jika proses pembuatan notifikasi gagal:

1. Sistem mencatat kegagalan.  
2. Sistem menyimpan informasi yang dibutuhkan untuk mencoba kembali.  
3. Sistem melakukan retry sesuai kebijakan retry.  
4. Sistem memastikan retry tidak menghasilkan duplikasi.

Kegagalan berulang harus dapat dipantau melalui log sistem.

### **6.2 Validasi**

* Penerima notifikasi harus merupakan user yang valid.  
* Penerima harus sesuai dengan kategori Customer atau Admin.  
* Notifikasi Admin hanya boleh diberikan kepada role atau permission yang relevan.  
* Template harus tersedia dan sesuai dengan jenis peristiwa.  
* Variabel wajib pada template harus terisi.  
* Identitas unik notifikasi tidak boleh digunakan untuk membuat notifikasi duplikat.  
* Pengguna hanya boleh mengubah status baca notifikasi miliknya sendiri.  
* Navigasi tujuan notifikasi harus mengikuti authorization modul tujuan.

### **6.3 Status dan Transisi**

Status notifikasi:

| Status | Keterangan |
| :---- | :---- |
| Unread | Notifikasi belum dibaca. |
| Read | Notifikasi sudah dibaca. |

Transisi:

`Unread → Read`

Notifikasi tidak memiliki status transaksi seperti Pending, Approved, atau Completed. Status bisnis tetap dikelola oleh modul masing-masing.

### **6.4 Error Handling**

* Kegagalan penyimpanan notifikasi dicatat.  
* Kegagalan retry dicatat untuk pemantauan.  
* Kegagalan notifikasi tidak boleh menghentikan proses bisnis utama.  
* Pengguna yang tidak memiliki akses tidak boleh diarahkan ke data transaksi yang tidak berhak dilihatnya.  
* Notifikasi yang sudah dihapus karena melewati masa penyimpanan tidak boleh menyebabkan error pada halaman tujuan.  
* Sistem harus menangani kondisi notifikasi kosong tanpa menampilkan error.

## **7\. Database Interaction**

### **7.1 Tabel Notifications**

Usulan tabel `notifications`:

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| user\_id | FK ke `users.id`, penerima notifikasi. |
| type | Kategori atau jenis notifikasi. |
| title | Judul notifikasi. |
| message | Isi notifikasi. |
| data | Informasi tambahan dalam format JSON, jika diperlukan. |
| action\_url | Tujuan navigasi notifikasi, jika tersedia. |
| deduplication\_key | Identitas unik untuk mencegah duplikasi. |
| read\_at | Waktu notifikasi dibaca, nullable. |
| created\_at | Waktu notifikasi dibuat. |

Catatan:

* `data` dapat menyimpan referensi seperti `order_id`, `preorder_id`, atau `payment_id`.  
* Hindari menyimpan informasi sensitif yang tidak diperlukan.  
* `action_url` harus berupa tujuan internal yang telah ditentukan sistem, bukan URL bebas dari input pengguna.  
* `deduplication_key` harus memiliki unique constraint yang sesuai dengan cakupan penerima dan peristiwa.  
* `user_id` harus memiliki index untuk mempercepat pengambilan notifikasi berdasarkan pengguna.

### **7.2 Tabel Notification Delivery Logs**

Usulan tabel `notification_delivery_logs` untuk mencatat proses pembuatan dan pengiriman notifikasi.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| notification\_id | FK ke `notifications.id`, nullable jika notifikasi belum berhasil dibuat. |
| event\_key | Identitas peristiwa yang diproses. |
| channel | Channel pengiriman, misalnya in\_app. |
| status | Status proses, misalnya pending, success, atau failed. |
| attempts | Jumlah percobaan. |
| last\_error | Informasi kegagalan terakhir, jika ada. |
| processed\_at | Waktu proses terakhir berhasil. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

Tabel ini membantu sistem melakukan retry dan memantau kegagalan.

Log delivery tidak menggantikan Audit Log.

### **7.3 Integrasi dengan Modul Lain**

Modul Notification menerima peristiwa dari:

* Authentication & Account.  
* Reservasi Preorder.  
* Checkout & Orders.  
* Payment.  
* Shipping & Delivery.  
* Customer Account.  
* Inventory.  
* Procurement & Sourcing.

Modul terkait bertanggung jawab menghasilkan peristiwa bisnis yang benar. Modul Notification bertanggung jawab mengolah peristiwa tersebut menjadi notifikasi.

### **7.4 Future Database Support**

Untuk pengembangan Push Notification melalui FCM, sistem dapat menambahkan tabel:

`notification_devices`

Tabel tersebut direncanakan untuk menyimpan:

* User pemilik perangkat.  
* Device atau browser identifier.  
* FCM registration token.  
* Informasi platform.  
* Status aktif.  
* Waktu terakhir diperbarui.

Token perangkat harus diperlakukan sebagai data sensitif dan tidak boleh ditampilkan secara bebas di antarmuka Admin.

Tabel ini belum diperlukan pada implementasi awal.

## **8\. Authorization**

### **8.1 Customer**

Customer hanya dapat:

* Melihat notifikasi miliknya sendiri.  
* Membuka notifikasi miliknya sendiri.  
* Menandai notifikasi miliknya sebagai sudah dibaca.  
* Menandai seluruh notifikasi miliknya sebagai sudah dibaca.

Customer tidak dapat melihat atau mengubah notifikasi Customer lain.

### **8.2 Admin**

Admin hanya dapat:

* Melihat notifikasi yang ditujukan kepadanya.  
* Membuka notifikasi sesuai permission.  
* Menandai notifikasi miliknya sebagai sudah dibaca.  
* Menandai seluruh notifikasi miliknya sebagai sudah dibaca.

Hak akses terhadap halaman tujuan tetap mengikuti RBAC.

### **8.3 System**

Proses internal sistem dapat:

* Membuat notifikasi.  
* Menentukan penerima notifikasi.  
* Melakukan retry.  
* Menjalankan cleanup.  
* Memproses event dari modul lain.

Operasi internal tidak boleh membuka akses data kepada pengguna yang tidak berhak.

## **9\. API / Server Actions**

Endpoint berikut merupakan usulan untuk REST API `/api/v1/notifications`.

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/notifications` | Mengambil daftar notifikasi. |
| GET | `/notifications/unread-count` | Mengambil jumlah notifikasi belum dibaca. |
| PATCH | `/notifications/{id}/read` | Menandai satu notifikasi sebagai dibaca. |
| PATCH | `/notifications/read-all` | Menandai seluruh notifikasi sebagai dibaca. |

Ketentuan:

* Seluruh endpoint memerlukan autentikasi.  
* Data notifikasi dibatasi berdasarkan user yang login.  
* Endpoint tidak menerima `user_id` penerima dari Customer untuk menentukan notifikasi milik pengguna lain.  
* Pagination digunakan pada daftar notifikasi.  
* Endpoint mengikuti standar response dan error handling API.

Pembuatan notifikasi dilakukan melalui backend event atau service internal, bukan melalui endpoint publik yang dapat dipanggil bebas oleh Customer.

## **10\. Notification**

Bagian ini menjelaskan ketentuan isi dan perilaku notifikasi.

### **10.1 Template**

Setiap jenis notifikasi memiliki template terpusat yang berisi:

* Notification type.  
* Title.  
* Message.  
* Variabel dinamis.  
* Tujuan navigasi, jika diperlukan.

Template harus menggunakan bahasa yang jelas, singkat, dan mudah dipahami.

### **10.2 Notification Content**

Isi notifikasi harus:

* Menjelaskan peristiwa yang terjadi.  
* Menyebutkan referensi transaksi jika relevan.  
* Tidak menampilkan informasi sensitif.  
* Tidak memberikan informasi yang bertentangan dengan status aktual transaksi.

### **10.3 Push Notification — Future Development**

**Status: Usulan untuk pengembangan berikutnya**

Push Notification direncanakan menggunakan Firebase Cloud Messaging (FCM).

Arsitektur yang direncanakan:

1. Customer memberikan izin menerima notifikasi pada perangkat.  
2. PWA mendaftarkan Service Worker.  
3. Browser memperoleh FCM registration token.  
4. Token dikirim ke backend CodeIgniter 4\.  
5. Backend menyimpan token perangkat.  
6. Ketika ada peristiwa yang memenuhi syarat, backend mengirim permintaan ke FCM.  
7. FCM mengirimkan push notification ke perangkat.  
8. Ketika pengguna membuka notifikasi, aplikasi mengarahkan pengguna ke halaman terkait.

Ketentuan:

* FCM hanya menjadi channel tambahan.  
* In-App Notification tetap disimpan di database.  
* Pengguna dapat memiliki lebih dari satu perangkat.  
* Token yang sudah tidak valid harus dinonaktifkan atau diperbarui.  
* Push Notification membutuhkan HTTPS dan dukungan Service Worker.  
* Implementasi pada iOS harus mengikuti persyaratan Web Push untuk PWA.  
* Izin push notification harus diminta secara jelas kepada pengguna.

Integrasi FCM tidak menjadi dependensi wajib untuk implementasi awal.

## **11\. Edge Cases**

1. **User memiliki banyak notifikasi:** Sistem menggunakan pagination atau pemuatan bertahap.  
2. **Notifikasi duplikat:** Sistem memeriksa `deduplication_key` sebelum menyimpan notifikasi.  
3. **User membuka notifikasi yang sudah dibaca:** Sistem tetap menampilkan detail tujuan tanpa membuat notifikasi baru.  
4. **User tidak memiliki notifikasi:** Sistem menampilkan empty state.  
5. **Notifikasi mengarah ke Order yang tidak dapat diakses:** Sistem menolak akses berdasarkan authorization.  
6. **Order dibatalkan setelah notifikasi pembayaran dibuat:** Isi notifikasi lama tetap menjadi riwayat peristiwa, tetapi halaman tujuan menampilkan status Order terkini.  
7. **Notifikasi gagal dibuat:** Sistem mencatat kegagalan dan melakukan retry.  
8. **Retry menghasilkan proses bersamaan:** Unique constraint dan idempotency mencegah duplikasi.  
9. **User memiliki beberapa perangkat:** Pada tahap awal, notifikasi tetap dapat dilihat melalui database ketika pengguna login pada perangkat lain.  
10. **Notifikasi belum dibaca dalam waktu lama:** Notifikasi tidak dihapus otomatis.  
11. **Notifikasi sudah dibaca lebih dari 1 tahun:** Notifikasi dapat dihapus melalui scheduled cleanup.  
12. **User sudah tidak aktif atau akun dihapus:** Sistem mengikuti kebijakan penghapusan dan retensi data akun serta transaksi yang berlaku.  
13. **FCM token tidak valid:** Pada pengembangan push notification, token tersebut dinonaktifkan agar tidak terus digunakan.  
14. **FCM gagal mengirim push:** Kegagalan push tidak menghapus In-App Notification dan tidak memengaruhi proses bisnis utama.

## **12\. Acceptance Criteria**

Modul Notification dinyatakan memenuhi kebutuhan tahap awal apabila:

1. Sistem dapat membuat notifikasi berdasarkan peristiwa yang telah ditentukan.  
2. Customer hanya dapat melihat notifikasi miliknya.  
3. Admin hanya menerima notifikasi sesuai role dan permission.  
4. Ikon lonceng menampilkan jumlah notifikasi belum dibaca.  
5. Pengguna dapat membuka daftar notifikasi.  
6. Pengguna dapat menandai satu notifikasi sebagai dibaca.  
7. Pengguna dapat menandai seluruh notifikasi sebagai dibaca.  
8. Notifikasi dapat mengarahkan pengguna ke halaman terkait.  
9. Notifikasi tidak dibuat berulang untuk peristiwa yang sama.  
10. Kegagalan notifikasi tidak menghambat transaksi utama.  
11. Sistem memiliki mekanisme pencatatan error dan retry.  
12. Notifikasi yang sudah dibaca dapat dihapus setelah melewati masa penyimpanan 1 tahun.  
13. Notifikasi belum dibaca tidak dihapus otomatis.  
14. Notifikasi tidak menggantikan Order History dan Audit Log.  
15. Sistem dapat dikembangkan untuk mendukung Push Notification melalui FCM tanpa mengubah fungsi dasar In-App Notification.

## **13\. Open Questions**

Tidak ada pertanyaan terbuka untuk kebutuhan dasar implementasi In-App Notification.

Push Notification melalui FCM akan dibahas kembali pada tahap pengembangan PWA dan integrasi layanan eksternal.

&nbsp;