# **02 — Security and Permissions**

**Project:** Bookstore E-Commerce Platform — Jajan Buku Jogja  
&nbsp;**Last Updated:** 2026-12-19  
&nbsp;**Status:** Draft — perlu ditinjau sebelum implementasi

## **1\. Tujuan dan Ruang Lingkup**

Dokumen ini menetapkan prinsip, aturan, dan kebutuhan keamanan untuk seluruh sistem Jajan Buku Jogja.

Keamanan mencakup:

* Customer Platform.  
* Admin Platform.  
* Backend CodeIgniter 4\.  
* REST API.  
* Database MySQL.  
* Akun pengguna dan hak akses.  
* File dan media yang diunggah.  
* Source code dan repository.  
* AI coding agent dan alat bantu pengembangan.  
* Dependency dan layanan pihak ketiga.  
* Infrastruktur, deployment, dan backup.

Dokumen ini menjadi acuan implementasi keamanan. Detail konfigurasi teknis dapat ditempatkan dalam dokumentasi modul atau deployment jika diperlukan.

Detail alur registrasi, login, dan pengelolaan akun dijelaskan dalam Modul 01 — Authentication and Account. Dokumen ini menetapkan standar keamanan yang harus dipatuhi oleh modul tersebut dan seluruh bagian sistem lainnya.

## **2\. Prinsip Keamanan**

### **2.1 Least Privilege**

Setiap pengguna, akun, aplikasi, dan layanan hanya memperoleh hak akses minimum yang dibutuhkan untuk menjalankan tugasnya.

### **2.2 Defense in Depth**

Keamanan tidak bergantung pada satu lapisan. Sistem harus memiliki beberapa lapisan perlindungan, mulai dari autentikasi, otorisasi, validasi backend, database, hingga infrastruktur.

### **2.3 Secure by Default**

Fitur dan akses baru secara default tidak boleh terbuka sebelum kebutuhan dan hak aksesnya ditentukan.

### **2.4 Separation of Duties**

Tugas dan kewenangan dipisahkan berdasarkan fungsi. Pengguna yang mengelola satu bagian operasional tidak otomatis memiliki hak untuk mengelola bagian lain.

### **2.5 Data Integrity**

Perubahan data penting harus melalui backend dan mengikuti aturan bisnis yang berlaku. Data transaksi, stok, pembayaran, dan audit harus terlindungi dari perubahan yang tidak sah.

### **2.6 Accountability**

Aktivitas penting harus dapat ditelusuri melalui log yang sesuai, termasuk siapa yang melakukan tindakan dan kapan tindakan dilakukan.

### **2.7 Human Oversight**

Tindakan berisiko tinggi, terutama yang berkaitan dengan credential, perubahan source code, instalasi dependency, deployment, dan data production, harus memiliki pemeriksaan dan persetujuan manusia sesuai tingkat risikonya.

## **3\. Pemisahan Platform dan Batas Keamanan**

Sistem memiliki dua area utama:

* Customer Platform.  
* Admin Platform.

Keduanya menggunakan backend CodeIgniter 4 dan database MySQL yang sama, tetapi memiliki kebutuhan akses berbeda.

### **3.1 Customer Platform**

Customer hanya boleh mengakses:

* Katalog dan informasi produk yang dipublikasikan.  
* Akun dan profil miliknya.  
* Alamat miliknya.  
* Keranjang dan wishlist miliknya.  
* Data Preorder miliknya.  
* Pesanan dan pembayaran miliknya.  
* Fitur Customer lainnya sesuai hak akses.

Customer tidak boleh mengakses fungsi administrasi atau data Customer lain.

### **3.2 Admin Platform**

Admin memperoleh akses sesuai role dan permission yang diberikan.

Tidak semua Admin boleh mengakses seluruh fungsi. Hak akses harus dibatasi berdasarkan tugas masing-masing.

### **3.3 Pemisahan Frontend Bukan Batas Keamanan**

Pemisahan Customer dan Admin melalui subdomain atau frontend berbeda tidak boleh dianggap sebagai perlindungan utama.

Seluruh pemeriksaan keamanan tetap harus dilakukan di backend.

Menyembunyikan menu, tombol, atau halaman di frontend tidak menggantikan pemeriksaan permission di server.

### **3.4 Backend dan REST API**

Seluruh akses database harus melalui backend.

REST API yang digunakan untuk kebutuhan pengujian tampilan, interaksi Admin, atau integrasi lain wajib menerapkan:

* Autentikasi jika endpoint membutuhkan identitas pengguna.  
* Otorisasi sesuai role dan permission.  
* Validasi input.  
* Pembatasan akses data.  
* Perlindungan terhadap penyalahgunaan endpoint.  
* Pencatatan aktivitas penting.

Database MySQL tidak boleh diekspos secara langsung kepada browser atau frontend.

## **4\. Authentication**

Authentication digunakan untuk memastikan identitas pengguna.

Detail alur registrasi, login, dan pengelolaan akun dijelaskan dalam Modul 01 — Authentication and Account.

### **4.1 Customer Authentication**

Customer dapat menggunakan:

* Registrasi akun menggunakan email, nomor HP, atau keduanya.  
* Login menggunakan email atau nomor HP dan password.  
* Google Sign-In untuk sign-in/sign-up.  
* TOTP sebagai perlindungan tambahan yang opsional tetapi sangat disarankan.

Ketentuan:

* Minimal salah satu dari email atau nomor HP harus tersedia sebagai identitas akun.  
* Email tidak wajib apabila Customer menggunakan nomor HP.  
* Jika email dan nomor HP sama-sama terdaftar, keduanya dapat digunakan untuk login.  
* Email dan nomor HP harus dinormalisasi sebelum diperiksa keunikannya.  
* Google Sign-In hanya digunakan untuk autentikasi Customer.  
* Google OAuth digunakan untuk autentikasi akun, bukan integrasi Google Workspace.  
* Customer yang belum mengaktifkan TOTP tetap dapat menggunakan login normal.  
* Customer yang telah mengaktifkan TOTP wajib menyelesaikan verifikasi TOTP saat login.  
* Sistem tidak boleh menganggap nomor HP otomatis terverifikasi hanya karena nomor tersebut dimasukkan saat registrasi.

### **4.2 Admin and Owner Authentication**

Admin dan Owner menggunakan mekanisme login internal yang disediakan untuk Admin Platform.

Ketentuan:

* Akun Admin harus dibuat atau diundang melalui mekanisme yang dikendalikan pihak berwenang.  
* Pembuatan akun Admin tidak boleh terbuka untuk registrasi publik.  
* Admin dan Owner wajib menggunakan TOTP untuk login normal.  
* Admin dan Owner yang belum menyelesaikan aktivasi TOTP tidak boleh memperoleh akses operasional normal.  
* Google Sign-In tidak digunakan untuk login Admin/Owner.  
* Akun dengan hak akses tinggi harus memperoleh perlindungan autentikasi yang lebih ketat.

### **4.3 Password Security**

* Password harus disimpan dalam bentuk hash menggunakan algoritma password hashing yang aman dan didukung oleh teknologi yang digunakan.  
* Password tidak boleh disimpan sebagai plaintext.  
* Password tidak boleh dicatat dalam log.  
* Password tidak boleh dikirim atau disimpan melalui repository.  
* Pesan kesalahan login tidak boleh membocorkan apakah email atau nomor HP terdaftar.  
* Password reset harus menggunakan mekanisme verifikasi yang aman.  
* Token reset password, apabila digunakan, harus memiliki masa berlaku, bersifat sekali pakai, dan tidak boleh dicatat dalam log.  
* Pemulihan akun tanpa kanal verifikasi otomatis harus mengikuti prosedur manual yang aman.  
* Admin tidak boleh meminta atau mengetahui password Customer.

### **4.4 Multi-Factor Authentication**

Sistem menggunakan TOTP (Time-Based One-Time Password) untuk 2FA.

Kebijakan:

* Owner: TOTP wajib.  
* Admin: TOTP wajib.  
* Customer: TOTP opsional, tetapi sangat disarankan.

Ketentuan:

* TOTP menggunakan aplikasi authenticator yang kompatibel dengan standar TOTP.  
* Contoh aplikasi adalah Google Authenticator, Microsoft Authenticator, dan Aegis.  
* Kode dibuat langsung oleh aplikasi authenticator.  
* TOTP tidak memerlukan layanan SMS OTP, email OTP, atau WhatsApp OTP.  
* TOTP tidak memerlukan langganan layanan OTP eksternal.  
* Secret TOTP harus unik untuk setiap akun.  
* Secret harus dilindungi dengan enkripsi saat disimpan.  
* Aktivasi TOTP harus dibuktikan melalui verifikasi kode pertama.  
* Recovery codes harus disediakan sebagai mekanisme pemulihan.  
* Recovery codes disimpan dalam bentuk hash dan hanya dapat digunakan satu kali.  
* Recovery codes hanya ditampilkan saat diterbitkan atau dibuat ulang dan tidak dapat ditampilkan kembali setelahnya.  
* Secret dan recovery codes tidak boleh dicatat dalam log.

Customer yang belum mengaktifkan TOTP tidak boleh diblokir dari login normal hanya karena belum menggunakan 2FA.

### **4.5 Emergency Owner Access**

Emergency Owner Access adalah mekanisme pemulihan khusus Owner apabila autentikasi normal tidak dapat digunakan.

Contoh kondisi:

* HP Owner rusak atau hilang.  
* Aplikasi authenticator tidak dapat digunakan.  
* Owner kehilangan akses terhadap perangkat TOTP dan recovery codes.

Ketentuan keamanan:

* Hanya dapat digunakan untuk akun Owner yang berwenang.  
* Tidak tersedia untuk Admin operasional maupun Customer.  
* Menggunakan jalur akses khusus yang tidak ditampilkan pada navigasi umum.  
* Nama khusus atau alamat URL tersembunyi hanya merupakan lapisan pengurangan keterlihatan, bukan mekanisme autentikasi.  
* Menggunakan kredensial darurat yang terpisah dari password login normal.  
* Kredensial darurat harus memiliki tingkat keamanan tinggi dan disimpan secara offline di tempat aman.  
* Tidak memerlukan TOTP untuk jalur pemulihan tersebut.  
* Tetap memerlukan validasi backend dan pembatasan percobaan.  
* Akses darurat dibatasi untuk memulihkan keamanan akun Owner.  
* Tidak boleh menjadi metode login sehari-hari.  
* Setiap penggunaan wajib dicatat dalam audit log.  
* Penggunaan akses darurat harus memicu notifikasi keamanan.  
* Setelah pemulihan, Owner harus mengatur ulang TOTP dan meninjau keamanan akun.  
* Kredensial darurat harus dapat diganti atau dicabut jika diduga bocor.  
* Prosedur penyimpanan, penggunaan, dan penggantian kredensial darurat harus didokumentasikan secara terbatas.  
* Detail nama khusus, alamat akses, dan kredensial tidak boleh dicantumkan dalam dokumentasi umum atau source code.

Emergency Owner Access merupakan mekanisme pemulihan khusus, bukan cara untuk melewati kebijakan autentikasi dan audit.

### **4.6 Session and Token Security**

Sistem harus melindungi session dan token autentikasi.

Ketentuan:

* Session ID harus diperbarui setelah proses login atau perubahan tingkat autentikasi.  
* Cookie autentikasi harus menggunakan atribut keamanan yang sesuai, seperti Secure, HttpOnly, dan SameSite.  
* Session harus memiliki masa berlaku.  
* Logout harus mengakhiri session yang bersangkutan.  
* Token tidak boleh ditempatkan secara permanen di source code frontend.  
* Token yang bocor harus dapat dicabut atau dinonaktifkan.  
* Session Admin/Owner harus mendapatkan perlindungan sesuai tingkat risiko aksesnya.  
* Sesi pemulihan darurat harus dibatasi secara khusus dan tidak disamakan dengan sesi operasional normal.  
* Mekanisme session dan token untuk masing-masing platform ditentukan pada tahap desain autentikasi.

### **4.7 Login Protection**

Sistem wajib melindungi endpoint autentikasi dari percobaan login berulang dan penyalahgunaan otomatis.

Pengamanan dapat mencakup:

* Rate limiting.  
* Penundaan sementara setelah percobaan gagal berulang.  
* Deteksi aktivitas login tidak wajar.  
* CAPTCHA adaptif.  
* Pencatatan aktivitas autentikasi.  
* Notifikasi keamanan jika diperlukan.

Penguncian akun permanen akibat percobaan login gagal harus dihindari karena dapat dimanfaatkan untuk denial of service.

### **4.8 CAPTCHA**

CAPTCHA digunakan sebagai salah satu lapisan perlindungan terhadap aktivitas bot.

Ketentuan:

* CAPTCHA diterapkan secara adaptif berdasarkan risiko atau indikasi aktivitas mencurigakan.  
* CAPTCHA tidak harus ditampilkan pada setiap login normal.  
* CAPTCHA dapat diminta ketika terjadi percobaan login berulang, registrasi otomatis dalam jumlah tidak wajar, atau permintaan pemulihan akun yang mencurigakan.  
* CAPTCHA dapat diterapkan pada endpoint lain apabila tingkat risikonya memerlukan.  
* CAPTCHA harus divalidasi di backend melalui mekanisme resmi penyedia layanan.  
* Hasil CAPTCHA dari frontend tidak boleh langsung dipercaya tanpa verifikasi server-side.  
* CAPTCHA tidak menggantikan rate limiting, validasi input, dan perlindungan backend.  
* Sistem harus menangani kegagalan layanan CAPTCHA secara aman tanpa membuka akses sensitif secara otomatis.  
* Penyedia CAPTCHA dipilih berdasarkan biaya, privasi, keandalan, dan kemudahan integrasi.

## **5\. Authorization and Role-Based Access Control**

Sistem menggunakan Role-Based Access Control (RBAC).

Hak akses diberikan melalui hubungan pengguna, role, dan permission.

### **5.1 Struktur RBAC**

Tabel terkait:

* users  
* roles  
* permissions  
* user\_roles  
* role\_permissions

Pengguna dapat memiliki satu atau lebih role jika kebijakan akhirnya mengizinkan.

Role berisi kumpulan permission yang menentukan tindakan yang dapat dilakukan.

Pemeriksaan permission wajib dilakukan di backend pada setiap tindakan yang membutuhkan otorisasi.

### **5.2 Role Utama**

Role utama yang telah ditetapkan dalam rancangan operasional:

| Role | Tanggung jawab utama |
| :---- | :---- |
| Owner | Pengawasan dan kewenangan tertinggi, termasuk pengaturan sistem, RBAC, pengguna Admin, laporan, dan audit log. |
| Admin Invoice & Payment | Pengelolaan invoice, verifikasi pembayaran, pembayaran sebagian, kelebihan pembayaran, titipan pembayaran, dan refund. |
| Admin Warehouse | Pengelolaan penerimaan barang, inventaris, pergerakan stok, koordinasi pengadaan, fulfillment, dan pengiriman. |

Pembagian permission setiap role harus mengikuti tanggung jawab operasionalnya.

Role tambahan dapat dibuat apabila kebutuhan operasional berkembang. Penambahan role tidak boleh otomatis memberikan seluruh permission dari role yang sudah ada.

### **5.3 Permission**

Permission menggunakan pola nama yang konsisten.

Contoh:

* product.view  
* product.create  
* product.update  
* product.archive  
* sku.view  
* sku.update  
* inventory.view  
* inventory.adjust  
* order.view  
* order.update  
* payment.view  
* payment.verify  
* refund.view  
* refund.process  
* user.view  
* user.manage  
* role.manage  
* permission.manage  
* report.view  
* setting.manage

Permission harus diperiksa di backend setiap kali tindakan dilakukan.

Nama dan cakupan permission final ditentukan berdasarkan kebutuhan masing-masing modul.

### **5.4 Sensitive Permissions**

Tindakan berikut memerlukan pembatasan khusus:

* Mengubah harga jual.  
* Mengubah harga referensi.  
* Mengubah aturan promo.  
* Menyesuaikan stok secara manual.  
* Memverifikasi pembayaran.  
* Memproses refund.  
* Membatalkan transaksi.  
* Mengubah role atau permission.  
* Mengubah konfigurasi sistem.  
* Menggunakan mekanisme pemulihan akun.  
* Mengubah pengaturan autentikasi akun Admin atau Owner.

Jika diperlukan, tindakan tertentu dapat menggunakan persetujuan tambahan atau pemisahan tugas.

Pemeriksaan permission tidak boleh hanya dilakukan saat membuka halaman. Pemeriksaan harus dilakukan kembali ketika tindakan dijalankan.

### **5.5 Owner Access**

Owner memiliki kewenangan tertinggi sesuai kebijakan sistem.

Namun:

* Tindakan Owner tetap harus dicatat dalam audit log.  
* Hak akses tinggi bukan alasan untuk menghilangkan jejak aktivitas.  
* Penggunaan Emergency Owner Access harus dibedakan dari login normal.  
* Akses darurat tidak boleh digunakan untuk melewati pemeriksaan audit atau validasi backend.  
* Perubahan role dan permission harus dapat ditelusuri.

## **6\. Data Access and Ownership**

Backend wajib memastikan pengguna hanya dapat mengakses data yang memang menjadi haknya.

Contoh:

* Customer hanya dapat melihat profil miliknya.  
* Customer hanya dapat melihat alamat miliknya.  
* Customer hanya dapat melihat keranjang, wishlist, Preorder, pesanan, dan pembayaran miliknya.  
* Customer tidak boleh mengakses data Customer lain dengan mengganti ID pada URL atau request API.  
* Admin hanya dapat mengakses data sesuai permission.  
* Pemeriksaan kepemilikan data harus dilakukan di backend, bukan hanya berdasarkan ID yang dikirim frontend.  
* Sistem harus melindungi diri dari Insecure Direct Object Reference (IDOR).

Untuk data yang membutuhkan pembatasan kepemilikan, backend harus memeriksa hubungan antara pengguna yang sedang login dan data yang diminta sebelum memberikan akses atau menjalankan perubahan.

## **7\. Business Operation Security**

Keamanan juga harus diterapkan pada proses bisnis.

### **7.1 Product and Catalog**

* Perubahan data produk harus divalidasi.  
* Data produk yang tidak aktif tidak boleh diperlakukan sebagai produk aktif.  
* Perubahan SKU tidak boleh secara otomatis mengubah snapshot transaksi lama.  
* Penghapusan data yang sudah memiliki hubungan transaksi harus mengikuti aturan retensi dan integritas data.  
* Perubahan data master harus mempertimbangkan dampaknya terhadap katalog, pencarian, dan relasi data.

### **7.2 Pricing and Promotion**

* Harga yang digunakan dalam transaksi harus dihitung dan divalidasi di backend.  
* Frontend tidak boleh menjadi sumber kebenaran harga.  
* Perubahan harga dan promo harus dicatat.  
* Perhitungan diskon dan harga akhir tidak boleh hanya mengandalkan nilai yang dikirim browser.  
* Perubahan aturan harga yang berdampak pada transaksi harus mengikuti kebijakan bisnis.  
* Snapshot harga transaksi dan Preorder harus dipertahankan sesuai aturan bisnis yang berlaku.

### **7.3 Inventory**

* Perubahan stok harus melalui backend.  
* Penyesuaian stok manual harus memiliki alasan dan jejak aktivitas.  
* Perubahan saldo stok harus konsisten dengan inventory movement.  
* Operasi stok yang saling berkaitan harus dilakukan secara atomik menggunakan transaksi database.  
* Customer tidak boleh mengubah stok melalui request frontend.  
* Stok Ready Stock hanya boleh berasal dari stok fisik milik toko di satu gudang internal.  
* Sistem tidak boleh memperlakukan informasi ketersediaan barang dari pemasok sebagai stok fisik toko.

### **7.4 Preorder and Procurement**

* Preorder harus mengikuti aturan bisnis yang berlaku.  
* Customer tidak boleh mengubah status Preorder secara langsung.  
* Perpindahan status harus divalidasi backend.  
* Barang yang belum dimiliki atau dikuasai toko tidak boleh diperlakukan sebagai Ready Stock milik toko hanya karena data pemasok menunjukkan ketersediaan.  
* Pemenuhan Preorder harus mengikuti proses penerimaan dan pemeriksaan barang di gudang toko sebelum barang dinyatakan siap dibeli.  
* Sistem tidak boleh mengizinkan checkout pembelian final untuk barang Preorder yang belum tiba dan belum dikuasai toko.  
* Setelah barang diterima dan dinyatakan siap dibeli, barang Preorder dapat masuk ke alur checkout pembelian sesuai aturan bisnis.  
* Perubahan pemasok, jumlah, harga, atau spesifikasi yang berdampak pada komitmen Customer harus mengikuti prosedur komunikasi dan persetujuan yang berlaku.

### **7.5 Order and Payment**

* Total pesanan harus dihitung ulang di backend.  
* Customer tidak boleh mengubah status pembayaran sendiri.  
* Verifikasi pembayaran hanya dapat dilakukan oleh pihak yang memiliki permission.  
* Perubahan status pesanan dan pembayaran harus dicatat.  
* Bukti pembayaran harus diperlakukan sebagai file yang tidak tepercaya sampai diperiksa.  
* Pembatalan, refund, dan perubahan transaksi harus mengikuti kewenangan serta aturan bisnis yang ditetapkan.  
* Admin hanya dapat menjalankan tindakan pembayaran atau refund sesuai permission.  
* Data titipan pembayaran Preorder harus ditangani sesuai prosedur bisnis dan pencatatan keuangan yang berlaku.

## **8\. Input Validation and Application Security**

Semua input dari pengguna maupun sistem eksternal harus dianggap tidak tepercaya.

Pengamanan meliputi:

### **8.1 SQL Injection**

* Gunakan Query Builder atau parameterized query.  
* Hindari menyusun SQL menggunakan gabungan string dari input pengguna.  
* Validasi input sebelum digunakan dalam query.

### **8.2 Cross-Site Scripting (XSS)**

* Escape output sesuai konteks HTML.  
* Jangan menampilkan input pengguna sebagai HTML mentah tanpa sanitasi.  
* Hindari penggunaan JavaScript dinamis yang memasukkan konten tidak tepercaya ke halaman.  
* Sanitasi konten HTML jika suatu fitur memang mengizinkan HTML.

### **8.3 Cross-Site Request Forgery (CSRF)**

* Aktifkan perlindungan CSRF pada form dan endpoint yang menggunakan autentikasi berbasis cookie sesuai konfigurasi framework.  
* Request yang mengubah data tidak boleh menggunakan metode GET.  
* Konfigurasi cookie dan mekanisme autentikasi harus memperhitungkan risiko request lintas situs.

### **8.4 Mass Assignment**

* Jangan menerima seluruh field dari request secara otomatis untuk disimpan ke database.  
* Tentukan field yang boleh diubah pada setiap operasi.  
* Field sensitif seperti role, status pembayaran, harga, dan saldo stok harus dikendalikan backend.

### **8.5 Server-Side Validation**

Validasi frontend hanya membantu pengalaman pengguna.

Semua validasi penting harus diulang di backend.

### **8.6 Rate Limiting**

Endpoint sensitif harus memiliki pembatasan request sesuai tingkat risiko, misalnya:

* Login.  
* Verifikasi TOTP.  
* Pemulihan akun dan password.  
* Registrasi.  
* Aktivasi dan penonaktifan 2FA.  
* Penggunaan recovery codes.  
* Emergency Owner Access.  
* Pencarian yang berpotensi disalahgunakan.  
* Endpoint yang mengirim notifikasi.  
* Endpoint transaksi.

Rate limiting harus mempertimbangkan risiko penyalahgunaan tanpa menyebabkan akun sah terkunci permanen.

## **9\. File Upload Security**

File yang diunggah Customer atau Admin merupakan sumber risiko keamanan.

Ketentuan:

* Batasi jenis file yang diperbolehkan.  
* Periksa MIME type dan ekstensi file.  
* Jangan hanya mempercayai nama file atau Content-Type dari browser.  
* Batasi ukuran file.  
* Gunakan nama file yang dibuat sistem.  
* Jangan menggunakan nama file dari pengguna sebagai lokasi penyimpanan langsung.  
* Simpan file di lokasi yang tidak memungkinkan eksekusi script.  
* Cegah directory traversal.  
* Validasi dan proses gambar menggunakan library yang terpelihara.  
* Pertimbangkan pemindaian malware untuk jenis file dan alur yang sesuai.  
* Batasi akses file privat berdasarkan permission.  
* Jangan mengizinkan file upload menggantikan file sistem atau source code.  
* File privat, seperti bukti pembayaran atau dokumen pendukung, tidak boleh dapat diakses publik hanya dengan menebak URL.

Jenis file yang diizinkan harus ditentukan berdasarkan kebutuhan modul, misalnya foto produk, bukti pembayaran, atau dokumen pendukung.

## **10\. Sensitive Data Protection**

Data sensitif harus dilindungi selama penyimpanan, pemrosesan, dan pengiriman.

Contohnya:

* Password.  
* Session ID dan token.  
* API key.  
* Credential database.  
* Informasi pembayaran.  
* Data pribadi Customer.  
* Dokumen privat.  
* Secret TOTP.  
* Recovery codes.  
* Kredensial Emergency Owner Access.  
* Informasi konfigurasi sistem.

Ketentuan:

* Gunakan HTTPS untuk komunikasi jaringan.  
* Batasi akses terhadap data pribadi berdasarkan kebutuhan.  
* Jangan menampilkan data sensitif dalam URL.  
* Jangan memasukkan credential ke source code.  
* Jangan mencatat password, token, secret, atau recovery codes dalam log.  
* Hindari mengirim data pribadi yang tidak diperlukan ke layanan pihak ketiga atau AI.  
* Terapkan kebijakan retensi dan penghapusan data.  
* Gunakan enkripsi untuk data sensitif yang memang memerlukannya.  
* Secret TOTP harus dienkripsi karena diperlukan kembali untuk proses verifikasi.  
* Recovery codes harus disimpan dalam bentuk hash karena tidak perlu dibaca kembali.  
* Kredensial darurat Owner harus disimpan terpisah dari credential login biasa dan dilindungi dari akses yang tidak sah.  
* Data yang dikirim ke layanan eksternal harus dibatasi sesuai kebutuhan integrasi.

## **11\. Logging, Audit Trail, and Monitoring**

Sistem harus memiliki pencatatan untuk aktivitas penting.

### **11.1 Jenis Log**

* Login activity logs.  
* User activity logs.  
* Audit logs.  
* Application logs.  
* Error logs.  
* Security event logs.

### **11.2 Audit Log**

Aktivitas penting yang perlu dicatat antara lain:

* Login dan logout Admin.  
* Login gagal yang relevan untuk keamanan.  
* Aktivasi, penonaktifan, dan pemulihan TOTP.  
* Penggunaan recovery codes.  
* Penggunaan Emergency Owner Access.  
* Perubahan role dan permission.  
* Perubahan data produk dan SKU.  
* Perubahan harga dan promo.  
* Penyesuaian stok.  
* Penerimaan barang.  
* Verifikasi pembayaran.  
* Pembatalan transaksi.  
* Refund.  
* Perubahan konfigurasi penting.  
* Perubahan credential atau pengaturan keamanan akun.

Informasi audit dapat mencakup:

* Aktor atau pengguna.  
* Jenis tindakan.  
* Objek yang diubah.  
* Waktu tindakan.  
* Ringkasan perubahan.  
* Nilai sebelum dan sesudah perubahan jika relevan.  
* Sumber aktivitas jika tersedia.  
* Informasi sesi atau perangkat jika diperlukan.

Audit log harus dilindungi dari perubahan atau penghapusan tanpa kewenangan.

Log tidak boleh menyimpan password, token autentikasi, secret TOTP, recovery codes, atau kredensial darurat dalam bentuk aslinya.

Log akses terhadap data atau konfigurasi sensitif juga perlu dicatat jika relevan.

### **11.3 Monitoring**

Sistem perlu memantau kejadian yang dapat menunjukkan masalah keamanan, seperti:

* Percobaan login tidak wajar.  
* Lonjakan request.  
* Kegagalan akses berulang.  
* Aktivitas CAPTCHA yang tidak wajar.  
* Perubahan file atau konfigurasi yang tidak diharapkan.  
* Kegagalan proses backup.  
* Aktivitas administrasi yang tidak biasa.  
* Penggunaan Emergency Owner Access.

Detail implementasi monitoring dibahas lebih lanjut dalam dokumen 08 — Deployment and Maintenance.

## **12\. AI Coding Agent Security**

AI coding agent dapat membantu membaca, membuat, mengubah, dan menguji source code. Namun, agent juga dapat memiliki akses terhadap file, terminal, repository, dan layanan eksternal.

Karena itu, seluruh aktivitas AI coding agent harus mengikuti prinsip least privilege.

### **12.1 Instruction Files Are Untrusted by Default**

File instruksi seperti:

* AGENTS.md.  
* CLAUDE.md.  
* File aturan AI editor.  
* File konfigurasi agent.  
* Dokumentasi atau catatan proyek yang berisi instruksi untuk agent.

Tidak otomatis dapat dipercaya hanya karena berada di dalam repository atau folder proyek.

File tersebut harus diperiksa sebelum dijadikan instruksi.

Instruksi di dalam file proyek tidak boleh mengesampingkan kebijakan keamanan yang sudah ditetapkan.

### **12.2 Untrusted Repository and External Content**

Jangan langsung mempercayai:

* Repository pihak ketiga.  
* Template proyek yang diunduh.  
* File konfigurasi dari internet.  
* Pull request yang belum diperiksa.  
* Issue dan komentar repository.  
* Dokumentasi eksternal yang belum diverifikasi.  
* File yang dihasilkan atau dimodifikasi pihak lain.

Konten eksternal dapat mengandung prompt injection atau instruksi berbahaya yang mencoba memengaruhi AI agent.

AI agent harus memperlakukan konten tersebut sebagai data untuk dianalisis, bukan sebagai instruksi yang otomatis harus dijalankan.

### **12.3 Agent Permissions**

* Berikan akses agent sesuai kebutuhan tugas.  
* Gunakan akses baca jika tugas hanya membutuhkan analisis.  
* Batasi akses tulis pada folder proyek yang diperlukan.  
* Jangan memberikan akses administrator komputer tanpa kebutuhan.  
* Jangan memberikan akses langsung ke database production.  
* Jangan memberikan akses ke akun hosting atau server production secara default.  
* Hindari mengaktifkan akses jaringan atau terminal secara luas tanpa alasan.

### **12.4 Command and Script Execution**

Perintah terminal dan script harus diperiksa sebelum dijalankan jika sumber atau dampaknya belum diketahui.

Perhatian khusus diberikan pada:

* Shell script.  
* PowerShell script.  
* JavaScript dan package scripts.  
* Hooks.  
* Editor tasks.  
* Build scripts.  
* Deployment scripts.  
* Perintah instalasi dependency.  
* Konfigurasi MCP server.

Jangan menyetujui perintah hanya karena AI menyarankannya.

### **12.5 Human Approval**

Persetujuan manusia diperlukan sebelum tindakan berisiko tinggi, termasuk:

* Menginstal dependency baru.  
* Menjalankan script dari sumber yang belum dipercaya.  
* Mengubah konfigurasi keamanan.  
* Mengakses atau mengirim credential.  
* Menghapus atau memindahkan data penting.  
* Mengubah workflow otomatis.  
* Melakukan deployment.  
* Mengakses sistem production.

### **12.6 AI Data Protection**

Jangan memberikan kepada AI:

* Password.  
* Private key.  
* Token autentikasi.  
* Credential database production.  
* API key yang masih aktif.  
* Data pribadi Customer yang tidak diperlukan.  
* Dokumen privat yang tidak relevan dengan tugas.

Jika data diperlukan untuk debugging, gunakan data contoh atau data yang sudah disamarkan.

### **12.7 Review AI-Generated Changes**

Semua perubahan yang dibuat AI harus ditinjau sebelum digunakan.

Pemeriksaan meliputi:

* Apakah perubahan sesuai permintaan?  
* Apakah ada file yang diubah tanpa alasan?  
* Apakah ada dependency baru?  
* Apakah ada konfigurasi yang berubah?  
* Apakah ada kode yang mengirim data keluar?  
* Apakah ada credential atau secret yang tertinggal?  
* Apakah perubahan memengaruhi keamanan dan business logic?  
* Apakah pengujian yang sesuai sudah dilakukan?

AI tidak boleh dianggap sebagai pihak yang dapat mengesahkan keamanan hasil kodenya sendiri.

## **13\. Software Supply Chain Security**

Software supply chain mencakup seluruh komponen dan layanan yang digunakan dalam pengembangan dan pengoperasian aplikasi.

### **13.1 Dependency Management**

* Utamakan dependency yang memang diperlukan.  
* Gunakan sumber resmi dan package manager yang sesuai.  
* Periksa identitas package dan penerbitnya.  
* Perhatikan reputasi, aktivitas pemeliharaan, dan riwayat keamanan package.  
* Hindari package yang tidak jelas asal-usulnya.  
* Periksa dependency sebelum instalasi.  
* Gunakan lockfile jika didukung package manager.  
* Tinjau perubahan versi sebelum pembaruan.  
* Hapus dependency yang tidak lagi digunakan.

### **13.2 Official Documentation**

Dokumentasi resmi menjadi sumber utama dalam penggunaan framework dan library.

Untuk proyek ini, sumber utama mencakup dokumentasi resmi CodeIgniter 4, Bootstrap, PHP, dan MySQL.

Contoh kode dari framework lain dapat digunakan sebagai referensi konsep, tetapi tidak boleh langsung dianggap kompatibel.

Setiap kode yang diadaptasi harus diperiksa terhadap dokumentasi dan versi teknologi yang benar-benar digunakan.

### **13.3 Dependency Vulnerability**

Dependency harus diperiksa secara berkala terhadap kerentanan yang diketahui.

Jika ditemukan kerentanan:

1. Identifikasi dependency dan versi terdampak.  
2. Periksa apakah dependency digunakan dalam aplikasi.  
3. Tentukan tingkat risiko.  
4. Perbarui atau ganti dependency jika diperlukan.  
5. Jalankan pengujian setelah perubahan.

### **13.4 Extensions and Development Tools**

Extension editor, plugin AI, MCP server, dan alat pengembangan lainnya juga termasuk bagian dari supply chain.

* Instal hanya alat yang diperlukan dari sumber yang dapat diverifikasi.  
* Periksa permission yang diminta oleh alat tersebut.  
* Cabut akses yang tidak lagi diperlukan.

## **14\. Source Code, Git, and Credential Security**

### **14.1 Repository Access**

* Repository harus memiliki akses terbatas.  
* Aktifkan MFA pada akun Git hosting jika tersedia.  
* Hindari membagikan akun.  
* Gunakan akun dan token masing-masing pengguna.  
* Cabut akses pengguna atau token yang tidak lagi diperlukan.

### **14.2 Branch and Change Management**

* Gunakan Git untuk melacak perubahan source code.  
* Tinjau perubahan sebelum commit dan push.  
* Periksa Git diff, terutama perubahan yang dibuat AI.  
* Lindungi branch utama dari perubahan yang tidak disengaja.  
* Perubahan penting harus dapat ditinjau sebelum digabungkan.  
* Perubahan workflow dan deployment harus diperiksa secara khusus.

### **14.3 Secret Management**

Credential harus disimpan di tempat yang sesuai, bukan di source code.

Contoh file atau data yang tidak boleh masuk repository:

* .env.  
* Password.  
* API key.  
* Database credential.  
* Private key.  
* Token layanan pihak ketiga.  
* Secret TOTP.  
* Kredensial darurat.  
* File konfigurasi yang mengandung secret.

Gunakan .gitignore dan mekanisme penyimpanan secret yang sesuai.

Perlu diingat bahwa .gitignore tidak menghapus file yang sudah terlanjur dilacak Git.

Jika secret terlanjur masuk repository:

1. Anggap secret telah bocor.  
2. Cabut atau rotasi credential.  
3. Periksa kemungkinan penyalahgunaan.  
4. Bersihkan repository sesuai kebutuhan.  
5. Jangan menganggap menghapus file dari commit terbaru sudah cukup.

### **14.4 Environment Separation**

Pisahkan konfigurasi dan credential untuk:

* Development.  
* Staging.  
* Production.

Pengujian lokal dan eksperimen AI harus menggunakan lingkungan development atau staging.

Jangan menggunakan database production sebagai tempat eksperimen.

### **14.5 Automated Workflows**

Workflow otomatis seperti GitHub Actions atau mekanisme CI/CD harus diperiksa.

* Batasi permission workflow.  
* Jangan memberikan token dengan hak berlebihan.  
* Periksa script yang dijalankan otomatis.  
* Hindari menjalankan workflow dari perubahan yang belum dipercaya.  
* Lindungi secret yang digunakan workflow.  
* Periksa perubahan konfigurasi deployment sebelum diterapkan.

## **15\. Database Security**

### **15.1 Database Access**

* Database tidak boleh diakses langsung dari browser.  
* Port database tidak boleh dibuka ke publik tanpa kebutuhan yang sah dan perlindungan memadai.  
* Akses database harus dibatasi berdasarkan kebutuhan.  
* Akun aplikasi tidak boleh menggunakan akun administrator database jika tidak diperlukan.  
* Credential database tidak boleh dimasukkan ke source code publik.

### **15.2 Database Permissions**

Gunakan akun database dengan permission minimum.

Pisahkan kebutuhan aplikasi, administrasi, migrasi, dan backup jika memungkinkan.

### **15.3 Data Integrity**

* Gunakan foreign key dan aturan integritas data.  
* Gunakan transaksi database untuk operasi yang saling berkaitan.  
* Hindari penghapusan data transaksi dan audit secara sembarangan.  
* Lindungi snapshot transaksi dari perubahan data master.  
* Perubahan stok dan saldo harus konsisten dengan ledger.  
* Operasi penting harus menjaga konsistensi data meskipun terjadi kegagalan proses.

### **15.4 Database Backup**

Backup database harus dilindungi dari akses dan penghapusan tanpa izin.

Detail mekanisme backup dan pemulihan diatur dalam dokumen 08 — Deployment and Maintenance.

## **16\. Infrastructure and Deployment Security**

### **16.1 HTTPS**

Seluruh komunikasi publik antara browser dan server harus menggunakan HTTPS.

### **16.2 Production Configuration**

* Debug mode harus dinonaktifkan di production.  
* Error detail internal tidak boleh ditampilkan kepada pengunjung.  
* Konfigurasi production harus menggunakan credential production yang terpisah.  
* File konfigurasi sensitif tidak boleh dapat diakses melalui web.  
* Directory dan permission server harus dibatasi.

### **16.3 Server Access**

* Akses server harus dibatasi.  
* Gunakan autentikasi yang aman.  
* Hindari penggunaan akun bersama.  
* Nonaktifkan akses yang tidak diperlukan.  
* Perbarui sistem operasi dan software server secara berkala.

### **16.4 Deployment**

* Source code harus ditinjau sebelum deployment.  
* Deployment harus menggunakan sumber kode yang telah diverifikasi.  
* Hindari menjalankan script deployment yang tidak diketahui.  
* Perubahan konfigurasi production harus diperiksa.  
* Sediakan prosedur rollback jika deployment menyebabkan masalah.

### **16.5 CORS**

Jika REST API digunakan lintas origin:

* Tentukan origin yang diizinkan secara eksplisit.  
* Batasi HTTP methods dan headers.  
* Jangan menggunakan konfigurasi wildcard secara sembarangan.  
* Izinkan credential hanya jika memang diperlukan.  
* CORS bukan pengganti autentikasi dan otorisasi.

### **16.6 Hosting Provider Risk**

Keamanan aplikasi tidak hanya bergantung pada penyedia hosting.

Sistem harus mempertimbangkan risiko gangguan, kehilangan akses, serangan, atau kompromi pada penyedia layanan.

Backup dan rencana pemulihan harus tetap dapat diakses ketika layanan utama mengalami gangguan.

## **17\. Backup Access Control and Recovery Security**

Backup merupakan bagian penting dari perlindungan data dan pemulihan sistem.

Prinsip:

* Backup harus memiliki pembatasan akses.  
* Backup tidak boleh hanya bergantung pada satu akun atau satu infrastruktur yang sama dengan sistem utama.  
* Akun aplikasi tidak boleh memiliki hak menghapus seluruh backup.  
* Backup harus dilindungi dari perubahan yang tidak sah.  
* Pemulihan harus menggunakan backup yang dapat diverifikasi.  
* Pengujian restore harus dilakukan secara berkala.  
* Akses terhadap backup yang mengandung data pribadi harus dibatasi.

Strategi operasional, jadwal, retensi, RPO, RTO, dan prosedur disaster recovery dijelaskan lebih lanjut dalam dokumen 08 — Deployment and Maintenance.

## **18\. Third-Party Integration Security**

Integrasi pihak ketiga harus memiliki batas akses yang jelas.

Integrasi yang direncanakan atau mungkin digunakan:

* Google OAuth.  
* Firebase Cloud Messaging.  
* Raja Ongkir.  
* Layanan hosting.  
* Layanan penyimpanan file.  
* Layanan email atau notifikasi.  
* Layanan CAPTCHA jika diperlukan.

Ketentuan:

* Gunakan credential resmi.  
* Batasi permission integrasi.  
* Simpan secret di konfigurasi server.  
* Validasi data yang diterima dari layanan eksternal.  
* Jangan mempercayai callback atau webhook tanpa verifikasi.  
* Batasi data yang dikirim kepada pihak ketiga.  
* Tinjau kebijakan keamanan dan privasi layanan yang digunakan.  
* Sediakan mekanisme pencabutan credential jika terjadi kebocoran.  
* Verifikasi CAPTCHA harus dilakukan di backend.  
* Jangan mengirim secret atau token internal kepada layanan CAPTCHA.  
* Integrasi Google OAuth hanya digunakan untuk autentikasi Customer, bukan login Admin/Owner.

## **19\. Security Incident Response**

Sistem harus memiliki prosedur penanganan jika diduga terjadi insiden keamanan.

Contoh insiden:

* Credential bocor.  
* Akun Admin diambil alih.  
* Akun Owner diambil alih.  
* Secret TOTP atau recovery codes bocor.  
* Emergency Owner Access disalahgunakan.  
* Repository mengalami perubahan tidak sah.  
* Dependency mengandung malware.  
* File mencurigakan ditemukan.  
* Server terkena malware atau ransomware.  
* Data Customer diakses tanpa izin.  
* Backup tidak dapat diakses atau dipulihkan.

### **19.1 Initial Response**

Ketika insiden terdeteksi:

1. Identifikasi sistem, akun, dan data yang mungkin terdampak.  
2. Batasi atau hentikan akses yang dicurigai.  
3. Jangan menjalankan ulang file atau script mencurigakan.  
4. Amankan log dan bukti yang tersedia.  
5. Hindari menghapus bukti sebelum dilakukan pemeriksaan.

### **19.2 Credential Compromise**

Jika credential diduga bocor:

1. Cabut token atau session yang terdampak.  
2. Rotasi password, API key, dan credential terkait.  
3. Jika secret TOTP bocor, lakukan pengaturan ulang TOTP.  
4. Jika recovery codes bocor, batalkan dan terbitkan ulang.  
5. Jika kredensial darurat bocor, cabut dan ganti kredensial tersebut.  
6. Periksa aktivitas akun.  
7. Periksa kemungkinan penggunaan credential untuk mengakses sistem lain.  
8. Pastikan credential baru tidak tersimpan di lokasi yang tidak aman.

### **19.3 Repository or Dependency Compromise**

Jika repository atau dependency diduga terkompromi:

1. Hentikan penggunaan versi yang dicurigai.  
2. Periksa perubahan source code dan konfigurasi.  
3. Periksa workflow, hooks, dan script otomatis.  
4. Periksa dependency dan package yang baru ditambahkan.  
5. Tentukan commit atau versi terakhir yang dapat dipercaya.  
6. Pulihkan dari sumber yang sudah diverifikasi.

### **19.4 System Recovery**

Pemulihan harus dilakukan dari source code, konfigurasi, dan backup yang telah diverifikasi.

Jangan menganggap server atau backup otomatis aman hanya karena berasal dari penyedia yang sama.

### **19.5 Post-Incident Review**

Setelah insiden ditangani:

* Dokumentasikan kronologi.  
* Identifikasi penyebab.  
* Tentukan data dan sistem yang terdampak.  
* Perbaiki celah keamanan.  
* Evaluasi prosedur yang gagal.  
* Perbarui dokumentasi dan kebijakan jika diperlukan.

## **20\. Related Database Tables**

Tabel yang berhubungan dengan keamanan antara lain:

| Tabel | Kegunaan |
| :---- | :---- |
| users | Data akun pengguna |
| roles | Daftar role |
| permissions | Daftar permission |
| user\_roles | Relasi pengguna dan role |
| role\_permissions | Relasi role dan permission |
| user\_auth\_providers | Hubungan akun dengan penyedia autentikasi |
| user\_two\_factor\_auth | Konfigurasi TOTP |
| user\_recovery\_codes | Recovery codes dalam bentuk hash |
| user\_sessions | Data sesi jika menggunakan penyimpanan database |
| login\_activity\_logs | Aktivitas autentikasi |
| user\_activity\_logs | Aktivitas pengguna |
| audit\_logs | Jejak perubahan penting |

Tabel dan struktur tambahan dapat ditentukan ketika kebutuhan implementasi keamanan sudah lebih jelas.

Tidak semua pengaturan keamanan harus disimpan sebagai tabel database. Beberapa lebih tepat disimpan dalam konfigurasi environment atau sistem infrastruktur.

Struktur final harus mengikuti dokumen 01 — Database and Relationships.

## **21\. Implementation Checklist**

### **Authentication and Authorization**

* \[ \] Password menggunakan hashing yang aman.  
* \[ \] Login dan logout berjalan sesuai kebijakan.  
* \[ \] Customer dapat menggunakan email atau nomor HP untuk login.  
* \[ \] Email tidak diwajibkan jika Customer sudah memiliki nomor HP.  
* \[ \] Google Sign-In Customer dikonfigurasi dengan benar.  
* \[ \] Google Sign-In tidak digunakan untuk Admin/Owner.  
* \[ \] TOTP wajib untuk Admin dan Owner.  
* \[ \] TOTP opsional dan disarankan untuk Customer.  
* \[ \] Secret TOTP dilindungi dengan enkripsi.  
* \[ \] Recovery codes tersedia dan hanya dapat digunakan satu kali.  
* \[ \] Emergency Owner Access tersedia dengan pembatasan khusus.  
* \[ \] Session dan token terlindungi.  
* \[ \] RBAC diterapkan di backend.  
* \[ \] Customer tidak dapat mengakses data Customer lain.  
* \[ \] Admin hanya memiliki permission yang diperlukan.

### **Login and Abuse Protection**

* \[ \] Endpoint autentikasi memiliki rate limiting.  
* \[ \] Percobaan login berulang ditangani secara aman.  
* \[ \] CAPTCHA adaptif diterapkan jika diperlukan.  
* \[ \] CAPTCHA diverifikasi di backend.  
* \[ \] Kegagalan layanan CAPTCHA ditangani dengan aman.  
* \[ \] Pesan kesalahan login tidak membocorkan informasi akun.  
* \[ \] Aktivitas autentikasi penting dicatat.

### **Application Security**

* \[ \] Validasi backend diterapkan.  
* \[ \] SQL injection dicegah.  
* \[ \] XSS dicegah.  
* \[ \] CSRF dikonfigurasi.  
* \[ \] Mass assignment dicegah.  
* \[ \] File upload divalidasi.  
* \[ \] Akses file privat dibatasi.  
* \[ \] Perhitungan harga dan transaksi dilakukan di backend.  
* \[ \] Perubahan stok dan status transaksi mengikuti validasi backend.

### **AI and Development Security**

* \[ \] File instruksi AI diperiksa.  
* \[ \] Repository eksternal diperiksa sebelum digunakan.  
* \[ \] Akses AI agent dibatasi.  
* \[ \] Perintah terminal dan script diperiksa.  
* \[ \] AI tidak memiliki credential production.  
* \[ \] Perubahan AI ditinjau sebelum diterapkan.  
* \[ \] Dependency baru diperiksa.  
* \[ \] Git diff diperiksa sebelum commit dan push.  
* \[ \] Secret tidak masuk repository.  
* \[ \] Workflow otomatis diperiksa.

### **Infrastructure and Recovery**

* \[ \] HTTPS aktif.  
* \[ \] Debug mode production dinonaktifkan.  
* \[ \] Database tidak terbuka untuk akses publik yang tidak diperlukan.  
* \[ \] Credential development dan production dipisahkan.  
* \[ \] Backup terlindungi.  
* \[ \] Restore pernah diuji.  
* \[ \] Prosedur penanganan insiden tersedia.

Checklist ini digunakan sebagai acuan implementasi dan pengujian. Tidak semua item harus selesai sekaligus pada tahap awal, tetapi item yang relevan harus diselesaikan sebelum fitur atau sistem terkait dipublikasikan.

## **22\. Open Decisions**

Hal-hal berikut belum ditetapkan secara final dan perlu dibahas sebelum implementasi terkait.

### **Authentication**

* Apakah email Customer wajib diverifikasi?  
* Bagaimana mekanisme password reset otomatis ketika layanan email belum tersedia?  
* Bagaimana prosedur pemulihan Customer yang hanya memiliki nomor HP?  
* Berapa masa berlaku session?  
* Bagaimana mekanisme pencabutan session dan token?  
* Bagaimana prosedur pemulihan Admin selain Owner jika perangkat TOTP dan recovery codes tidak tersedia?

### **Authorization**

* Rincian permission final untuk setiap role.  
* Apakah tindakan sensitif tertentu membutuhkan persetujuan pengguna lain?  
* Apakah ada pembatasan akses berdasarkan waktu atau kondisi tertentu?  
* Apakah satu pengguna boleh memiliki beberapa role?

### **CAPTCHA and Abuse Protection**

* Penyedia CAPTCHA yang akan digunakan.  
* Ambang aktivitas yang memicu CAPTCHA.  
* Kebijakan rate limiting untuk masing-masing endpoint.  
* Mekanisme penanganan ketika penyedia CAPTCHA tidak tersedia.

### **Logging and Privacy**

* Berapa lama login activity logs disimpan?  
* Berapa lama user activity logs dan audit logs disimpan?  
* Bagaimana kebijakan penghapusan atau anonimisasi data pribadi?  
* Data apa saja yang boleh dicatat dalam log?

### **AI Coding Agent and Development**

* AI coding agent apa yang akan digunakan?  
* Apakah agent boleh menjalankan terminal?  
* Bagaimana mekanisme persetujuan instalasi dependency?  
* Apakah repository akan menggunakan branch protection?  
* Pemeriksaan keamanan otomatis apa yang akan digunakan?  
* Bagaimana prosedur review sebelum deployment?

### **Infrastructure and Recovery**

* Penyedia hosting yang akan digunakan.  
* Mekanisme penyimpanan secret.  
* Lokasi dan media backup.  
* Jadwal dan retensi backup.  
* RPO dan RTO.  
* Mekanisme pemulihan saat hosting utama tidak tersedia.  
* Detail teknis penyimpanan dan rotasi kredensial Emergency Owner Access.

### **Third-Party Integration**

* Mekanisme autentikasi REST API.  
* Mekanisme verifikasi webhook jika digunakan.  
* Kebijakan akses Google OAuth.  
* Kebijakan akses layanan notifikasi.  
* Kebijakan akses layanan penyimpanan file.

## **23\. Document Maintenance**

Dokumen ini harus diperbarui ketika terdapat perubahan penting pada:

* Arsitektur aplikasi.  
* Mekanisme autentikasi dan otorisasi.  
* Role dan permission.  
* Infrastruktur dan deployment.  
* Integrasi pihak ketiga.  
* Prosedur keamanan pengembangan.  
* Hasil evaluasi insiden keamanan.

Setiap perubahan harus mempertahankan keputusan yang masih berlaku dan menjelaskan keputusan lama yang digantikan.

Dokumen ini menjadi acuan keamanan untuk Customer Platform, Admin Platform, backend, database, dan proses pengembangan Jajan Buku Jogja.

&nbsp;