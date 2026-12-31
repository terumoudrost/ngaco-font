# **06 — Integrations and Third-Party Services**

**Status dokumen:** Draft  
&nbsp;**Tanggal:** 19 Desember 2026

## **1\. Tujuan dan Ruang Lingkup**

Dokumen ini menjelaskan integrasi Jajan Buku Jogja dengan layanan eksternal maupun komponen pendukung yang digunakan untuk menjalankan fungsi tertentu.

Tujuan dokumen:

* Menetapkan layanan yang digunakan dan ruang lingkup fungsinya.  
* Menjelaskan data yang dipertukarkan antara sistem dan layanan terkait.  
* Menentukan batasan penggunaan setiap integrasi.  
* Menetapkan prinsip keamanan credential dan akses data.  
* Menjelaskan penanganan kegagalan integrasi.  
* Membedakan integrasi yang digunakan sejak awal, kandidat, dan pengembangan mendatang.

Dokumen ini melengkapi System Architecture, Security, Business Rules and Workflows, serta dokumen modul terkait.

## **2\. Prinsip Integrasi**

Seluruh integrasi mengikuti prinsip berikut:

1. **MySQL sebagai sumber data utama.** Data produk, SKU, harga, stok, Preorder, pesanan, pembayaran, dan transaksi tetap dikelola oleh backend Jajan Buku Jogja.  
2. **Integrasi memiliki ruang lingkup terbatas.** Sistem hanya meminta akses dan menggunakan fungsi yang benar-benar diperlukan.  
3. **Kegagalan layanan eksternal tidak boleh merusak data internal.** Sistem harus memiliki penanganan kegagalan yang sesuai.  
4. **Credential dikelola secara aman.** API key, client secret, access token, dan refresh token tidak boleh ditulis langsung di source code atau repository.  
5. **Backend menjadi perantara integrasi.** Credential dan komunikasi sensitif dengan layanan eksternal dikelola oleh backend, bukan langsung oleh browser pelanggan.  
6. **Perhatikan biaya dan batas penggunaan.** Kuota, batas request, perubahan paket, dan ketentuan layanan perlu diperiksa sebelum produksi.  
7. **Hindari ketergantungan yang tidak perlu.** Integrasi tambahan hanya digunakan apabila memberikan manfaat nyata.  
8. **Sediakan alternatif operasional.** Proses bisnis penting harus tetap memiliki prosedur manual apabila layanan eksternal tidak tersedia.

## **3\. Daftar Integrasi**

| Layanan/Komponen | Fungsi | Status |
| :---- | :---- | :---- |
| Google Sign-In | Autentikasi pelanggan | Direncanakan |
| Google Calendar API | Pengingat Preorder | Direncanakan |
| RajaOngkir | Pengecekan ongkos kirim | Digunakan sejak awal |
| MySQL Search | Autocomplete dan pencarian katalog | Digunakan sejak awal |
| Meilisearch | Alternatif mesin pencarian | Ditunda |
| Firebase Cloud Messaging (FCM) | Push notification admin | Kandidat |
| Google Search Console | Pemantauan SEO dan indexing | Digunakan setelah website online |
| Google Analytics 4 | Analisis pengunjung | Opsional |
| Google Merchant Center | Distribusi informasi produk | Pengembangan mendatang |

Status integrasi dapat berubah berdasarkan kebutuhan, evaluasi teknis, biaya, dan kondisi layanan.

## **4\. Google Sign-In**

### **4.1 Tujuan**

Memungkinkan pelanggan mendaftar atau masuk menggunakan akun Google.

Google Sign-In menjadi salah satu metode autentikasi pelanggan selain email/password atau nomor telepon/password.

### **4.2 Ruang lingkup**

Data yang digunakan dibatasi pada informasi identitas dasar yang diperlukan untuk autentikasi dan pengaitan akun, seperti:

* Google account identifier.  
* Nama.  
* Email.  
* Foto profil apabila diperlukan.

Data yang diterima harus mengikuti scope dan izin yang diberikan pengguna.

### **4.3 Mekanisme**

* Menggunakan mekanisme autentikasi Google berbasis OAuth 2.0 / OpenID Connect sesuai dokumentasi resmi Google.  
* Proses autentikasi dikelola melalui backend.  
* Identitas akun Google digunakan untuk mengidentifikasi akun pelanggan.  
* Sistem harus menangani kondisi ketika email atau akun Google sudah terhubung dengan akun pelanggan yang ada.  
* Credential dan token dikelola secara aman.

### **4.4 Batasan**

* Google Sign-In hanya digunakan untuk autentikasi pelanggan.  
* Login menggunakan Google tidak otomatis memberikan izin mengakses Google Calendar, Drive, Gmail, atau layanan Google lainnya.  
* Google Sign-In tidak diwajibkan untuk berbelanja.  
* Pelanggan tetap dapat menggunakan metode login biasa.

### **4.5 Penanganan kegagalan**

Jika layanan Google tidak tersedia atau proses autentikasi gagal, pelanggan dapat menggunakan metode autentikasi alternatif yang tersedia.

Kegagalan login Google tidak boleh menyebabkan perubahan atau penghapusan akun pelanggan.

## **5\. Google Calendar API**

### **5.1 Tujuan**

Mendukung pembuatan pengingat terkait Preorder pada Google Calendar pelanggan.

Integrasi ini ditujukan untuk membantu pelanggan mengingat informasi atau tahapan Preorder yang relevan.

### **5.2 Mekanisme izin**

* Menggunakan OAuth dan scope Google Calendar secara terpisah dari Google Sign-In.  
* Pelanggan harus memberikan persetujuan secara eksplisit.  
* Sistem hanya meminta scope yang diperlukan untuk fungsi pengingat.  
* Akses Calendar bersifat opsional.  
* Pelanggan dapat menggunakan Preorder tanpa menghubungkan Google Calendar.

### **5.3 Data yang digunakan**

Informasi yang dapat digunakan untuk pengingat antara lain:

* Nama atau judul Preorder.  
* Tanggal atau perkiraan waktu yang relevan.  
* Deskripsi singkat pengingat.  
* Informasi lain yang diperlukan untuk membentuk acara kalender.

Data yang dikirim harus dibatasi pada informasi yang dibutuhkan pelanggan untuk pengingat.

### **5.4 Batasan**

* Google Calendar bukan sumber utama status Preorder.  
* Perubahan status Preorder di sistem tidak boleh bergantung pada keberhasilan sinkronisasi Calendar.  
* Sistem tidak boleh menganggap pelanggan telah menyelesaikan pembayaran atau transaksi hanya karena pengingat dibuat.  
* Integrasi tidak boleh meminta akses ke kalender lain yang tidak diperlukan.

### **5.5 Penanganan kegagalan**

Apabila pembuatan atau pembaruan pengingat gagal:

* Status Preorder tetap mengikuti data internal.  
* Pelanggan tetap dapat melihat informasi Preorder pada website.  
* Sistem dapat memberikan informasi bahwa sinkronisasi kalender gagal.  
* Proses dapat dicoba kembali apabila sesuai.

## **6\. RajaOngkir — Shipping Cost API**

### **6.1 Tujuan**

RajaOngkir digunakan sejak tahap awal untuk membantu menghitung dan menampilkan estimasi ongkos kirim kepada pelanggan.

Penggunaan dibatasi pada fungsi pengecekan tarif pengiriman.

### **6.2 Ruang lingkup**

Fungsi yang digunakan:

* Mengambil atau mencari data tujuan pengiriman yang didukung layanan.  
* Memilih wilayah tujuan.  
* Mengirim parameter pengecekan tarif, seperti asal, tujuan, berat, dan kurir.  
* Mengambil daftar pilihan layanan dan estimasi ongkos kirim.  
* Menampilkan hasil tarif kepada pelanggan.

Daftar ekspedisi dan layanan yang tersedia mengikuti dukungan paket serta API RajaOngkir yang digunakan.

### **6.3 Fitur yang tidak digunakan**

Pada tahap awal, sistem tidak mengintegrasikan:

* Pembuatan pesanan pengiriman otomatis.  
* Pembuatan atau pencetakan resi.  
* Permintaan pickup otomatis.  
* Tracking paket.  
* Sinkronisasi status pengiriman.  
* Pengelolaan operasional ekspedisi secara otomatis.

Proses tersebut tetap dilakukan secara manual oleh admin sesuai alur operasional toko.

### **6.4 Alur integrasi**

1. Pelanggan memasukkan atau memilih alamat tujuan.  
2. Sistem memperoleh informasi wilayah tujuan yang diperlukan.  
3. Backend mengirim request pengecekan ongkir ke RajaOngkir.  
4. RajaOngkir mengembalikan daftar layanan dan tarif yang tersedia.  
5. Backend memproses hasil dan mengirimkannya kepada frontend.  
6. Pelanggan memilih layanan pengiriman yang tersedia.  
7. Informasi ongkos kirim disimpan sebagai bagian dari proses checkout sesuai aturan transaksi.

### **6.5 Ketentuan teknis**

* API key disimpan di backend.  
* Request dilakukan melalui backend, bukan langsung dari browser.  
* Parameter asal, tujuan, berat, dan kurir harus divalidasi.  
* Berat pengiriman dihitung berdasarkan ketentuan operasional toko.  
* Hasil tarif perlu dikaitkan dengan waktu pengecekan.  
* Tarif yang dipilih pelanggan disimpan sebagai snapshot transaksi.  
* Jangan mengasumsikan tarif lama selalu berlaku ketika pelanggan melakukan checkout kembali.

### **6.6 Penanganan kegagalan**

Apabila RajaOngkir tidak dapat diakses:

* Tampilkan informasi bahwa pengecekan ongkir sementara tidak tersedia.  
* Jangan menampilkan tarif yang tidak dapat diverifikasi seolah-olah merupakan hasil terbaru.  
* Sediakan prosedur pengecekan manual oleh admin apabila diperlukan.  
* Jangan menggagalkan atau mengubah data transaksi yang sudah berhasil disimpan hanya karena layanan eksternal mengalami gangguan.

### **6.7 Biaya dan kuota**

Paket, kuota request, cakupan wilayah, kurir, dan ketentuan API harus diperiksa ketika akun integrasi dibuat dan sebelum website dipublikasikan.

Pemakaian API perlu memperhatikan batas request dan menghindari request berulang yang tidak diperlukan.

## **7\. MySQL Search**

### **7.1 Tujuan**

MySQL digunakan sebagai mesin pencarian awal untuk kebutuhan autocomplete dan pencarian katalog lengkap.

Implementasi dilakukan melalui backend CodeIgniter 4 menggunakan Query Builder, query terparameterisasi, dan fitur pencarian MySQL yang sesuai.

Meilisearch tidak diwajibkan pada tahap awal.

### **7.2 Pemisahan fungsi pencarian**

Sistem membedakan dua kebutuhan:

1. Autocomplete: memberikan saran ketika pelanggan mengetik.  
2. Full search: menjalankan pencarian katalog secara lebih lengkap setelah pelanggan mengirim kata kunci.

Keduanya menggunakan sumber data katalog yang sama, tetapi cakupan atribut dan perilakunya berbeda.

### **7.3 Autocomplete**

Autocomplete digunakan untuk memberikan saran pencarian secara cepat.

Atribut yang dicakup:

* Judul buku.  
* ISBN.  
* Nama penulis/author.  
* Nama seri.  
* Nama subseri atau tingkatan seri yang digunakan dalam struktur katalog.

ISBN menjadi identitas buku yang digunakan untuk pencarian kode identifikasi. Dalam konteks katalog buku, GTIN yang dimaksud adalah representasi identifikasi produk berbasis ISBN, bukan atribut identitas terpisah yang harus diduplikasi.

Autocomplete tidak perlu mencari sinopsis atau seluruh informasi deskriptif buku.

Ketentuan:

* Pencarian dimulai setelah jumlah karakter minimum yang ditentukan.  
* Gunakan debounce untuk mengurangi request berulang.  
* Batasi jumlah saran yang dikembalikan.  
* Prioritaskan kecocokan ISBN yang tepat.  
* Tampilkan saran judul, penulis, atau seri secara jelas.  
* Sediakan navigasi keyboard dan interaksi sentuh.  
* Hasil autocomplete hanya berupa saran dan tidak menggantikan halaman hasil pencarian lengkap.

### **7.4 Full search**

Full search digunakan ketika pelanggan menekan Enter atau mengirim kata kunci pencarian.

Atribut yang dicakup:

* Judul.  
* Subjudul.  
* Judul asli.  
* ISBN.  
* Nama penulis.  
* Nama kontributor lain yang relevan.  
* Nama penerbit/brand.  
* Nama seri.  
* Nama subseri atau tingkatan seri.  
* Sinopsis.

Pencarian harus mempertimbangkan hubungan data katalog, termasuk relasi produk dengan kontributor, seri, dan subseri.

Hasil pencarian ditampilkan dalam daftar produk dengan pagination.

Infinite scroll tidak digunakan.

### **7.5 Implementasi MySQL**

Implementasi awal dapat menggunakan:

* Index biasa untuk kolom yang sering dicari atau difilter.  
* Exact match untuk ISBN.  
* Prefix atau partial matching untuk autocomplete.  
* FULLTEXT INDEX untuk pencarian teks panjang seperti sinopsis dan deskripsi.  
* Query terparameterisasi untuk keamanan.  
* Pagination dan optimasi query untuk hasil pencarian.

Perlu dilakukan pengujian relevansi bahasa Indonesia, stopword, panjang token minimum, serta perilaku pencocokan MySQL.

Tidak semua atribut harus menggunakan FULLTEXT. Strategi pencarian ditentukan berdasarkan karakteristik masing-masing data.

### **7.6 Pengembangan mendatang**

Apabila hasil pengujian menunjukkan bahwa MySQL tidak lagi mencukupi, sistem dapat mengevaluasi mesin pencarian khusus seperti Meilisearch.

Evaluasi dapat mempertimbangkan:

* Typo tolerance.  
* Relevansi dan ranking hasil.  
* Sinonim.  
* Pengaturan bobot atribut.  
* Performa pada volume katalog yang meningkat.  
* Kemudahan sinkronisasi indeks.

## **8\. Meilisearch**

Meilisearch Community Edition self-hosted merupakan alternatif mesin pencarian apabila kebutuhan pencarian berkembang melampaui kemampuan implementasi MySQL.

Meilisearch belum menjadi komponen wajib pada tahap awal.

Apabila digunakan kemudian:

* MySQL tetap menjadi sumber data utama.  
* Indeks Meilisearch dibangun dari data MySQL.  
* Perubahan data katalog disinkronkan melalui backend.  
* Indeks dapat dibangun ulang dari sumber data utama.  
* Frontend tetap mengakses pencarian melalui backend.  
* Credential dan akses layanan tidak diberikan langsung kepada browser.

Penggunaan Meilisearch harus melalui evaluasi manfaat, biaya infrastruktur, kebutuhan pemeliharaan, dan performa.

## **9\. Firebase Cloud Messaging (FCM)**

### **9.1 Tujuan**

FCM merupakan kandidat untuk menyediakan push notification bagi admin.

Tujuan utamanya adalah memberi tahu admin tentang aktivitas penting, misalnya adanya pesanan baru, meskipun dashboard tidak sedang terbuka.

### **9.2 Status**

Belum menjadi integrasi wajib tahap awal.

Notifikasi pelanggan tetap menggunakan inbox notification pada website.

### **9.3 Ketentuan apabila digunakan**

* Token perangkat dikelola secara aman.  
* Pengiriman notifikasi dilakukan melalui backend.  
* Notifikasi tidak boleh memuat data sensitif secara berlebihan.  
* Kegagalan push tidak boleh mengubah status transaksi.  
* Admin tetap dapat melihat informasi terbaru melalui dashboard.  
* Pengguna dapat mengelola izin notifikasi perangkat.

## **10\. Google Search Console**

### **10.1 Tujuan**

Google Search Console digunakan setelah website tersedia secara publik untuk memantau performa website pada Google Search.

Fungsi yang digunakan:

* Memantau indexing halaman.  
* Mengirim dan memeriksa XML sitemap.  
* Melihat performa pencarian organik.  
* Memeriksa masalah indexing.  
* Memantau laporan pengalaman halaman dan laporan terkait lainnya apabila tersedia.

### **10.2 Ketentuan**

* Domain harus diverifikasi.  
* Sitemap harus menggunakan URL canonical yang benar.  
* Halaman yang memang tidak ditujukan untuk indeks tidak boleh sengaja dimasukkan sebagai halaman publik yang harus diindeks.  
* Masalah indexing perlu dievaluasi secara berkala.

Google Search Console merupakan alat pemantauan SEO, bukan mesin pencarian internal website.

## **11\. Google Analytics 4**

### **11.1 Tujuan**

Google Analytics 4 dapat digunakan untuk menganalisis penggunaan website dan perilaku pengunjung.

Status penggunaan masih opsional.

### **11.2 Data yang dapat dianalisis**

Apabila digunakan, pengukuran dapat mencakup:

* Jumlah pengunjung.  
* Sumber trafik.  
* Halaman yang dikunjungi.  
* Perilaku navigasi.  
* Interaksi pencarian katalog.  
* Interaksi dengan produk.  
* Aktivitas funnel pembelian yang relevan.

### **11.3 Ketentuan**

* Implementasi harus memperhatikan privasi pengguna.  
* Jangan mengirim password, token, data pembayaran, nomor rekening, atau informasi pribadi sensitif ke analytics.  
* Event harus memiliki definisi yang konsisten.  
* Pengumpulan data mengikuti kebijakan privasi dan ketentuan yang berlaku.

Google Analytics tidak menjadi syarat agar halaman dapat diindeks Google.

## **12\. Google Merchant Center**

Google Merchant Center merupakan pengembangan mendatang untuk kemungkinan distribusi informasi produk ke layanan Google Shopping dan fitur terkait.

Belum menjadi kebutuhan implementasi awal.

Apabila digunakan, perlu disiapkan:

* Feed produk.  
* Identitas produk.  
* Nama dan deskripsi.  
* Gambar.  
* Harga.  
* Ketersediaan.  
* URL halaman produk.  
* Informasi pengiriman dan kebijakan toko sesuai persyaratan Google.

Data yang dikirim harus sesuai dengan kondisi aktual katalog dan penawaran di website.

Produk yang belum tersedia untuk pembelian final tidak boleh ditampilkan dengan informasi ketersediaan yang menyesatkan.

## **13\. Pengelolaan API Key, Token, dan Credential**

Seluruh credential integrasi harus dikelola secara aman.

Ketentuan:

* Simpan credential pada konfigurasi environment atau secret management yang sesuai.  
* Jangan menulis credential langsung pada source code.  
* Jangan mengunggah file konfigurasi berisi secret ke repository.  
* Jangan mengirim API key atau client secret ke frontend.  
* Batasi akses credential berdasarkan kebutuhan.  
* Pisahkan credential development, staging, dan production.  
* Sediakan prosedur penggantian atau pencabutan credential.  
* Jangan mencatat access token, refresh token, atau secret secara utuh pada log.  
* Simpan token OAuth sesuai kebutuhan dan lindungi dari akses tidak sah.

## **14\. Error Handling dan Retry**

Integrasi harus memiliki penanganan kegagalan yang jelas.

Ketentuan umum:

* Bedakan kegagalan jaringan, autentikasi, validasi, kuota, dan kesalahan layanan.  
* Jangan menganggap request berhasil sebelum menerima konfirmasi yang sesuai.  
* Gunakan timeout yang wajar.  
* Retry hanya untuk kegagalan yang memang layak dicoba ulang.  
* Gunakan jeda retry dan batas percobaan.  
* Hindari retry yang menyebabkan operasi ganda.  
* Catat kegagalan untuk pemeriksaan admin atau developer.  
* Sediakan fallback manual apabila diperlukan oleh proses operasional.

Untuk operasi yang dapat menimbulkan efek ganda, gunakan mekanisme idempotency atau pemeriksaan status sebelum mengulang proses.

## **15\. Logging dan Monitoring Integrasi**

Catat informasi teknis yang diperlukan untuk pemantauan, seperti:

* Nama layanan.  
* Jenis operasi.  
* Waktu request.  
* Durasi request.  
* Status keberhasilan atau kegagalan.  
* Kategori error.  
* Jumlah percobaan ulang.

Jangan mencatat credential, token, atau data pribadi yang tidak diperlukan.

Log integrasi mengikuti kebijakan logging, audit, dan retensi pada dokumen System Architecture, Security, serta Business Rules.

## **16\. Biaya dan Ketergantungan Layanan**

Sebelum integrasi digunakan pada production, periksa:

* Biaya berlangganan atau penggunaan.  
* Kuota request.  
* Batas penggunaan harian/bulanan.  
* Ketentuan penggunaan komersial.  
* Dukungan wilayah.  
* Kebijakan penyimpanan data.  
* Perubahan versi API.  
* Ketentuan penghentian layanan.

Integrasi yang memiliki biaya atau kuota harus dipantau agar penggunaan tidak menimbulkan biaya yang tidak diperkirakan.

## **17\. Integrasi yang Tidak Digunakan pada Tahap Awal**

Layanan berikut tidak termasuk integrasi otomatis tahap awal:

### **17.1 WhatsApp Business API**

Komunikasi WhatsApp dilakukan secara manual melalui nomor operasional toko.

Tidak ada integrasi WhatsApp Business API berbayar pada tahap awal.

### **17.2 Perbankan dan Payment Gateway**

Pembayaran menggunakan transfer BCA secara manual. QRIS hanya digunakan pada kondisi khusus sesuai aturan bisnis.

Tidak ada integrasi API perbankan atau payment gateway pada tahap awal.

### **17.3 Pengiriman Otomatis**

RajaOngkir hanya digunakan untuk pengecekan tarif.

Pembuatan resi, pickup, tracking, dan pembaruan status ekspedisi tetap dilakukan secara manual.

### **17.4 Google Workspace**

Google Sheets, Drive, Gmail, dan Google Docs tidak menjadi kebutuhan integrasi awal.

Google Sign-In dan Google Calendar API merupakan kebutuhan terpisah dan tidak berarti sistem memerlukan akses umum ke layanan Google Workspace.

## **18\. Hal yang Belum Diputuskan**

Hal-hal berikut tetap terbuka dan dapat diputuskan setelah evaluasi kebutuhan:

1. Paket RajaOngkir yang digunakan dan kuota yang dibutuhkan.  
2. Detail implementasi Google Calendar API.  
3. Penggunaan FCM untuk notifikasi admin.  
4. Evaluasi MySQL Search setelah katalog dan pencarian diuji.  
5. Kebutuhan migrasi ke Meilisearch.  
6. Penggunaan Google Analytics 4\.  
7. Penggunaan Google Merchant Center.  
8. Kebijakan dan mekanisme persetujuan analytics/cookie apabila diperlukan.

Keputusan yang belum dibuat tidak boleh dianggap sebagai kewajiban implementasi awal.

---

**Catatan:** Dokumen ini menjelaskan batas dan mekanisme integrasi. Aturan bisnis tetap mengikuti dokumen Business Rules and Workflows, sedangkan detail teknis implementasi setiap fitur mengikuti dokumen modul terkait.

&nbsp;