# **System Architecture**

**Status dokumen:** Draft arsitektur  
&nbsp;**Tanggal:** 19 Desember 2026

## **1\. Gambaran Arsitektur**

Jajan Buku Jogja merupakan platform e-commerce buku berbasis website responsif dan Progressive Web App (PWA).

Sistem terdiri dari dua area aplikasi:

1. **Customer Platform:** website untuk pelanggan, termasuk katalog, pencarian, pembelian, Preorder, akun, dan informasi pesanan.  
2. **Admin Dashboard:** aplikasi internal untuk pengelolaan katalog, SKU, stok, pengadaan, pesanan, pembayaran, pengiriman, promosi, pengguna, dan laporan.

Kedua area menggunakan backend bersama berbasis CodeIgniter 4 dan database MySQL.

Prinsip arsitektur:

* Backend menjadi sumber utama aturan bisnis, validasi, otorisasi, dan pemrosesan transaksi.  
* Customer dan admin dipisahkan secara logis, tetapi tidak menduplikasi sistem bisnis.  
* Database utama hanya satu.  
* Arsitektur dibuat modular agar fitur dapat dikembangkan bertahap.  
* Keamanan, konsistensi data, performa mobile, aksesibilitas, dan SEO menjadi pertimbangan sejak awal.  
* Teknologi tambahan hanya digunakan apabila memberikan manfaat yang jelas.

## **2\. Arsitektur Aplikasi dan Pemisahan Area**

### **2.1 Customer Platform**

Customer Platform menggunakan halaman yang dihasilkan langsung oleh CodeIgniter 4 melalui server-side rendering (SSR).

Teknologi utama:

* PHP dan CodeIgniter 4\.  
* HTML semantik.  
* Bootstrap 5\.  
* Sass dan custom CSS.  
* JavaScript biasa (vanilla JavaScript).

Halaman customer harus dapat menampilkan konten utama melalui HTML yang dihasilkan server tanpa bergantung pada JavaScript untuk menampilkan informasi penting.

Pendekatan ini dipilih untuk mendukung SEO, performa, kompatibilitas perangkat, dan kesederhanaan pemeliharaan.

### **2.2 Admin Dashboard**

Admin Dashboard merupakan area aplikasi terpisah dari Customer Platform.

Teknologi awal tetap menggunakan:

* CodeIgniter 4\.  
* HTML.  
* Bootstrap 5\.  
* JavaScript biasa.

Admin Dashboard dapat menggunakan interaksi JavaScript lebih banyak apabila diperlukan untuk mendukung proses operasional.

Tidak diwajibkan menggunakan framework frontend SPA.

### **2.3 Pemisahan domain**

Customer dan admin dapat ditempatkan pada subdomain berbeda di bawah satu domain utama.

Contoh konseptual:

* `www.domain.com` untuk Customer Platform.  
* `admin.domain.com` untuk Admin Dashboard.

Pemisahan domain dan konfigurasi deployment ditentukan ketika hosting dipilih.

Kedua area tetap menggunakan backend dan database yang sama. Session, autentikasi, dan otorisasi customer serta admin harus dipisahkan secara aman.

## **3\. Backend Architecture**

### **3.1 Teknologi**

* Bahasa pemrograman: PHP.  
* Framework: CodeIgniter 4\.  
* Database: MySQL.  
* Pola aplikasi: Model-View-Controller (MVC).  
* REST API: disediakan untuk kebutuhan integrasi dan komunikasi data yang memerlukannya.

Gunakan versi stabil yang masih mendapatkan dukungan keamanan dan kompatibel dengan dependency yang digunakan ketika implementasi dimulai.

### **3.2 Pembagian tanggung jawab**

Backend mengikuti pemisahan tanggung jawab berikut:

1. **Controller Layer**  
   1. Menerima request.  
   2. Memeriksa request dasar.  
   3. Memanggil service yang sesuai.  
   4. Mengembalikan response.  
2. **Service Layer**  
   1. Menjalankan aturan bisnis.  
   2. Mengatur proses lintas modul.  
   3. Mengelola transaksi database.  
   4. Menjadi tempat utama logika proses yang harus konsisten.  
3. **Model/Data Access Layer**  
   1. Mengakses dan memanipulasi data.  
   2. Menjalankan query database.  
   3. Menjaga hubungan data sesuai kebutuhan.  
4. **View Layer**  
   1. Menampilkan halaman HTML.  
   2. Tidak menjadi tempat aturan bisnis.  
   3. Tidak bertanggung jawab atas validasi dan otorisasi utama.

Repository pattern dapat digunakan apabila kompleksitas akses data memang membutuhkannya. Tidak perlu diterapkan secara berlebihan pada seluruh model.

### **3.3 Prinsip implementasi**

* Controller tidak boleh menampung seluruh aturan bisnis.  
* Aturan bisnis kritis harus berada di backend.  
* Validasi backend tetap wajib meskipun frontend telah melakukan validasi.  
* Proses bisnis yang sama harus menggunakan service yang sama meskipun dipanggil dari halaman berbeda.  
* Hindari duplikasi logika bisnis.  
* Gunakan dependency dan library yang terpelihara serta memiliki alasan penggunaan yang jelas.

## **4\. Frontend Architecture**

### **4.1 Prinsip umum**

Frontend menggunakan pendekatan konvensional berbasis HTML, CSS, Bootstrap, dan JavaScript biasa.

Customer Platform menggunakan SSR melalui CodeIgniter 4\.

Tidak menggunakan React, Vue, Nuxt, atau framework SPA sebagai fondasi utama Customer Platform.

### **4.2 Struktur frontend**

* Layout utama digunakan kembali pada halaman yang sesuai.  
* Komponen yang digunakan berulang dibuat sebagai partial/view component.  
* Komponen UI mengikuti pedoman desain pada dokumen UI/UX.  
* JavaScript dipisahkan berdasarkan fungsi atau modul.  
* Custom JavaScript hanya digunakan apabila perilaku bawaan Bootstrap tidak mencukupi.  
* Interaksi yang tidak memerlukan perpindahan halaman dapat menggunakan AJAX/fetch sesuai kebutuhan.

### **4.3 Prinsip kualitas frontend**

* Mobile-first dan responsif.  
* HTML semantik.  
* Aksesibilitas dasar.  
* Navigasi tetap berfungsi dengan baik tanpa ketergantungan berlebihan pada JavaScript.  
* Tampilan memiliki loading, empty, error, dan success state yang jelas.  
* Tidak menggunakan elemen interaktif yang hanya dapat diakses melalui mouse.  
* Hindari penggunaan library JavaScript yang tidak diperlukan.

## **5\. API Architecture**

REST API disediakan untuk kebutuhan integrasi, operasi data, pengembangan, pengujian, dan proses lain yang membutuhkannya.

Customer Platform tetap menggunakan SSR sebagai pendekatan utama. Tidak semua request halaman harus melalui REST API.

### **5.1 Struktur endpoint**

Gunakan versioning pada endpoint API.

Contoh:

`/api/v1/products`

### **5.2 Prinsip API**

* Gunakan nama resource berbentuk plural.  
* Gunakan HTTP method sesuai fungsi.  
* Gunakan HTTP status code yang sesuai.  
* Terapkan validasi request di backend.  
* Terapkan autentikasi dan otorisasi sesuai kebutuhan.  
* Gunakan response format yang konsisten.  
* Terapkan pagination pada data berbentuk daftar.  
* Gunakan filtering dan sorting secara terkontrol.  
* Jangan mengembalikan data internal atau sensitif yang tidak diperlukan.  
* Dokumentasikan endpoint dan format request/response.

### **5.3 Error handling**

Response error harus konsisten dan tidak membocorkan informasi internal seperti query database, stack trace, konfigurasi server, atau secret.

## **6\. UI Framework dan Styling**

Fondasi styling menggunakan Bootstrap 5\.

Ketentuan:

* Gunakan komponen Bootstrap apabila sudah memenuhi kebutuhan.  
* Gunakan Sass variables untuk penyesuaian tema.  
* Custom CSS/utilities diperbolehkan untuk kebutuhan khusus.  
* Jangan mengubah file inti Bootstrap.  
* Gunakan JavaScript bawaan Bootstrap terlebih dahulu.  
* Komponen khusus proyek dibuat reusable apabila digunakan berulang.  
* Ikuti pedoman visual pada dokumen UI/UX.

Dependency frontend harus dikelola secara terkontrol. File build dan aset produksi harus dioptimalkan sebelum deployment.

## **7\. Database Architecture**

MySQL menjadi sumber data utama untuk:

* Katalog produk dan SKU.  
* Variasi dan paket produk.  
* Harga dan promosi.  
* Stok dan inventory ledger.  
* Preorder.  
* Pengadaan.  
* Pesanan.  
* Pembayaran dan titipan pembayaran.  
* Pengiriman.  
* Pengguna dan hak akses.  
* Aktivitas dan audit.  
* Data keuangan.

Prinsip:

* Struktur database mengikuti dokumen Database and Relationships.  
* Gunakan normalisasi sesuai kebutuhan.  
* Gunakan migration untuk perubahan struktur database.  
* Gunakan foreign key dan index sesuai kebutuhan.  
* Gunakan tipe data yang sesuai, termasuk DECIMAL untuk nilai uang.  
* Hindari penghapusan data transaksi yang sudah memiliki riwayat.  
* Gunakan UTC untuk penyimpanan timestamp apabila memungkinkan.  
* Perubahan data penting harus dapat ditelusuri.

Sistem hanya menggunakan satu gudang internal toko. Arsitektur tidak perlu menyediakan mekanisme multi-warehouse.

## **8\. File Storage dan Media Management**

Database menyimpan metadata dan lokasi file. File media disimpan pada file storage, bukan sebagai binary langsung di database.

Jenis file yang mungkin dikelola:

* Cover buku.  
* Foto produk.  
* Foto variasi SKU.  
* Video produk.  
* Materi promosi.  
* Dokumen katalog.  
* Bukti pembayaran apabila fitur penyimpanan digital digunakan.

Ketentuan:

* Gunakan nama file dan lokasi penyimpanan yang terkelola.  
* Validasi ekstensi, MIME type, ukuran, dan jenis file.  
* Batasi jenis file yang boleh diunggah.  
* Gunakan hasil optimasi gambar untuk kebutuhan website.  
* Pertahankan file master sesuai kebijakan penyimpanan.  
* Pisahkan file publik dan file privat.  
* File privat tidak boleh dapat diakses melalui URL publik tanpa otorisasi.  
* Backup file media dilakukan terpisah dari backup database.

Untuk gambar produk, gunakan format modern yang didukung browser, ukuran responsif, dan kompresi yang sesuai tanpa mengurangi keterbacaan gambar secara berlebihan.

## **9\. Search Engine**

Meilisearch Community Edition self-hosted merupakan kandidat mesin pencarian.

Meilisearch tidak menjadi sumber data utama. MySQL tetap menjadi sumber data utama.

### **9.1 Alur pencarian**

1. MySQL menyimpan data katalog.  
2. Backend CI4 mengelola perubahan data produk.  
3. Backend memperbarui indeks pencarian.  
4. Frontend meminta hasil pencarian melalui backend.  
5. Backend mengembalikan hasil yang telah diproses.

### **9.2 Persyaratan pencarian**

Pencarian perlu mendukung:

* Judul buku.  
* Subjudul dan judul asli.  
* Nama penulis dan kontributor.  
* Penerbit/brand.  
* ISBN.  
* Sinopsis.  
* Informasi relevan lainnya.

Uji relevansi bahasa Indonesia, typo tolerance, sinonim, dan performa sebelum memutuskan penggunaan Meilisearch pada produksi.

Jika belum dibutuhkan, pencarian MySQL dapat digunakan terlebih dahulu.

Indeks pencarian harus dapat dibangun ulang dari data utama MySQL.

## **10\. Integrasi Eksternal**

Integrasi yang direncanakan atau dipertimbangkan:

| Integrasi | Fungsi | Status |
| :---- | :---- | :---- |
| Google Sign-In | Autentikasi pelanggan | Direncanakan |
| Google Calendar API | Pengingat Preorder | Direncanakan |
| RajaOngkir | Informasi tarif pengiriman | Pengembangan mendatang |
| FCM/browser push | Notifikasi admin | Kandidat |
| Meilisearch | Pencarian katalog | Kandidat |

### **10.1 Google OAuth**

Google Sign-In dan Google Calendar API merupakan kebutuhan OAuth yang berbeda.

* Google Sign-In hanya meminta akses yang diperlukan untuk autentikasi.  
* Integrasi Calendar meminta scope dan persetujuan tersendiri.  
* Login menggunakan Google tidak otomatis memberikan izin untuk mengakses Calendar.  
* Token dan credential harus disimpan secara aman.

### **10.2 WhatsApp**

WhatsApp Business API berbayar tidak digunakan pada tahap awal.

Komunikasi WhatsApp dilakukan secara manual melalui nomor operasional toko.

Integrasi otomatis dapat dipertimbangkan kemudian apabila kebutuhan dan biayanya sudah jelas.

## **11\. Authentication dan Authorization**

Customer dan admin memiliki area autentikasi serta session yang terpisah.

Ketentuan:

* Password disimpan menggunakan algoritma hashing yang aman dan sesuai rekomendasi framework.  
* Backend memeriksa identitas pengguna.  
* Backend memeriksa role dan permission untuk setiap tindakan yang dilindungi.  
* Otorisasi tidak boleh hanya mengandalkan pembatasan tampilan frontend.  
* Session dan cookie menggunakan konfigurasi keamanan yang sesuai.  
* Terapkan perlindungan brute force dan rate limiting.  
* Google Sign-In digunakan sebagai salah satu metode autentikasi pelanggan.  
* Akun pelanggan dapat langsung aktif tanpa verifikasi email atau nomor telepon pada tahap awal.  
* OTP berbayar tidak diwajibkan pada tahap awal.

Pengaturan role dan permission mengikuti dokumen Security dan Business Rules.

## **12\. Security Architecture**

Keamanan diterapkan pada seluruh lapisan sistem.

Kontrol minimum:

* HTTPS.  
* CSRF protection.  
* CORS yang dibatasi sesuai kebutuhan.  
* Rate limiting.  
* Validasi input di backend.  
* Output escaping.  
* Query parameter binding atau Query Builder untuk mencegah SQL injection.  
* Authorization pada setiap endpoint dan objek yang dilindungi.  
* Secure session dan cookie settings.  
* Password hashing yang aman.  
* Pembatasan dan validasi upload.  
* Pengelolaan secret dan API key di luar repository.  
* Audit log untuk tindakan penting.  
* Pembatasan akses file privat.  
* Pembaruan dependency dan framework secara terkontrol.

Detail kebijakan keamanan, role, permission, dan pengelolaan akses mengikuti dokumen Security.

## **13\. PWA Architecture**

Customer Platform dirancang agar dapat dipasang sebagai Progressive Web App.

Komponen PWA:

* Web App Manifest.  
* Service Worker.  
* Ikon aplikasi.  
* Konfigurasi instalasi.  
* Strategi caching aset statis.

### **13.1 Prinsip caching**

Cache dapat digunakan untuk:

* CSS dan JavaScript.  
* Font.  
* Ikon.  
* Gambar atau aset statis lain yang sesuai.  
* Halaman atau konten publik yang aman untuk di-cache.

Data yang bersifat pribadi dan transaksi tidak boleh disimpan dalam cache publik secara sembarangan.

### **13.2 Batasan offline**

PWA tidak berarti seluruh transaksi dapat dilakukan tanpa koneksi internet.

Fitur berikut tetap membutuhkan koneksi ke server:

* Checkout.  
* Pembayaran.  
* Pemeriksaan stok.  
* Perubahan pesanan.  
* Preorder.  
* Pembaruan status transaksi.

Apabila koneksi terputus, sistem harus memberikan informasi yang jelas dan tidak menganggap transaksi berhasil sebelum server mengonfirmasinya.

## **14\. SEO dan Google Search Optimization**

SEO merupakan bagian dari persyaratan arsitektur Customer Platform.

Implementasi mengikuti dokumentasi resmi Google Search Central dan prinsip SEO yang relevan untuk website e-commerce.

Tidak ada teknik yang menjamin peringkat tertentu di Google. Tujuannya adalah membantu mesin pencari memahami, menemukan, dan mengindeks halaman yang memang bermanfaat bagi pengguna.

### **14.1 Technical SEO**

* Gunakan SSR agar konten utama tersedia pada HTML hasil server.  
* Gunakan HTML semantik dan struktur heading yang logis.  
* Setiap halaman penting memiliki title dan meta description yang relevan.  
* Gunakan URL yang deskriptif, konsisten, dan mudah dibaca.  
* Gunakan canonical URL untuk mengelola halaman duplikat.  
* Sediakan XML sitemap.  
* Sediakan robots.txt yang sesuai.  
* Pastikan halaman penting dapat diakses crawler.  
* Gunakan internal links berupa elemen anchor dengan URL yang dapat diikuti crawler.  
* Pastikan halaman mengembalikan HTTP status code yang tepat, termasuk 404 untuk halaman yang tidak ditemukan.  
* Gunakan HTTPS.  
* Jangan memblokir aset penting yang dibutuhkan Google untuk memahami halaman.

### **14.2 Struktur website e-commerce**

Navigasi harus memudahkan pelanggan dan crawler menemukan halaman penting.

Struktur konseptual:

* Beranda.  
* Halaman tema/kategori.  
* Halaman daftar buku.  
* Halaman detail buku.  
* Halaman informasi dan konten pendukung.

Halaman buku harus dapat ditemukan melalui navigasi dan internal link, bukan hanya melalui kotak pencarian internal.

Gunakan breadcrumb untuk membantu navigasi pengguna dan memahami hubungan ant halaman.

### **14.3 Halaman produk**

Halaman detail buku harus menyediakan konten yang informatif dan unik, sesuai data yang tersedia.

Informasi dapat mencakup:

* Judul buku.  
* Penulis dan kontributor.  
* Penerbit.  
* ISBN apabila tersedia.  
* Deskripsi atau sinopsis.  
* Informasi edisi dan format.  
* Gambar produk.  
* Harga.  
* Status ketersediaan yang sesuai kondisi sebenarnya.

Hindari halaman produk yang hanya berisi gambar dan informasi sangat minim.

Jangan membuat konten otomatis yang tidak memberikan nilai bagi pelanggan hanya untuk menargetkan kata kunci.

### **14.4 Structured Data**

Gunakan structured data berbasis Schema.org dalam format JSON-LD apabila sesuai.

Jenis yang dapat dipertimbangkan:

* Product.  
* Offer.  
* BreadcrumbList.  
* Organization.  
* WebSite.

Untuk halaman produk, data Product dan Offer harus mencerminkan informasi yang benar-benar terlihat dan berlaku pada halaman, termasuk harga dan ketersediaan.

Jangan memasukkan rating, review, harga, atau status stok yang tidak benar-benar tersedia.

Implementasi structured data harus mengikuti persyaratan Google yang berlaku dan diuji menggunakan Rich Results Test serta pemeriksaan lain yang relevan.

### **14.5 URL, canonical, dan halaman filter**

* Gunakan URL deskriptif dan konsisten.  
* Hindari banyak URL berbeda yang menampilkan konten identik.  
* Tentukan canonical URL untuk halaman yang memiliki variasi URL.  
* Atur parameter filter dan sorting agar tidak menghasilkan URL yang tidak terkendali.  
* Tentukan halaman mana yang layak diindeks dan mana yang sebaiknya tidak diindeks.  
* Halaman pencarian internal, keranjang, checkout, akun, dan area admin tidak ditujukan untuk indeks Google.  
* Halaman filter hanya diindeks apabila memang memiliki nilai pencarian dan konten yang cukup.

### **14.6 SEO gambar**

* Gunakan nama file yang deskriptif.  
* Gunakan alt text yang menjelaskan gambar secara relevan.  
* Jangan memasukkan keyword secara berlebihan ke alt text.  
* Optimalkan ukuran dan format gambar.  
* Gunakan dimensi gambar yang sesuai dengan layout.  
* Terapkan lazy loading pada gambar yang berada di luar area awal tampilan.  
* Jangan menerapkan lazy loading secara sembarangan pada gambar utama yang menjadi elemen Largest Contentful Paint.

### **14.7 Mobile dan Core Web Vitals**

Website harus mengutamakan pengalaman mobile.

Target Core Web Vitals yang digunakan sebagai acuan:

* Largest Contentful Paint (LCP): maksimal 2,5 detik.  
* Interaction to Next Paint (INP): kurang dari 200 milidetik.  
* Cumulative Layout Shift (CLS): kurang dari 0,1.

Target tersebut dievaluasi berdasarkan pengukuran nyata dan pengujian performa. Hasil Lighthouse saja tidak menggantikan data pengalaman pengguna sebenarnya.

### **14.8 Google Search tools**

Setelah domain tersedia dan website siap dipublikasikan, pertimbangkan penggunaan:

* Google Search Console untuk memantau indexing, performa pencarian, dan masalah teknis.  
* PageSpeed Insights untuk mengevaluasi performa halaman.  
* Lighthouse untuk audit teknis dan pengalaman pengguna.  
* Rich Results Test untuk memeriksa structured data.

Google Analytics 4 dapat dipertimbangkan untuk analisis perilaku pengunjung, tetapi bukan persyaratan agar halaman dapat diindeks Google.

## **15\. Cache dan Performance**

Optimasi performa dilakukan pada backend, database, frontend, dan file media.

### **15.1 Frontend**

* Minifikasi dan optimasi CSS serta JavaScript produksi.  
* Optimasi ukuran gambar.  
* Gunakan lazy loading untuk gambar yang sesuai.  
* Gunakan ukuran gambar responsif.  
* Hindari dependency yang tidak diperlukan.  
* Kurangi JavaScript yang menghambat rendering.  
* Hindari layout shift yang tidak perlu.

### **15.2 Backend dan database**

* Gunakan database indexing sesuai pola query.  
* Hindari query berulang yang tidak diperlukan.  
* Gunakan pagination untuk daftar data besar.  
* Optimalkan query dan relasi.  
* Gunakan cache untuk data yang sesuai.  
* Terapkan invalidasi cache ketika data berubah.

Data stok, harga, pembayaran, dan status pesanan harus selalu diperiksa terhadap sumber data terbaru ketika digunakan dalam transaksi.

## **16\. Background Jobs dan Queue**

Tugas yang tidak harus selesai dalam request pengguna dapat dijalankan melalui background processing.

### **16.1 Scheduler**

Scheduled job diperlukan untuk proses seperti:

* Mengakhiri checkout Ready Stock yang belum dibayar setelah batas waktu reservasi 1 × 24 jam.  
* Melepaskan stok yang reservasinya kedaluwarsa.  
* Membersihkan cart dan wishlist yang tidak aktif sesuai kebijakan retensi.  
* Menjalankan tugas sinkronisasi berkala.  
* Memproses notifikasi terjadwal.  
* Menjalankan tugas pemeliharaan rutin.

Reservasi 1 × 24 jam tersebut berlaku untuk Ready Stock, bukan mekanisme Preorder.

### **16.2 Queue**

Queue dapat digunakan untuk pekerjaan seperti:

* Sinkronisasi indeks pencarian.  
* Pemrosesan gambar.  
* Pembuatan laporan atau dokumen yang berat.  
* Pengiriman notifikasi.  
* Tugas integrasi eksternal.

Teknologi queue belum ditentukan. Pilihan harus mempertimbangkan kemampuan hosting dan kebutuhan aktual.

### **16.3 Ketentuan**

* Job harus idempotent, sehingga pengulangan tidak menimbulkan efek ganda.  
* Job harus memiliki logging.  
* Kegagalan harus dapat diketahui.  
* Sediakan mekanisme retry yang aman.  
* Proses yang gagal tidak boleh diam-diam dianggap berhasil.

## **17\. Transaction dan Data Consistency**

Operasi yang mengubah beberapa data terkait harus menggunakan database transaction apabila sesuai.

Proses yang memerlukan perhatian khusus:

* Checkout dan reservasi stok Ready Stock.  
* Pencatatan pembayaran dan perubahan status order.  
* Pembatalan dan pelepasan reservasi stok.  
* Penerimaan barang hasil pengadaan.  
* Perubahan stok fisik.  
* Pembuatan dan perubahan data Preorder.  
* Penguncian harga dan diskon Preorder.  
* Pemeriksaan konflik campaign SKU.  
* Assembly dan disassembly paket.  
* Pencatatan inventory ledger dan HPP.

### **17.1 Stock consistency**

* Gunakan row locking atau atomic update sesuai kebutuhan.  
* Cegah stok dialokasikan melebihi jumlah yang tersedia.  
* Setiap perubahan stok harus tercatat.  
* Perubahan status transaksi dan stok harus konsisten.  
* Jangan mempercayai nilai stok yang dikirim dari frontend.

### **17.2 Idempotency**

Operasi yang berisiko dipanggil berulang, terutama pembayaran, checkout, dan background job, perlu memiliki mekanisme pencegahan pemrosesan ganda.

### **17.3 Preorder consistency**

Preorder dan pembelian final merupakan dua proses berbeda.

Sistem harus mempertahankan pemisahan tersebut. Barang Preorder yang belum diterima dan dikuasai toko tidak boleh masuk ke checkout pembelian final.

## **18\. Logging, Monitoring, dan Observability**

Sistem harus menyediakan pencatatan untuk membantu mendeteksi kesalahan, mengawasi proses, dan menelusuri aktivitas.

### **18.1 Technical logs**

* Error aplikasi.  
* Exception.  
* Kegagalan background job.  
* Kegagalan integrasi eksternal.  
* Kegagalan sinkronisasi search index.  
* Error database yang relevan.  
* Kegagalan proses deployment.

### **18.2 Business logs**

* Login activity.  
* User activity.  
* Perubahan stok.  
* Verifikasi pembayaran.  
* Pencatatan titipan pembayaran.  
* Refund.  
* Perubahan harga dan promosi.  
* Perubahan status order.  
* Perubahan data pengadaan.  
* Pembatalan transaksi.

Retensi dan hak akses log mengikuti dokumen Business Rules dan Security.

### **18.3 Monitoring**

Monitoring dapat dimulai dari pencatatan error aplikasi dan pemantauan kondisi server.

Tools monitoring yang lebih lengkap dapat dipertimbangkan sesuai kebutuhan dan kemampuan hosting.

## **19\. Backup dan Disaster Recovery**

Backup harus mencakup database dan file penting.

Ketentuan:

* Backup database dilakukan secara terjadwal.  
* Backup file media dilakukan secara terpisah.  
* File master produk disimpan oleh pemilik dan dicadangkan secara terpisah.  
* Backup harus memiliki pembatasan akses.  
* Backup harus disimpan pada lokasi yang tidak bergantung sepenuhnya pada server produksi.  
* Uji restore dilakukan secara berkala.  
* Tentukan retensi backup.  
* Tentukan Recovery Point Objective (RPO) dan Recovery Time Objective (RTO) sebelum produksi.

Backup tidak dianggap memadai sebelum proses pemulihannya pernah diuji.

## **20\. Deployment dan Environment**

### **20.1 Environment**

Lingkungan minimal:

1. Development.  
2. Staging/testing.  
3. Production.

Setiap lingkungan memiliki konfigurasi dan credential masing-masing.

Data produksi tidak boleh digunakan sembarangan pada development atau staging, terutama data pribadi dan transaksi.

### **20.2 Database migration**

* Perubahan struktur database dilakukan melalui migration.  
* Seed digunakan secara terkontrol.  
* Perubahan schema diuji sebelum production.  
* Hindari perubahan database manual yang tidak tercatat.  
* Backup dilakukan sebelum perubahan besar yang berisiko.

### **20.3 Deployment**

Proses deployment harus dapat diulang dan memiliki prosedur pemulihan apabila terjadi kegagalan.

Strategi CI/CD dan rollback ditentukan setelah hosting dan alur pengembangan diputuskan.

## **21\. Prinsip Pengembangan dan Pemeliharaan**

* Gunakan versi stabil dan dependency yang masih dipelihara.  
* Hindari dependency berlebihan.  
* Pisahkan konfigurasi dari source code.  
* Jangan menyimpan secret di repository.  
* Gunakan Git untuk version control.  
* Lakukan pengujian pada proses bisnis kritis.  
* Gunakan coding style yang konsisten.  
* Dokumentasikan konfigurasi dan proses deployment.  
* Utamakan solusi sederhana yang memenuhi kebutuhan.  
* Hindari membuat abstraksi atau infrastruktur tambahan tanpa manfaat yang jelas.  
* Setiap perubahan arsitektur penting harus memperbarui dokumentasi terkait.

## **22\. Hal yang Belum Diputuskan**

Keputusan berikut dapat dibuat setelah kebutuhan implementasi dan kondisi hosting lebih jelas:

1. Hosting dan spesifikasi infrastruktur.  
2. Penggunaan Meilisearch atau pencarian MySQL.  
3. Teknologi queue dan scheduler.  
4. FCM/browser push untuk notifikasi admin.  
5. Penggunaan CDN.  
6. Object storage atau file storage pada server.  
7. Teknologi monitoring dan observability.  
8. Strategi CI/CD dan deployment.  
9. Target RPO, RTO, dan retensi backup.  
10. Penggunaan Google Analytics 4\.  
11. Penggunaan Google Merchant Center dan feed produk apabila diperlukan.

Keputusan yang belum dibuat tidak boleh dianggap sebagai komponen wajib implementasi awal.

---

**Catatan:** Dokumen ini menjadi pedoman arsitektur teknis tingkat sistem. Detail implementasi setiap modul, struktur tabel, aturan bisnis, keamanan, dan UI/UX tetap mengikuti dokumen khusus masing-masing.

&nbsp;