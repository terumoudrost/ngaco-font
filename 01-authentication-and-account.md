# **Modul 01 — Authentication and Account**

**Project:** Bookstore E-Commerce Platform — Jajan Buku Jogja  
&nbsp;**Last Updated:** 2026-12-19  
&nbsp;**Status:** Draft — perlu ditinjau sebelum implementasi

## **1\. Tujuan Modul**

Modul Authentication and Account mengatur proses autentikasi, pengelolaan akun, dan keamanan akses pengguna pada platform Jajan Buku Jogja.

Modul ini mencakup:

* Registrasi dan login Customer.  
* Login menggunakan email atau nomor HP.  
* Google Sign-In untuk Customer.  
* Pengelolaan profil dan informasi akun.  
* Pengelolaan password.  
* Two-Factor Authentication (2FA) menggunakan TOTP.  
* Recovery Codes.  
* Pemulihan akun.  
* Autentikasi Admin dan Owner.  
* Emergency Owner Access.

## **2\. Ruang Lingkup**

### **2.1 Termasuk**

* Registrasi Customer.  
* Login dan logout.  
* Login menggunakan email atau nomor HP dan password.  
* Google Sign-In untuk Customer.  
* Pengelolaan profil Customer.  
* Pengelolaan password.  
* Verifikasi dan pemulihan akun.  
* Pengelolaan sesi login.  
* Login Admin dan Owner.  
* Aktivasi dan pengelolaan TOTP.  
* Recovery Codes.  
* Emergency Owner Access.  
* Perlindungan autentikasi melalui rate limiting dan CAPTCHA adaptif.

### **2.2 Tidak termasuk**

* Pengelolaan katalog, produk, dan SKU.  
* Pengelolaan transaksi dan pembayaran.  
* Pengelolaan alamat pengiriman dan checkout.  
* Pengelolaan detail RBAC dan permission.  
* Pengiriman email transaksional secara menyeluruh.  
* Integrasi WhatsApp Business API atau layanan SMS OTP.

## **3\. Business Rules**

### **3.1 Jenis Akun**

Platform memiliki dua kelompok akun:

1. Customer.  
2. Admin, termasuk Owner.

Registrasi Admin tidak tersedia untuk publik. Akun Admin dibuat atau diundang melalui mekanisme yang dikendalikan pihak berwenang.

### **3.2 Registrasi Customer**

* Customer dapat mendaftar menggunakan email, nomor HP, atau keduanya.  
* Minimal salah satu dari email atau nomor HP harus tersedia.  
* Email tidak wajib apabila Customer menggunakan nomor HP.  
* Email dan nomor HP harus unik apabila diisi.  
* Email dan nomor HP harus dinormalisasi sebelum disimpan dan dibandingkan.  
* Password wajib dibuat untuk registrasi menggunakan metode email/nomor HP.  
* Google Sign-In dapat digunakan untuk registrasi atau login.  
* Sistem tidak boleh membuat akun ganda secara otomatis ketika identitas Google berkaitan dengan akun yang sudah ada.  
* Verifikasi email atau nomor HP mengikuti mekanisme verifikasi yang tersedia.

### **3.3 Login Customer**

* Customer dapat login menggunakan email atau nomor HP dan password.  
* Form login menggunakan satu kolom identitas dengan label Email atau Nomor HP.  
* Google Sign-In tersedia sebagai alternatif.  
* Customer yang belum mengaktifkan TOTP dapat login menggunakan autentikasi normal.  
* Customer yang sudah mengaktifkan TOTP wajib memasukkan kode authenticator setelah autentikasi utama berhasil.

### **3.4 Pengelolaan Password**

* Password disimpan menggunakan algoritma password hashing yang aman dan didukung framework.  
* Password tidak boleh disimpan sebagai plaintext.  
* Password tidak boleh dicatat dalam log.  
* Password tidak boleh disimpan di repository.  
* Perubahan password memerlukan verifikasi identitas yang sesuai.  
* Password baru harus memenuhi kebijakan keamanan.  
* Sistem tidak boleh menampilkan atau mengirimkan password lama kepada pengguna.

### **3.5 Google Sign-In**

* Google Sign-In hanya digunakan untuk autentikasi Customer.  
* Google OAuth bukan integrasi Google Workspace.  
* Admin dan Owner menggunakan mekanisme autentikasi internal.  
* Token dan hasil autentikasi Google harus divalidasi di backend.  
* Pengaitan akun Google dengan akun yang sudah ada harus melalui proses yang aman.  
* Sistem tidak boleh menggabungkan dua akun hanya berdasarkan kesamaan informasi yang belum diverifikasi.

### **3.6 Two-Factor Authentication (2FA)**

Platform menggunakan TOTP (Time-Based One-Time Password).

Kebijakan berdasarkan jenis akun:

| Jenis akun | Kebijakan |
| :---- | :---- |
| Owner | Wajib |
| Admin | Wajib |
| Customer | Opsional, sangat disarankan |

Ketentuan:

* TOTP menggunakan aplikasi authenticator yang kompatibel dengan standar TOTP.  
* Contoh aplikasi: Google Authenticator, Microsoft Authenticator, dan Aegis.  
* Kode autentikasi terdiri dari enam digit dan berubah secara berkala.  
* Kode dibuat langsung oleh aplikasi authenticator.  
* TOTP tidak memerlukan pengiriman kode melalui SMS, email, atau WhatsApp.  
* TOTP tidak memerlukan langganan layanan OTP eksternal.  
* Customer dapat mengaktifkan atau menonaktifkan TOTP melalui pengaturan keamanan setelah verifikasi identitas.  
* Admin dan Owner wajib mengaktifkan TOTP sebelum dapat menggunakan akses operasional normal.  
* Admin atau Owner yang belum menyelesaikan aktivasi hanya boleh mengakses proses aktivasi keamanan yang diperlukan.  
* Customer yang belum mengaktifkan TOTP tetap dapat menggunakan seluruh fitur sesuai hak aksesnya.

### **3.7 Aktivasi TOTP**

* Sistem menghasilkan secret TOTP yang unik untuk setiap akun.  
* Sistem menampilkan QR code untuk dipindai melalui aplikasi authenticator.  
* Secret belum dianggap aktif sebelum pengguna berhasil memasukkan kode verifikasi pertama.  
* Secret TOTP harus disimpan menggunakan perlindungan yang memadai, termasuk enkripsi.  
* QR code dan secret hanya ditampilkan pada proses aktivasi.  
* Secret tidak boleh ditampilkan kembali secara bebas setelah aktivasi selesai.

### **3.8 Recovery Codes**

* Sistem menyediakan recovery codes ketika TOTP diaktifkan.  
* Recovery codes digunakan ketika pengguna kehilangan akses ke aplikasi authenticator.  
* Setiap recovery code hanya dapat digunakan satu kali.  
* Recovery codes disimpan dalam bentuk hash yang aman.  
* Sistem menampilkan recovery codes pada saat penerbitan agar pengguna dapat menyimpannya di tempat aman.  
* Pengguna dapat membuat ulang recovery codes setelah verifikasi identitas.  
* Penerbitan ulang membatalkan recovery codes sebelumnya.  
* Recovery codes tidak boleh dicatat dalam log.

### **3.9 Emergency Owner Access**

Emergency Owner Access merupakan jalur pemulihan khusus Owner apabila autentikasi normal tidak dapat digunakan, misalnya HP Owner rusak, hilang, atau aplikasi authenticator tidak dapat diakses.

Ketentuan:

* Hanya berlaku untuk akun Owner.  
* Tidak tersedia untuk Customer maupun Admin operasional.  
* Memiliki jalur akses dan nama fitur khusus yang tidak ditampilkan dalam navigasi umum.  
* Nama khusus atau URL yang tidak dipublikasikan bukan pengganti autentikasi yang kuat.  
* Menggunakan kredensial darurat yang terpisah dari password login normal.  
* Kredensial darurat harus kuat dan disimpan secara offline di tempat aman.  
* Jalur darurat tidak menggunakan TOTP sebagai syarat masuk.  
* Tetap dilindungi validasi backend, rate limiting, dan audit logging.  
* Penggunaan Emergency Owner Access harus tercatat dalam audit log.  
* Penggunaan akses darurat memicu notifikasi keamanan setelah akses berhasil.  
* Akses darurat dibatasi untuk pemulihan keamanan Owner, termasuk pengaturan ulang atau pendaftaran ulang TOTP.  
* Akses ini tidak boleh menjadi metode login sehari-hari.  
* Setelah pemulihan, kredensial darurat harus dievaluasi dan diperbarui jika diperlukan.  
* Mekanisme teknis dan prosedur penyimpanan kredensial darurat mengikuti dokumen Security.

### **3.10 Pemulihan Akun**

* Pemulihan akun harus melalui proses verifikasi identitas.  
* Jika Customer memiliki email terverifikasi, email dapat menjadi salah satu jalur pemulihan.  
* Jika Customer hanya menggunakan nomor HP, sistem tidak boleh mengasumsikan bahwa SMS OTP tersedia.  
* Pada tahap awal, pemulihan yang memerlukan verifikasi tambahan dapat ditangani secara manual oleh Admin melalui prosedur aman.  
* Admin tidak boleh mengetahui atau meminta password pengguna.  
* Pemulihan akun Admin dan Owner mengikuti prosedur keamanan khusus.  
* Pemulihan akses harus dicatat sesuai kebijakan audit.

### **3.11 Perlindungan Autentikasi**

* Endpoint autentikasi harus menerapkan rate limiting.  
* Percobaan gagal berulang dapat memicu penundaan atau pembatasan sementara.  
* CAPTCHA diterapkan secara adaptif apabila sistem mendeteksi aktivitas mencurigakan.  
* CAPTCHA tidak harus ditampilkan pada setiap login normal.  
* CAPTCHA bukan pengganti rate limiting dan validasi backend.  
* Pesan kesalahan tidak boleh membocorkan apakah email atau nomor HP tertentu terdaftar.  
* Penguncian akun permanen akibat percobaan login gagal harus dihindari.

## **4\. User Flow**

### **4.1 Registrasi Customer**

1. Customer membuka halaman registrasi.  
2. Customer memasukkan email, nomor HP, atau keduanya.  
3. Customer memasukkan password dan konfirmasi password.  
4. Sistem memvalidasi format dan keunikan identitas.  
5. Jika diperlukan, sistem meminta CAPTCHA.  
6. Sistem membuat akun Customer.  
7. Sistem menjalankan verifikasi identitas jika diperlukan.  
8. Customer diarahkan ke halaman yang sesuai setelah registrasi berhasil.

### **4.2 Login Customer dengan Email atau Nomor HP**

1. Customer membuka halaman login.  
2. Customer memasukkan email atau nomor HP.  
3. Customer memasukkan password.  
4. Sistem memvalidasi identitas dan password.  
5. Jika aktivitas mencurigakan terdeteksi, sistem meminta CAPTCHA.  
6. Jika TOTP belum aktif, Customer langsung masuk setelah autentikasi berhasil.  
7. Jika TOTP aktif, sistem meminta kode authenticator.  
8. Setelah seluruh proses berhasil, Customer diarahkan ke halaman tujuan.

### **4.3 Google Sign-In**

1. Customer memilih Google Sign-In.  
2. Sistem mengarahkan Customer ke proses autentikasi Google.  
3. Customer menyelesaikan autentikasi dan memberikan persetujuan yang diperlukan.  
4. Backend memvalidasi hasil autentikasi.  
5. Sistem memeriksa apakah identitas Google sudah terhubung dengan akun.  
6. Jika sudah terhubung, Customer masuk ke akun tersebut.  
7. Jika belum terhubung, sistem menjalankan proses pembuatan atau pengaitan akun sesuai aturan keamanan.  
8. Customer diarahkan ke halaman tujuan.

### **4.4 Aktivasi TOTP Customer**

1. Customer membuka pengaturan keamanan akun.  
2. Customer memilih Aktifkan Two-Factor Authentication.  
3. Sistem meminta verifikasi identitas.  
4. Sistem menampilkan QR code dan petunjuk aktivasi.  
5. Customer memindai QR code menggunakan aplikasi authenticator.  
6. Customer memasukkan kode enam digit.  
7. Sistem memvalidasi kode.  
8. Jika valid, TOTP diaktifkan.  
9. Sistem menampilkan recovery codes.  
10. Customer menyimpan recovery codes di tempat aman.

### **4.5 Login Admin/Owner**

1. Admin atau Owner membuka halaman login dashboard.  
2. Pengguna memasukkan identitas login dan password.  
3. Sistem memvalidasi autentikasi utama.  
4. Sistem meminta kode TOTP.  
5. Pengguna memasukkan kode authenticator.  
6. Sistem memvalidasi kode.  
7. Sistem memeriksa hak akses akun.  
8. Jika seluruh proses berhasil, pengguna masuk ke dashboard sesuai permission.

### **4.6 Aktivasi TOTP Admin/Owner**

1. Admin atau Owner menyelesaikan autentikasi utama.  
2. Jika TOTP belum aktif, sistem mengarahkan ke halaman aktivasi.  
3. Sistem menampilkan QR code.  
4. Pengguna memindai QR code.  
5. Pengguna memasukkan kode verifikasi.  
6. Sistem mengaktifkan TOTP.  
7. Sistem menampilkan recovery codes.  
8. Pengguna menyimpannya di tempat aman.  
9. Akses operasional normal tersedia setelah aktivasi selesai.

### **4.7 Pemulihan Menggunakan Recovery Codes**

1. Pengguna memasukkan identitas dan password.  
2. Sistem meminta kode TOTP.  
3. Pengguna memilih pemulihan menggunakan recovery code.  
4. Pengguna memasukkan recovery code.  
5. Sistem memvalidasi kode dan memastikan kode belum digunakan.  
6. Jika valid, kode ditandai sudah digunakan.  
7. Pengguna dapat melanjutkan login.  
8. Sistem mengingatkan pengguna untuk memperbarui recovery codes jika jumlahnya sudah sedikit.

### **4.8 Emergency Owner Access**

1. Owner membuka jalur Emergency Owner Access.  
2. Owner memasukkan identitas dan kredensial darurat.  
3. Backend memvalidasi kredensial dan membatasi percobaan.  
4. Jika valid, sistem memberikan sesi khusus untuk pemulihan.  
5. Sistem mencatat penggunaan akses darurat.  
6. Owner melakukan pemulihan, seperti mengatur ulang TOTP.  
7. Sistem mewajibkan pengaturan ulang keamanan sebelum Owner kembali menggunakan akses normal.  
8. Sistem mengirimkan notifikasi keamanan setelah akses berhasil.

## **5\. UI/UX**

### **5.1 Halaman**

Customer:

* Login.  
* Registrasi.  
* Lupa password.  
* Verifikasi identitas.  
* Pengaturan profil.  
* Pengaturan keamanan akun.  
* Aktivasi TOTP.  
* Tampilan recovery codes.  
* Verifikasi TOTP saat login.

Admin/Owner:

* Login dashboard.  
* Verifikasi TOTP.  
* Aktivasi TOTP awal.  
* Pemulihan akses.  
* Emergency Owner Access.

### **5.2 Layout**

* Halaman login dan registrasi menggunakan layout sederhana.  
* Form login Customer memiliki satu kolom identitas berlabel Email atau Nomor HP.  
* Google Sign-In ditampilkan sebagai alternatif.  
* Pengaturan keamanan memisahkan informasi password dan 2FA.  
* Aktivasi TOTP menampilkan QR code, instruksi, dan kolom verifikasi.  
* Recovery codes ditampilkan dengan instruksi penyimpanan yang aman.  
* Emergency Owner Access tidak ditampilkan dalam navigasi umum.

### **5.3 Komponen**

* Input email atau nomor HP.  
* Input password.  
* Input konfirmasi password.  
* Tombol tampil/sembunyikan password.  
* Tombol login dan registrasi.  
* Tombol Google Sign-In.  
* CAPTCHA jika diperlukan.  
* Input kode TOTP enam digit.  
* QR code aktivasi authenticator.  
* Daftar recovery codes.  
* Tombol salin recovery codes.  
* Informasi status 2FA.  
* Tombol aktifkan/nonaktifkan TOTP.  
* Informasi sesi dan aktivitas login jika tersedia.

### **5.4 Interaksi**

* Validasi format input dilakukan di frontend dan backend.  
* Password dapat ditampilkan atau disembunyikan.  
* Tombol submit menampilkan loading state.  
* Pesan kesalahan ditampilkan tanpa membocorkan informasi sensitif.  
* Input kode TOTP mendukung keyboard numerik pada perangkat mobile.  
* Pengguna mendapat konfirmasi setelah aktivasi atau penonaktifan TOTP.  
* Recovery codes dapat disalin dan pengguna diberi peringatan agar tidak membagikannya.  
* Customer mendapat anjuran mengaktifkan TOTP tanpa menghambat aktivitas belanja.

### **5.5 Responsive Behavior**

* Seluruh halaman menggunakan pendekatan mobile-first.  
* Formulir nyaman digunakan pada layar kecil.  
* QR code dan instruksi TOTP tetap terbaca pada perangkat mobile.  
* Layout menyesuaikan layar desktop dan tablet.  
* Input kode TOTP mendukung keyboard numerik.

## **6\. Backend Logic**

### **6.1 Proses**

* Validasi dan normalisasi email serta nomor HP.  
* Pemeriksaan keunikan identitas akun.  
* Password hashing dan verifikasi password.  
* Pembuatan dan pengelolaan sesi.  
* Validasi token Google Sign-In.  
* Pengaitan identitas Google dengan akun Customer.  
* Pembuatan secret TOTP.  
* Pembuatan dan validasi kode TOTP.  
* Pembuatan dan validasi recovery codes.  
* Pemulihan dan pendaftaran ulang TOTP.  
* Validasi Emergency Owner Access.  
* Rate limiting dan CAPTCHA adaptif.  
* Pencatatan login dan aktivitas keamanan.

### **6.2 Validasi**

* Email harus mengikuti format valid.  
* Nomor HP harus dinormalisasi ke format konsisten.  
* Email dan nomor HP harus unik apabila diisi.  
* Minimal salah satu identitas login harus tersedia.  
* Password harus memenuhi kebijakan keamanan.  
* Kode TOTP harus valid sesuai toleransi waktu.  
* Recovery code hanya dapat digunakan satu kali.  
* Admin dan Owner tidak dapat menggunakan akses operasional normal sebelum TOTP aktif.  
* Emergency Owner Access hanya dapat digunakan oleh Owner yang berwenang.  
* Seluruh validasi penting wajib dilakukan di backend.

### **6.3 Status dan Transisi**

Status akun dan status autentikasi harus dibedakan.

Status akun dapat mencakup:

* Aktif.  
* Nonaktif.  
* Belum terverifikasi.  
* Ditangguhkan jika kebijakan sistem memerlukannya.

Status TOTP dapat mencakup:

* Belum diaktifkan.  
* Menunggu verifikasi aktivasi.  
* Aktif.  
* Dinonaktifkan.  
* Pemulihan diperlukan.

### **6.4 Error Handling**

* Identitas atau password salah.  
* Akun tidak aktif.  
* Identitas sudah digunakan.  
* Kode TOTP salah atau kedaluwarsa.  
* Recovery code tidak valid atau sudah digunakan.  
* Token Google tidak valid.  
* CAPTCHA gagal.  
* Percobaan autentikasi terlalu banyak.  
* Sesi kedaluwarsa.  
* Kegagalan penyimpanan atau proses autentikasi.

Pesan kesalahan login tidak boleh membedakan secara terbuka apakah email atau nomor HP terdaftar.

## **7\. Database Interaction**

Struktur final mengikuti dokumen Database and Relationships.

### **7.1 Tabel terkait**

* `users`: data akun pengguna.  
* `user_auth_providers`: hubungan akun dengan penyedia autentikasi eksternal seperti Google, jika diperlukan.  
* `user_two_factor_auth`: konfigurasi TOTP dan status 2FA.  
* `user_recovery_codes`: recovery codes dalam bentuk hash dan status penggunaannya.  
* `user_sessions`: sesi aktif jika pengelolaan sesi menggunakan database.  
* `login_activity_logs`: catatan aktivitas autentikasi.  
* `user_activity_logs`: catatan aktivitas pengguna.  
* `audit_logs`: catatan perubahan penting.

### **7.2 Operasi Database**

* Membuat akun Customer.  
* Memperbarui profil dan identitas akun.  
* Menyimpan password hash.  
* Menyimpan hubungan akun dengan Google.  
* Menyimpan secret TOTP dengan enkripsi.  
* Menyimpan recovery codes dalam bentuk hash.  
* Memperbarui status 2FA.  
* Menandai recovery code sudah digunakan.  
* Mencatat sesi dan aktivitas login.  
* Mencatat pemulihan akun dan penggunaan Emergency Owner Access.

Secret TOTP, password, token, dan recovery codes tidak boleh dicatat dalam log dalam bentuk aslinya.

## **8\. Authorization**

* Customer hanya dapat mengakses dan mengubah data akunnya sendiri.  
* Customer tidak dapat mengakses dashboard Admin.  
* Admin hanya dapat mengakses fitur sesuai permission.  
* Owner memiliki hak akses tertinggi sesuai kebijakan RBAC.  
* Login berhasil tidak otomatis memberikan hak akses ke seluruh modul.  
* Otorisasi diperiksa di backend pada setiap permintaan yang memerlukan hak khusus.  
* Aktivasi, penonaktifan, dan pemulihan 2FA memerlukan verifikasi sesuai tingkat risiko.  
* Emergency Owner Access hanya memberikan akses khusus untuk pemulihan keamanan Owner.

## **9\. API / Server Actions**

Nama endpoint berikut bersifat konseptual dan dapat disesuaikan saat implementasi.

### **9.1 Customer Authentication**

* `POST /auth/register`  
* `POST /auth/login`  
* `POST /auth/logout`  
* `POST /auth/google`  
* `POST /auth/forgot-password`  
* `POST /auth/reset-password`  
* `POST /auth/verify`

### **9.2 Account Management**

* `GET /account/profile`  
* `PUT /account/profile`  
* `PUT /account/password`  
* `GET /account/security`

### **9.3 Two-Factor Authentication**

* `POST /account/2fa/setup`  
* `POST /account/2fa/verify-setup`  
* `POST /account/2fa/verify`  
* `POST /account/2fa/disable`  
* `POST /account/2fa/recovery-codes/regenerate`  
* `POST /account/2fa/recover`

### **9.4 Admin Authentication and Recovery**

* `POST /admin/auth/login`  
* `POST /admin/auth/verify-totp`  
* `POST /admin/auth/emergency-access`  
* `POST /admin/auth/recover-2fa`

Semua endpoint wajib menerapkan autentikasi, otorisasi, validasi, rate limiting, dan pencatatan aktivitas sesuai konteksnya.

## **10\. Notification**

Notifikasi terkait modul:

* Konfirmasi pendaftaran akun.  
* Informasi verifikasi identitas jika diperlukan.  
* Informasi perubahan password.  
* Informasi aktivasi atau penonaktifan TOTP.  
* Informasi pemulihan akun.  
* Peringatan aktivitas login mencurigakan.  
* Notifikasi penggunaan Emergency Owner Access.  
* Pengingat keamanan agar Customer mengaktifkan TOTP.

Kanal notifikasi mengikuti layanan yang tersedia. Autentikasi normal tidak boleh bergantung pada WhatsApp Business API atau SMS OTP berbayar.

## **11\. Edge Cases**

* Customer mendaftar menggunakan nomor HP tanpa email.  
* Customer mendaftar menggunakan email tanpa nomor HP.  
* Customer memiliki email dan nomor HP sekaligus.  
* Email atau nomor HP sudah digunakan akun lain.  
* Customer kehilangan akses ke email atau nomor HP.  
* Customer lupa password.  
* Customer kehilangan HP yang berisi authenticator.  
* Customer kehilangan seluruh recovery codes.  
* Admin kehilangan HP yang berisi authenticator.  
* HP Owner rusak atau hilang.  
* Recovery code sudah pernah digunakan.  
* Kode TOTP tidak cocok karena perbedaan waktu perangkat.  
* Akun Google sudah terhubung ke akun Customer berbeda.  
* Login dilakukan berulang kali dengan password salah.  
* Bot mencoba melakukan registrasi atau login massal.  
* CAPTCHA tidak dapat dimuat.  
* Sesi login digunakan setelah logout atau kedaluwarsa.  
* Emergency Owner Access dicoba pihak yang tidak berwenang.  
* Kredensial darurat bocor atau perlu diganti.  
* Aktivasi TOTP terhenti sebelum verifikasi selesai.

## **12\. Acceptance Criteria**

Modul dianggap selesai apabila:

1. Customer dapat registrasi menggunakan email atau nomor HP sesuai aturan.  
2. Customer dapat login menggunakan email atau nomor HP dan password.  
3. Customer dapat menggunakan Google Sign-In.  
4. Sistem mencegah duplikasi identitas akun.  
5. Password disimpan menggunakan hashing yang aman.  
6. Customer dapat mengelola profil dan password.  
7. Customer dapat mengaktifkan dan menonaktifkan TOTP melalui proses verifikasi.  
8. Customer yang mengaktifkan TOTP harus melewati verifikasi TOTP saat login.  
9. Customer yang belum mengaktifkan TOTP tetap dapat login normal.  
10. Sistem memberikan anjuran kepada Customer untuk mengaktifkan TOTP.  
11. Admin dan Owner wajib menggunakan TOTP untuk login normal.  
12. Sistem dapat menerbitkan dan memvalidasi recovery codes.  
13. Recovery code hanya dapat digunakan satu kali.  
14. Owner memiliki jalur Emergency Owner Access yang terpisah dan terlindungi.  
15. Emergency Owner Access tidak dapat digunakan Admin operasional atau Customer.  
16. Aktivitas pemulihan dan akses darurat tercatat dalam audit log.  
17. Endpoint autentikasi menerapkan rate limiting.  
18. CAPTCHA dapat ditampilkan secara adaptif saat aktivitas mencurigakan terdeteksi.  
19. Pesan kesalahan autentikasi tidak membocorkan informasi sensitif.  
20. Seluruh autentikasi dan otorisasi divalidasi di backend.  
21. Halaman autentikasi dapat digunakan pada perangkat mobile dan desktop.

## **13\. Open Questions**

1. Penyedia CAPTCHA yang sesuai dengan kebutuhan biaya, privasi, dan integrasi.  
2. Penyedia email untuk verifikasi dan pemulihan akun otomatis.  
3. Detail prosedur pemulihan Customer tanpa email atau layanan OTP.  
4. Detail kebijakan verifikasi email dan nomor HP.  
5. Detail teknis penyimpanan dan penggantian kredensial Emergency Owner Access.  
6. Durasi sesi, masa berlaku, dan pencabutan sesi pada perangkat lain.  
7. Frekuensi dan bentuk pengingat TOTP untuk Customer.

Detail kebijakan keamanan umum mengikuti dokumen 02 — Security and Permissions. Detail integrasi mengikuti dokumen 06 — Integrations and Third-Party Services.

&nbsp;

&nbsp;